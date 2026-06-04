# Binder 트랜잭션 — Parcel·스레드풀·oneway

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Parcel`은 어떻게 인자를 직렬화하고, 그 바이트들이 어떻게 서비스에 도달하는가?
- 커널이 페이지 단위로 1회 복사한다는 것은 정확히 어떤 의미인가?
- 서비스 측 Binder 스레드 풀은 몇 개이고, 어떻게 관리되는가?
- 동기 트랜잭션과 `FLAG_ONEWAY` 비동기 트랜잭션의 차이는?
- `oneway` 큐가 가득 차면 어떻게 되는가?

---

## 🔍 왜 이게 존재하는가

### 트랜잭션이 "왕복"인 이유

일반 Binder 트랜잭션은 동기다. 클라이언트가 `transact()`를 호출하면 서비스의 `onTransact()`가 완료될 때까지 클라이언트 스레드가 블록된다. 마치 로컬 함수 호출처럼 결과를 기다리는 것이다.

이 동기 특성이 "RPC처럼 보이는 IPC"를 가능하게 한다. 하지만 동시에, 메인 스레드에서 동기 Binder 호출을 하면 서비스 응답이 올 때까지 UI가 멈춘다는 문제가 생긴다.

트랜잭션의 내부를 이해해야 성능 문제를 진단하고, `oneway`를 언제 써야 하는지 판단할 수 있다.

---

## 😱 잘못된 이해

### Before: Parcel은 Java 직렬화(Serializable)와 비슷하다

```java
// ❌ 잘못된 이해
// Parcel ≈ ObjectOutputStream
// → 리플렉션으로 필드를 읽어 직렬화

// ✅ 실제
// Parcel은 고성능 이진 마샬링 버퍼
// → 리플렉션 없음, 타입별 네이티브 함수로 직접 쓰기
// → 역직렬화할 때 타입 정보와 순서를 수동으로 맞춰야 함
// → Serializable보다 10~20배 빠름
// → 단, 파일/네트워크 직렬화에는 부적합 (프로세스 간, 같은 앱 버전에서만)

Parcel p = Parcel.obtain();
p.writeInt(42);        // 4바이트 직접 쓰기
p.writeString("hi");   // 4바이트 길이 + UTF-16 문자열
p.setDataPosition(0);
int n = p.readInt();   // 직접 읽기, 타입 태그 없음 → 순서가 맞아야 함
```

### Before: Binder 스레드는 서비스가 직접 만든다

```
❌ 잘못된 이해
서비스 개발자가 스레드를 직접 생성해 Binder 요청을 처리

✅ 실제
ProcessState가 Binder 스레드 풀을 자동으로 관리
개발자는 스레드 풀 크기만 설정할 수 있음
각 Binder 트랜잭션은 풀의 스레드 하나에서 onTransact() 실행
스레드 안전성은 서비스 구현 측의 책임
```

---

## ✨ 올바른 이해와 패턴

### 트랜잭션 데이터 구조

```
Binder 트랜잭션의 내부 구조 (binder_transaction_data):

┌─────────────────────────────────────────────────────┐
│ 헤더                                                 │
│   target.handle  : 서비스 Binder 핸들                │
│   code           : 트랜잭션 코드 (메서드 번호)        │
│   flags          : FLAG_ONEWAY 등                    │
│   sender_pid     : 드라이버가 주입                    │
│   sender_euid    : 드라이버가 주입                    │
├─────────────────────────────────────────────────────┤
│ Parcel 데이터 (data_size bytes)                      │
│   인터페이스 토큰 (4바이트 + 문자열)                  │
│   인자 1 (타입별 직렬화)                              │
│   인자 2 ...                                         │
├─────────────────────────────────────────────────────┤
│ 객체 오프셋 배열 (offsets_size bytes)                │
│   Binder 객체·FileDescriptor 위치 정보               │
│   → 드라이버가 이 위치의 포인터를 변환                 │
└─────────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리

### 1. Parcel로 인자 직렬화

```java
// frameworks/base/core/java/android/os/Parcel.java

// 기본 타입: 직접 메모리 쓰기
public native void writeInt(int val);
public native void writeLong(long val);
public native void writeFloat(float val);

// String: 먼저 길이, 그 다음 UTF-16 문자
public native void writeString(@Nullable String val);
// → val이 null이면 length=-1 기록
// → val이 ""이면 length=0 기록
// → 일반 문자열: length(4바이트) + 문자 데이터

// Parcelable 객체
public final void writeParcelable(@Nullable Parcelable p, int flags) {
    if (p == null) {
        writeString(null);  // null 마커
        return;
    }
    writeString(p.getClass().getName());  // 클래스 이름 (역직렬화 시 사용)
    p.writeToParcel(this, flags);          // 객체 자신의 직렬화
}

// StrongBinder: Binder 객체 자체를 전달
public final void writeStrongBinder(@Nullable IBinder val) {
    // 네이티브 레이어에서 처리
    // → Binder 노드 참조를 객체 오프셋 배열에 기록
    // → 드라이버가 수신 프로세스에서 해당 Binder 핸들로 변환
    nativeWriteStrongBinder(mNativePtr, val);
}
```

```cpp
// frameworks/native/libs/binder/Parcel.cpp
// writeInt32의 실제 구현 (단순화)
status_t Parcel::writeInt32(int32_t val) {
    return writeAligned(val);
    // → mData 버퍼에 4바이트 직접 쓰기, mDataPos 증가
}
```

### 2. mmap 기반 1회 복사 메커니즘

```
클라이언트 프로세스        커널 메모리           서비스 프로세스
┌─────────────┐          ┌──────────────┐      ┌─────────────┐
│ Parcel 버퍼  │──copy──▶ │ Binder 버퍼   │      │             │
│ (사용자 공간)│  (1회)   │ (커널 공간)   │◀─mmap│ 서비스 프로세스│
└─────────────┘          └──────────────┘      │ 주소 공간    │
                                                │ (이미 매핑됨)│
                                                └─────────────┘
```

```c
// drivers/android/binder.c (단순화)
static int binder_mmap(struct file *filp, struct vm_area_struct *vma)
{
    struct binder_proc *proc = filp->private_data;
    // 서비스 프로세스의 가상 주소 공간에
    // 커널 Binder 버퍼를 mmap으로 매핑
    // → 이후 클라이언트 데이터가 이 버퍼에 1회 복사되면
    //    서비스는 추가 복사 없이 직접 접근 가능
    proc->buffer_size = min_t(size_t, vma->vm_end - vma->vm_start,
                               SZ_4M);  // 기본 최대 4MB
    // ...
}

static void binder_transaction(struct binder_proc *proc, ...)
{
    // 타깃(서비스) 프로세스의 mmap 버퍼에 공간 할당
    t->buffer = binder_alloc_new_buf(&target_proc->alloc, data_size, ...);

    // 클라이언트 공간 → 커널 Binder 버퍼로 1회 복사
    copy_from_user(t->buffer->data,
                   (const void __user *)(uintptr_t)tr->data.ptr.buffer,
                   tr->data_size);
    // 서비스 프로세스는 이 버퍼를 mmap으로 이미 바라보고 있음
    // → 추가 복사 없이 onTransact()에서 직접 읽음
}
```

### 3. 서비스 측 Binder 스레드 풀

```cpp
// frameworks/native/libs/binder/ProcessState.cpp
// 앱 프로세스 시작 시 자동으로 호출됨

sp<ProcessState> ProcessState::self() {
    // 싱글톤: 프로세스당 하나의 ProcessState
    return gProcess;
}

ProcessState::ProcessState(const char* driver)
{
    mDriverFD = open_driver(driver);  // /dev/binder 열기
    // 수신 버퍼 4MB mmap
    mVMStart = mmap(nullptr, BINDER_VM_SIZE, PROT_READ,
                    MAP_PRIVATE | MAP_NORESERVE, mDriverFD, 0);
}

void ProcessState::startThreadPool()
{
    // 첫 번째 Binder 스레드 시작 (이후 드라이버가 필요시 더 생성)
    spawnPooledThread(true);
}

void ProcessState::spawnPooledThread(bool isMain)
{
    sp<Thread> t = new PoolThread(isMain);
    t->run(makeBinderThreadName().string());
}
```

```java
// frameworks/base/core/java/android/app/ActivityThread.java
// 앱 메인 진입점
public static void main(String[] args) {
    // ...
    // Binder 스레드 풀 시작
    android.os.Process.setThreadPriority(
            android.os.Process.THREAD_PRIORITY_FOREGROUND);

    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);

    // 내부적으로 ProcessState.startThreadPool() 호출
    // → 앱도 Binder 서버가 됨 (AMS에서 콜백을 받기 위해)
}
```

```java
// 스레드 풀 최대 크기
// frameworks/native/libs/binder/ProcessState.cpp
#define DEFAULT_MAX_BINDER_THREADS 15
// BINDER_SET_MAX_THREADS ioctl로 설정 (기본 15 + 메인 스레드 1 = 16개)

// 앱이 명시적으로 변경할 경우 (일반적으로 필요 없음):
ProcessState::self()->setThreadPoolMaxThreadCount(8);
```

### 4. 동기 vs FLAG_ONEWAY 비동기

```java
// frameworks/base/core/java/android/os/IBinder.java

// 동기 트랜잭션 (기본값, flags=0)
// → 서비스의 onTransact() 완료될 때까지 호출 스레드 블록
// → reply Parcel에 결과가 채워짐
boolean transact(int code, Parcel data, Parcel reply, int flags=0);

// oneway 트랜잭션 (flags=FLAG_ONEWAY = 1)
// → 드라이버에 전달 즉시 반환 (서비스 처리 대기 없음)
// → reply Parcel은 의미 없음 (null 또는 빈 Parcel)
// → RemoteException 발생 시 전파 안 됨 (클라이언트는 알 수 없음)
boolean transact(int code, Parcel data, Parcel reply, int flags=FLAG_ONEWAY);
```

```c
// drivers/android/binder.c (단순화)
static void binder_transaction(...)
{
    if (flags & TF_ONE_WAY) {
        // oneway: 타깃 프로세스 큐에 넣고 즉시 반환
        // → 클라이언트는 대기하지 않음
        t->flags |= TF_ONE_WAY;
        binder_enqueue_work(target_proc, &t->work);
        // 클라이언트로 "접수됨" 응답 전송
        binder_send_reply(thread, NULL, 0);
    } else {
        // 동기: 서비스가 BC_REPLY를 보낼 때까지 클라이언트 블록
        binder_enqueue_work(target_proc, &t->work);
        thread->transaction_stack = t;
        // 클라이언트 스레드는 여기서 잠듦 (epoll_wait)
    }
}
```

### 5. oneway 큐와 그 한계

```c
// drivers/android/binder.c
// oneway 트랜잭션은 타깃 프로세스별 큐에 쌓임
// 큐 한계: BINDER_TRANSACTION_BUFFER_SIZE = 4MB 중 일부
// 정확한 한계는 커널 버전마다 다르지만 일반적으로 수십~수백 개

// 큐가 가득 찬 경우:
// → binder_enqueue_work 실패
// → 클라이언트에 BR_FAILED_REPLY 반환
// → transact() false 반환
// → 호출자 측에서 RemoteException 발생

// 실제 동작 확인:
// adb shell cat /sys/kernel/debug/binder/proc/<pid>
// → "async todo: <n>" : 현재 대기 중인 oneway 트랜잭션 수
```

```java
// oneway 큐 한계에 부딪히는 실제 시나리오
// 예: 빠른 빈도로 콜백을 보내는 경우

// 잘못된 패턴 (oneway 콜백을 너무 빠르게 보냄)
for (int i = 0; i < 1000; i++) {
    callback.onProgress(i);  // oneway 메서드 → 큐에 1000개 쌓임
    // → 큐 한계 초과 → 일부 콜백 유실
}

// 올바른 패턴
for (int i = 0; i < 1000; i++) {
    callback.onProgress(i);
    if (i % 100 == 0) {
        Thread.sleep(10);  // 소비 시간 확보
    }
}
```

---

## 💻 실험으로 확인하기

```bash
# Binder 스레드 풀 상태 확인 (system_server 예시)
adb shell cat /sys/kernel/debug/binder/proc/$(adb shell pidof system_server)
# 출력에서 "threads" 섹션 확인:
# thread 4521: l 11  ← l=looping(대기), 11=상태코드
# thread 4522: l 00  ← 유휴 스레드
# thread 4523: l 12  ← 트랜잭션 처리 중

# 현재 진행 중인 Binder 트랜잭션 확인
adb shell cat /sys/kernel/debug/binder/transactions
# from <pid>:<tid> to <pid>:<tid>, code=<n>, flags=<f>, ...

# oneway 큐 깊이 모니터링
adb shell cat /sys/kernel/debug/binder/proc/<pid> | grep "async todo"

# Parcel 직렬화 시간 측정 (Android 개발자 옵션에서 GPU 렌더링 분석 활성화 후)
# Perfetto trace에서 "binder transaction" 슬라이스 확인
adb shell perfetto -o /data/misc/perfetto-traces/trace.pb -t 5s \
  sched binder_driver binder_lock
```

```java
// Parcel 직렬화 직접 실험
Parcel p = Parcel.obtain();
long start = SystemClock.elapsedRealtimeNanos();

// 다양한 타입 직렬화 비용 측정
for (int i = 0; i < 10000; i++) {
    p.setDataPosition(0);
    p.writeInt(42);
    p.writeLong(123456789L);
    p.writeString("hello world");
}
long elapsed = SystemClock.elapsedRealtimeNanos() - start;
Log.d("Parcel", "10000 writes: " + (elapsed / 1000000) + "ms");
p.recycle();
```

---

## ⚡ 성능 임팩트

```
트랜잭션 유형별 레이턴시 (참고치):
  동기, 소형 (< 1KB):      30~100 μs
  동기, 중형 (100KB):      200~500 μs (복사 비용 증가)
  oneway, 소형:            15~50 μs (reply 대기 없음)

스레드 풀 포화 시나리오:
  기본 최대 16개 스레드
  16개 모두 동기 트랜잭션 대기 중이면
  → 새 트랜잭션이 들어와도 처리 스레드 없음
  → 클라이언트에서 "Binder thread pool exhausted" 오류 로그

Parcel 재사용 효과:
  obtain()은 풀에서 재사용 (JNI mmap 버퍼도 재사용)
  recycle() 빠뜨리면 GC 대상 → 다음 GC까지 메모리 점유
  대규모 IPC 시 recycle()은 GC pause 10~30% 감소

oneway의 CPU 절감:
  동기: 클라이언트 스레드가 블록 → 스케줄러에 반환 → 컨텍스트 스위치 2회
  oneway: 블록 없음 → 컨텍스트 스위치 최소
  → UI 스레드에서 콜백 전달 등 빈번한 단방향 통신에 유리
```

---

## 🤔 트레이드오프

```
동기 트랜잭션 (기본):
  ✅ 결과 즉시 반환 (RPC 의미론 완벽)
  ✅ 예외 전파 가능 (서비스 오류를 클라이언트가 알 수 있음)
  ❌ 호출 스레드 블록 → 메인 스레드 ANR 위험
  ❌ 서비스 데드락 시 클라이언트도 데드락

oneway 트랜잭션:
  ✅ 호출 즉시 반환 → 메인 스레드 안전
  ✅ 서비스 지연이 클라이언트에 전파되지 않음
  ❌ 결과 반환 불가 (void만 가능)
  ❌ 예외 전파 없음 (서비스 오류 알 수 없음)
  ❌ 큐 한계 초과 시 조용히 유실

Binder 스레드 풀 크기 조정:
  기본 16개로 대부분 충분
  system_server: 31개로 늘림 (많은 앱을 동시 서비스)
  앱이 서버 역할을 하는 경우 (Bound Service) 기본값 대부분 충분
  무조건 늘리면: 스택 메모리 증가 (스레드당 ~1MB)
```

---

## 📌 핵심 정리

```
Parcel
  고성능 이진 마샬링 버퍼 (리플렉션 없음)
  타입별 native 함수로 직접 쓰기/읽기
  순서 기반 직렬화 → 쓴 순서대로 읽어야 함
  obtain()/recycle()로 풀 재사용

1회 복사 메커니즘
  서비스 프로세스 mmap → 커널 Binder 버퍼 매핑
  클라이언트 → 커널 버퍼: 1회 copy_from_user
  서비스가 mmap 포인터로 직접 접근: 추가 복사 없음

Binder 스레드 풀 (ProcessState)
  기본 최대 16개 (15 + 메인 스레드)
  드라이버가 필요시 자동 생성 (최대치까지)
  각 스레드가 IPCThreadState 루프로 트랜잭션 처리

동기 vs oneway
  동기 (flags=0):        결과·예외 전파 O, 호출 스레드 블록 O
  oneway (FLAG_ONEWAY):  결과 없음, 예외 전파 X, 즉시 반환
  oneway 큐 한계 초과:   조용한 유실 → 속도 조절 필요
```

---

## 🤔 생각해볼 문제

**Q1.** 메인 스레드에서 동기 Binder 호출이 들어온 서비스가 다시 호출자(클라이언트)의 Binder 메서드를 동기 호출하면 어떻게 되는가?

**Q2.** Binder 스레드 풀이 기본 최대 16개인데, 앱이 동시에 17개의 동기 Binder 요청을 받는 클라이언트를 17개 연결하면 17번째는 어떻게 처리되는가?

**Q3.** `writeStrongBinder(iBinder)`로 Binder 객체를 다른 프로세스로 전달하면 내부적으로 어떤 일이 일어나는가? 수신 측에서 받은 IBinder는 원래 객체와 동일한가?

> 💡 **해설**
>
> **Q1.** 이것이 바로 Binder 데드락의 전형적인 시나리오다. 클라이언트(A)가 서비스(B)를 동기 호출하면 A의 스레드가 블록된다. B가 처리 중에 A의 Binder 메서드를 동기 호출하면, A의 스레드는 이미 B를 기다리며 블록돼 있다. B를 처리하는 스레드가 A에게 요청을 보냈고, A의 블록된 스레드는 B 응답을 기다리므로 순환 대기가 발생한다. Binder 드라이버는 동일한 "transaction stack" 체인을 추적해 이 상황을 탐지하고, 교착 상태를 방지하기 위해 역방향 호출 스레드를 재사용하는 최적화가 있다. 그러나 완전히 해결하지 못하는 경우도 있으므로, 서비스에서 클라이언트를 역호출할 때는 oneway를 쓰거나 별도 스레드를 사용해야 한다.
>
> **Q2.** 17번째 트랜잭션이 들어오면 Binder 드라이버는 서비스 프로세스에 새 스레드 생성을 요청(BR_SPAWN_LOOPER)한다. ProcessState가 최대 스레드 수를 확인하는데, 이미 16개를 다 썼다면 새 스레드를 생성하지 않는다. 17번째 트랜잭션은 드라이버의 대기 큐에 들어가 스레드가 해제될 때까지 기다린다. 클라이언트 측에서는 대기 중인 동안 호출 스레드가 블록된 상태가 유지된다. 일정 시간이 지나면 타임아웃 없이 계속 기다리므로, 서비스 스레드 풀이 모두 장시간 점유되면 클라이언트들이 무한정 블록될 수 있다.
>
> **Q3.** 드라이버가 `binder_transaction_data.offsets` 배열에 기록된 Binder 객체 위치를 파악하고, 수신 프로세스에 새로운 Binder 참조(핸들 번호)를 할당한다. 송신 측의 BBinder 포인터가 수신 측에서는 새 핸들 번호로 매핑된다. 수신 측에서 `readStrongBinder()`를 호출하면 그 핸들을 가리키는 `BpBinder`(또는 `BinderProxy`)가 반환된다. 즉, 수신 측이 받은 것은 원래 객체가 아니라 원래 객체를 가리키는 프록시다. 중요한 점은 이 핸들을 통해 다시 `transact()`를 보내면 원래 객체(송신 측의 BBinder)가 처리한다는 것이다.

---

<div align="center">

**[⬅️ 이전: AIDL](./03-aidl.md)** | **[다음: Binder 토큰과 권한 ➡️](./05-binder-token-and-permission.md)**

</div>
