# 한계와 함정 — TransactionTooLarge·oneway 큐·데드락

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `TransactionTooLargeException`이 ~1MB에서 발생하는 이유는 정확히 무엇인가?
- `oneway` 큐가 가득 차면 어떤 증상이 나타나는가?
- Binder 데드락은 어떤 시나리오에서 발생하고 어떻게 감지하는가?
- 메인 스레드에서 시스템 서비스를 동기 호출할 때의 위험은?
- `Bundle`에 큰 데이터를 넣어 Activity를 시작할 때 실제로 어떤 일이 벌어지는가?

---

## 🔍 왜 이게 존재하는가

### Binder는 범용 데이터 전송 채널이 아니다

Binder의 설계 목적은 고성능 메서드 호출 RPC다. 소형 구조체와 기본 타입 인자를 빠르게 주고받는 것에 최적화돼 있다. 제약이 있는 것은 설계 미숙이 아니라 의도된 트레이드오프다.

문제는 이 제약을 모르고 Binder를 범용 데이터 전송 채널로 쓰거나, 메인 스레드에서 무분별하게 동기 호출을 남발할 때 발생한다. 이 문서는 가장 자주 만나는 함정과 그 원인, 해결책을 다룬다.

---

## 😱 잘못된 이해

### Before: Intent에 뭘 넣어도 괜찮다

```java
// ❌ 잘못된 사용
// Activity를 시작할 때 큰 데이터를 통째로 넣기
Intent intent = new Intent(this, TargetActivity.class);
intent.putExtra("bitmap", largeByteArray);  // 5MB 바이트 배열
startActivity(intent);
// → TransactionTooLargeException: 5MB > ~1MB 한계

// ✅ 올바른 방법
// 공유 메모리, 파일, DB를 통해 데이터를 별도 저장하고
// Intent에는 참조(URI, ID)만 전달
intent.putExtra("data_uri", uri);           // 수 바이트
```

### Before: oneway이면 아무리 빨리 호출해도 된다

```java
// ❌ 잘못된 이해
// oneway는 비동기니까 빠르게 반복 호출해도 문제없다

for (int i = 0; i < 10000; i++) {
    progressCallback.onProgress(i);  // oneway
}
// → 큐 가득 참 → 일부 유실, 또는 서비스 응답 없음

// ✅ 올바른 방법
// 속도 조절 또는 배치 처리
int[] batch = new int[100];
// 100개 모아서 한 번에 전송
progressCallback.onProgressBatch(batch);
```

---

## ✨ 올바른 이해와 패턴

### Binder의 주요 제약 한눈에 보기

```
┌────────────────────────────┬──────────────────────────────────────────┐
│ 제약                        │ 근거                                      │
├────────────────────────────┼──────────────────────────────────────────┤
│ 트랜잭션 버퍼 ~1MB          │ 프로세스당 mmap 버퍼 4MB, 여러 트랜잭션 공유│
│ 스레드 풀 최대 16개         │ ProcessState 기본값, 스택 메모리 제한       │
│ oneway 큐 깊이 한계         │ 드라이버 비동기 큐 메모리 제한              │
│ 동기 호출 = 호출 스레드 블록 │ 설계 의도 (RPC 의미론)                     │
│ 예외 전파 제한              │ RuntimeException은 서비스 크래시 유발       │
└────────────────────────────┴──────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리

### 1. TransactionTooLargeException — 1MB 한계의 출처

```c
// drivers/android/binder.c
#define BINDER_VM_SIZE ((1 * 1024 * 1024) - (4096 * 2))
// 1MB - 8KB ≈ 1,040,384 바이트

// 각 프로세스의 Binder 수신 버퍼는 최대 4MB로 mmap
// 단, 동시에 여러 트랜잭션이 이 버퍼를 사용
// 단일 트랜잭션이 사용할 수 있는 크기는 더 작음

static struct binder_buffer *binder_alloc_new_buf(
        struct binder_alloc *alloc, size_t data_size, ...)
{
    // 사용 가능한 연속 공간을 찾음
    // data_size + offsets_size > 가용 공간이면 실패
    if (size > alloc->buffer_size) {
        // → 커널이 BR_FAILED_REPLY 반환
        // → IPCThreadState가 FAILED_TRANSACTION 반환
        // → Proxy가 TransactionTooLargeException throw
        return ERR_PTR(-ENOSPC);
    }
}
```

```java
// frameworks/base/core/java/android/os/BinderProxy.java
public boolean transact(int code, Parcel data, Parcel reply, int flags)
        throws RemoteException {
    // ...
    boolean result = transactNative(code, data, reply, flags);
    if (!result && data.dataSize() > 800 * 1024) {
        // 데이터가 크고 실패했으면 TransactionTooLargeException
        throw new TransactionTooLargeException();
    }
    return result;
}
```

```java
// 실제로 TransactionTooLargeException이 나는 경우들

// 1. Activity 시작 시 큰 Bundle
Intent intent = new Intent(this, DetailActivity.class);
intent.putExtra("large_data", hugeByteArray);  // 2MB+
startActivity(intent);  // → TransactionTooLargeException

// 2. Fragment 인자에 큰 데이터
Bundle args = new Bundle();
args.putSerializable("data", largeSerializableObject);
fragment.setArguments(args);  // 저장 시에는 OK
// → 나중에 시스템이 Fragment 상태 복원 시 Binder 통해 전달 → 폭탄

// 3. onSaveInstanceState에서 큰 데이터 저장
@Override
protected void onSaveInstanceState(Bundle outState) {
    outState.putByteArray("image", largeImageBytes);  // 위험!
    // 백그라운드 → 복원 시 TransactionTooLargeException
}

// 4. ContentProvider에서 큰 Cursor 반환
// Cursor 데이터가 Binder 버퍼를 통해 전달됨 (BulkCursorToCursorAdapter)
```

```java
// 올바른 해결책

// 방법 1: 데이터를 파일/DB에 저장하고 참조만 전달
File tempFile = File.createTempFile("data", ".bin");
// largeData를 tempFile에 쓰기
intent.putExtra("data_path", tempFile.getAbsolutePath());

// 방법 2: SharedMemory (Android 8.1+, API 27+)
SharedMemory sharedMem = SharedMemory.create("large_data", size);
ByteBuffer buffer = sharedMem.mapReadWrite();
buffer.put(largeData);
SharedMemory.unmap(buffer);
intent.putExtra("shared_mem", sharedMem);

// 방법 3: ContentProvider + URI
// largeData를 ContentProvider에 저장
Uri dataUri = contentResolver.insert(MyProvider.CONTENT_URI, values);
intent.putExtra("data_uri", dataUri);
```

### 2. oneway 큐 한계 — 조용한 유실

```c
// drivers/android/binder.c
// oneway 트랜잭션은 proc의 todo 리스트에 쌓임
static void binder_transaction(struct binder_proc *proc,
                                struct binder_thread *thread, ...)
{
    if (t->flags & TF_ONE_WAY) {
        // 타깃 프로세스의 비동기 큐에 추가
        if (target_node->has_async_transaction) {
            // 이미 처리 중인 oneway가 있으면 큐에 적재
            // 큐 크기 제한: 버퍼의 절반 이상이 oneway로 채워지면 거부
            if (target_alloc->oneway_spam_detection_enabled &&
                target_alloc->pid_stats[..].oneway_spam_detected) {
                // Android 12+: 스팸 감지 → BR_TRANSACTION_PENDING_FROZEN
                binder_send_failed_reply(t, BR_FROZEN_REPLY);
                return;
            }
        }
    }
}
```

```java
// oneway 큐 한계에 부딪히는 증상:
// 1. 클라이언트에서 DeadObjectException (target frozen)
// 2. 서비스가 이전 oneway를 소화하지 못해 콜백 유실
// 3. logcat에서 "binder: 1234:5678 transaction failed 29189/-22"

// 모니터링 방법:
adb shell cat /sys/kernel/debug/binder/proc/<pid>
// "async todo: 15" → 15개 대기 중
// 이 숫자가 계속 증가하면 소비 속도 < 생산 속도 → 문제

// 대응 방법:
// 1. 전송 속도 조절 (ThrottleQueue 패턴)
// 2. 배치: 여러 이벤트를 List로 묶어 한 번에 전달
// 3. oneway 대신 동기 호출로 역압(back-pressure) 구현
```

### 3. 데드락 시나리오

```
시나리오 1: A → B, B → A 순환 대기

프로세스 A (앱)              프로세스 B (system_server)
thread-A1: serviceB.call()  ─────────────────────────▶ Binder 스레드 B1 실행 중
           (블록: B1 응답 대기)                           B1: serviceA.callback()
                          ◀─────────────────────────── (블록: A 응답 대기)

결과:
  A의 thread-A1: B1의 응답 기다리며 블록
  B의 thread-B1: A의 응답 기다리며 블록
  → 양쪽 모두 블록 상태 → 데드락
```

```
Binder가 제공하는 부분적 해결책:
  Binder 드라이버가 "transaction stack"을 추적
  A → B 트랜잭션이 진행 중일 때
  B → A 역방향 호출이 들어오면
  드라이버가 A의 블록된 스레드를 재사용해서 B의 요청 처리 시도
  → 완전한 해결책은 아님 (스레드 풀 고갈 시 한계)

근본적 해결책:
  1. 서비스가 클라이언트를 역호출할 때 oneway 사용
  2. 콜백을 별도 스레드에서 처리
  3. 순환 호출 구조 자체를 설계에서 제거
```

```java
// 데드락 방지 패턴
// 서비스가 클라이언트 콜백을 호출할 때 oneway 사용
interface IMyCallback {
    oneway void onResult(int code);  // oneway → 역방향 블록 없음
}

// 또는 Handler로 역방향 호출을 비동기로
private final Handler mCallbackHandler = new Handler(Looper.getMainLooper());
public void onResult(int code) {
    mCallbackHandler.post(() -> {
        if (mCallback != null) {
            mCallback.onResult(code);  // 다른 스레드에서 비동기 호출
        }
    });
}
```

### 4. 메인 스레드 블로킹 위험

```java
// ❌ 위험한 패턴: 메인 스레드에서 동기 Binder 호출
// 예: Activity.onCreate()에서
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    // 동기 Binder 호출 → 메인 스레드 블록
    PackageInfo info = getPackageManager().getPackageInfo(
            "com.example.other", PackageManager.GET_PERMISSIONS);
    // getPackageInfo() = PMS로의 동기 Binder 호출
    // PMS가 느리면 (패키지 DB 재스캔 중 등) 수백 ms 지연 가능
    // → 5초 이상 → ANR
}

// ✅ 올바른 패턴: 백그라운드 스레드로 이동
ExecutorService executor = Executors.newSingleThreadExecutor();
executor.execute(() -> {
    PackageInfo info = getPackageManager().getPackageInfo(...);
    runOnUiThread(() -> updateUI(info));
});
```

```
안드로이드가 자동으로 감지하는 엄격 모드 위반:
StrictMode.setThreadPolicy(new StrictMode.ThreadPolicy.Builder()
    .detectAll()
    .penaltyLog()
    .build());
// → Binder 호출이 메인 스레드에서 발생하면 logcat에 경고
// (실제로 모든 Binder 호출이 아니라 느린 것만 감지)

// Perfetto trace에서 확인:
// 메인 스레드 슬라이스에서 "binder transaction" 슬라이스가
// 긴 시간 동안 나타나면 문제
```

### 5. Bundle에 큰 데이터 — ContentProvider 응답 위험

```java
// ContentProvider의 Binder 관련 함정

// ❌ 위험: 쿼리 결과가 너무 크면 Binder 버퍼 초과
Cursor cursor = getContentResolver().query(
        largeDataUri, null, null, null, null);
// → BulkCursorToCursorAdapter가 내부적으로 Binder 사용
// → 결과가 ~1MB 초과 시 TransactionTooLargeException

// ❌ 위험: getType()을 반복 호출 (각각 Binder 트랜잭션)
for (Uri uri : thousandUris) {
    String type = getContentResolver().getType(uri);  // 매번 IPC
    // → 1000번 Binder 호출 = 수십~수백 ms 오버헤드
}

// ✅ 올바른 방법: 배치 쿼리
// ContentProviderOperation 배열로 배치 처리
ArrayList<ContentProviderOperation> ops = new ArrayList<>();
// ops에 여러 작업 추가
getContentResolver().applyBatch(AUTHORITY, ops);  // 단 한 번의 Binder 트랜잭션
```

---

## 💻 실험으로 확인하기

```bash
# TransactionTooLargeException 발생 로그 확인
adb logcat | grep -i "TransactionTooLarge\|transaction failed"

# Binder 버퍼 사용량 확인
adb shell cat /sys/kernel/debug/binder/proc/$(adb shell pidof system_server) \
  | grep -A5 "buffer"
# → free_async_space, total_alloc 등 확인

# 데드락 의심 시: ANR traces 확인
adb shell cat /data/anr/traces.txt | grep -A30 "Binder\|waiting"
# → "waiting to lock" + "held by" 패턴으로 순환 의존 파악

# oneway 큐 깊이 모니터링 (1초 간격)
while true; do
    echo "=== $(date) ==="
    adb shell cat /sys/kernel/debug/binder/proc/<target_pid> \
      | grep "async todo"
    sleep 1
done

# StrictMode 로그 확인 (개발 중)
adb logcat | grep StrictMode
# "StrictMode policy violation: android.os.StrictMode$StrictModeNetworkViolation"
# → 메인 스레드에서 네트워크/Binder 호출
```

```java
// TransactionTooLargeException 방어적 처리
try {
    startActivity(intent);
} catch (TransactionTooLargeException e) {
    // 데이터 크기 확인
    Bundle extras = intent.getExtras();
    if (extras != null) {
        Parcel p = Parcel.obtain();
        extras.writeToParcel(p, 0);
        int size = p.dataSize();
        p.recycle();
        Log.e("IPC", "Bundle size: " + size + " bytes");
    }
    // 데이터 분리 후 재시도
}

// Binder 트랜잭션 크기 사전 확인
private boolean isParcelSafe(Parcel parcel) {
    return parcel.dataSize() < 800 * 1024;  // 1MB의 80% 여유 확보
}
```

---

## ⚡ 성능 임팩트

```
TransactionTooLargeException 비용:
  예외 발생 시 트랜잭션 전체 실패 → 재시도 필요
  재시도 없이 propagation 시 Feature 완전 실패
  → 사전 크기 체크 또는 데이터 분리 필수

메인 스레드 동기 Binder 호출 위험도:
  일반 시스템 서비스 호출 (AMS, WMS): ~30~100 μs → 허용
  PackageManager 조회: ~100 μs ~ 수 ms → 주의
  ContentProvider 조회: ~1 ms ~ 수십 ms → 백그라운드 권장
  네트워크 관련 서비스: 예측 불가 → 반드시 백그라운드

oneway 큐 가득 참의 영향:
  신규 oneway 트랜잭션: BR_FAILED_REPLY
  → 클라이언트에서 DeadObjectException 또는 조용한 실패
  → 이벤트 유실 (콜백 누락)
  → 서비스가 이를 감지하지 못하면 Silent Failure
```

---

## 🤔 트레이드오프

```
1MB 제한 유지의 이유:
  ✅ 악성 앱이 거대 트랜잭션으로 시스템 서비스 DoS 방지
  ✅ 시스템 전체 Binder 버퍼 메모리 총량 제어
  ✅ 빠른 IPC에 집중하는 설계 철학 유지
  ❌ 개발자가 제약을 모르면 런타임 오류

동기 vs 비동기 선택:
  동기 (기본): 코드 간결, 에러 처리 명확, 하지만 스레드 블록
  oneway: 메인 스레드 안전, 하지만 에러 감지 어려움, 큐 한계

데드락 vs 성능:
  oneway로 역방향 호출 → 데드락 방지, 하지만 에러 전파 손실
  동기 역호출 → 에러 전파 가능, 하지만 데드락 위험
  → AOSP 시스템 서비스는 클라이언트 콜백을 oneway로 정의하는 것이 관례
```

---

## 📌 핵심 정리

```
TransactionTooLargeException
  Binder 수신 버퍼 ~1MB 초과 시 발생
  원인: 큰 Bundle, 큰 Parcelable, 큰 byte[]
  해결: 파일/DB/SharedMemory에 저장 후 URI/참조만 전달

oneway 큐 한계
  드라이버의 비동기 큐에 쌓이는 트랜잭션 크기 제한
  큐 포화 시: 신규 oneway 거부 → DeadObjectException 또는 유실
  해결: 전송 속도 제한, 배치, 역압(back-pressure) 구현

데드락 시나리오
  A→B 동기 대기 중, B→A 동기 호출 = 순환 대기
  Binder 드라이버가 부분 완화 (transaction stack 재사용)
  근본 해결: 콜백은 oneway, 역방향 호출은 별도 스레드

메인 스레드 블로킹
  startActivity, getPackageManager().getPackageInfo() 등 = 동기 Binder
  5초 이상 블록 시 ANR
  패턴: StrictMode 활성화로 개발 중 감지 → 백그라운드 이동

실무 원칙
  Intent/Bundle: 참조만 담고 데이터는 외부에
  onSaveInstanceState: 최소한의 ID만 저장
  시스템 서비스 조회: 메인 스레드 절대 금지
  콜백 인터페이스: oneway로 선언이 기본
```

---

## 🤔 생각해볼 문제

**Q1.** `Fragment.setArguments(bundle)`로 5MB 데이터를 담은 Bundle을 설정한 뒤 Activity를 실행하면 즉시 오류가 나는가, 나중에 나는가? 왜 그런가?

**Q2.** 메인 스레드에서 `getPackageManager().getInstalledPackages()`를 호출하면 항상 ANR이 나는가? ANR이 나지 않을 수도 있는 이유는 무엇인가?

**Q3.** Binder 데드락과 일반 뮤텍스 데드락의 감지·해결 방식은 어떻게 다른가? `adb shell cat /data/anr/traces.txt`에서 각각을 어떻게 구분하는가?

> 💡 **해설**
>
> **Q1.** `setArguments(bundle)` 시점에는 오류가 나지 않는다. Bundle은 메모리 객체로 5MB를 담아도 즉시 문제가 없다. 오류는 나중에 나타난다. 시스템이 Activity를 백그라운드로 보내고 상태를 저장할 때(`onSaveInstanceState`), 또는 프로세스 사망 후 복원할 때 Fragment 인자 Bundle이 Binder 트랜잭션을 통해 시스템 서버로 전달된다. 이 시점에 5MB > ~1MB 한계를 초과해 `TransactionTooLargeException`이 발생한다. 개발 중에는 잘 재현되지 않아 프로덕션에서 갑자기 크래시가 나는 경우가 많다. "Don't keep activities" 옵션으로 재현할 수 있다.
>
> **Q2.** 항상 ANR이 나는 것은 아니다. ANR은 메인 스레드가 5초(Activity) 또는 10초(BroadcastReceiver) 이상 블록될 때 발생한다. `getInstalledPackages()`가 30ms에 완료되면 ANR이 없다. 문제는 PMS가 패키지 데이터를 재스캔하거나, 많은 앱이 설치돼 있거나, 저사양 기기에서 I/O가 느릴 때 수백 ms ~ 수 초가 걸릴 수 있다는 것이다. 즉 "항상 ANR"이 아니라 "환경에 따라 ANR 위험"이다. 일관된 재현이 어려워 디버깅이 힘들고, 고사양 테스트 기기에서는 통과하다가 저사양 사용자 기기에서만 ANR이 나는 패턴이 발생한다.
>
> **Q3.** 뮤텍스 데드락은 `traces.txt`에서 "waiting to lock <addr> held by thread X" 패턴으로 보인다. 스레드 스택에 `Object.wait()`, `lock.lock()` 등이 있고, 어떤 스레드가 그 락을 들고 있는지 명시된다. Binder 데드락은 다르다. 스레드 스택에 `BinderProxy.transact()`, `Binder.transact()` 등이 있고, `IPCThreadState::waitForResponse()`에서 블록돼 있다. 한 스레드가 X를 기다리고, X는 Y를 기다리며, Y는 다시 첫 번째 스레드가 속한 프로세스에 Binder 요청을 보낸 상태로 스택에 남아 있는 패턴이 보인다. 두 traces 사이에서 "system_server에서 앱 프로세스로 가는 Binder 요청"과 "앱 프로세스에서 system_server로 가는 Binder 요청"이 동시에 진행 중임을 확인하면 Binder 데드락을 의심할 수 있다.

---

<div align="center">

**[⬅️ 이전: Binder 토큰과 권한](./05-binder-token-and-permission.md)** | **[홈으로 🏠](../README.md)**

</div>
