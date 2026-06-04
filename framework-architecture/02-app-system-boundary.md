# 앱과 시스템의 경계 — 모든 호출이 IPC인 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 앱이 별도 프로세스에서 실행되는 이유는 무엇인가?
- 시스템 서비스(AMS·WMS·PMS)는 왜 반드시 IPC로만 대화해야 하는가?
- `getSystemService(Context.ACTIVITY_SERVICE)` 한 줄이 실제로 무엇을 반환하는가?
- 직접 메서드 호출처럼 보이는 API가 실제로는 Binder 프록시인 이유는?
- `startActivity()`를 호출하면 내부적으로 몇 번의 프로세스 경계를 넘는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 신뢰할 수 없는 코드가 신뢰할 수 있는 시스템을 제어해야 한다

앱은 수십만 개다. 각 앱은 Google이 심사하지만 완벽하지 않다. 악의적이거나 버그가 있는 앱이 시스템 서비스(화면 그리기·패키지 설치·연락처 접근)를 직접 호출할 수 있다면?

```
가상의 위험 시나리오 (프로세스 격리가 없다면):

// 악성 앱 코드
ActivityManagerService ams = SystemServer.getAMS(); // 직접 참조 획득
ams.forceStopPackage("com.kakaobank.app", ...);     // 뱅킹 앱 강제 종료
ams.grantPermission("com.malware", "READ_CONTACTS"); // 권한 자가 부여

// 단순 버그가 있는 앱
ActivityManagerService ams = ...;
ams.internalList.clear();  // AMS 내부 상태 파괴 → 단말 재시작
```

이것이 가능하면 안 된다. 해결책은 **프로세스 분리**다.

```
현실:

앱 프로세스 (UID: 10134)          system_server 프로세스 (UID: 1000)
┌─────────────────────────┐       ┌───────────────────────────────┐
│ MainActivity            │       │ ActivityManagerService        │
│ ViewModel               │  IPC  │ WindowManagerService          │
│ Retrofit                │ ────▶ │ PackageManagerService         │
│ Room                    │       │ PowerManagerService           │
│                         │       │ ...100여 개 서비스            │
└─────────────────────────┘       └───────────────────────────────┘
         앱 개발자 코드                    Google 시스템 코드
         격리된 UID                       UID 1000 (system)

→ 앱은 system_server 메모리에 직접 접근 불가
→ 모든 통신은 IPC (Binder) 를 통해, 커널이 중개
→ 커널이 "UID 10134는 이 작업 권한이 있나?" 검사
```

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "getSystemService는 로컬 객체를 반환한다"

```kotlin
// ❌ 잘못된 이해
val am = getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager
// → "ActivityManager 객체가 메모리에 만들어졌다"
// → "이 객체가 액티비티를 관리한다"
// → "같은 프로세스 안에 있다"

// ✅ 실제:
// ActivityManager는 Binder 프록시다
// 실제 ActivityManagerService는 system_server 프로세스에 있음
// am.getRunningAppProcesses() 호출 → Binder 트랜잭션 → system_server → 응답
// 반환값이 로컬 자바 객체로 보이지만 내부는 원격 호출
```

### Before: 흔한 오해 2 — "같은 기기니까 IPC는 소켓 통신이겠지"

```
❌ 잘못된 이해:
  "앱과 시스템이 소켓(TCP/UDP)으로 통신한다"
  "파이프나 공유 메모리를 쓴다"

✅ 실제:
  안드로이드는 Binder라는 전용 IPC 메커니즘 사용
  /dev/binder 커널 드라이버가 통신을 중개
  
  소켓·파이프 대신 Binder를 쓰는 이유:
  - 신원 확인: 커널이 호출자 UID/PID를 보장 (소켓은 위조 가능)
  - 객체 전달: 인터페이스를 객체처럼 넘길 수 있음 (소켓은 바이트 스트림)
  - 효율성: 단 한 번의 메모리 복사 (소켓은 두 번)
  → Binder의 세부는 챕터 2에서 깊게 다룬다
```

---

## ✨ 올바른 이해와 패턴

### After: 앱이 시스템 서비스를 호출하는 실제 경로

```
앱 프로세스                          system_server 프로세스
─────────────────────────────────    ────────────────────────────────
ActivityManager (프록시)              ActivityManagerService (실제)
  │                                        │
  │ 1. am.startActivity(intent)            │
  │                                        │
  ▼                                        │
IActivityManager.Stub.Proxy               │
  │                                        │
  │ 2. Binder.transact(START_ACTIVITY,..)  │
  │    → /dev/binder ioctl                 │
  ▼                                        │
[커널: Binder 드라이버]                    │
  │ 3. 커널이 호출자 UID 확인              │
  │    데이터 복사 또는 mmap               │
  │    system_server 스레드 풀 깨움        │
  │                                        ▼
  │                              IActivityManager.Stub.onTransact()
  │                                        │
  │                              4. AMS.startActivity() 실행
  │                                 권한 검사, 프로세스 관리
  │                                        │
  │ 5. 결과 반환 (Binder 역방향)           │
  ▼                                        │
앱: startActivity 반환 완료
```

### After: getSystemService 한 줄의 실제 의미

```kotlin
// 앱 코드
val am = context.getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager

// 내부 동작 (단순화):

// 1단계: ContextImpl.getSystemService
// frameworks/base/core/java/android/app/ContextImpl.java
// AOSP 경로: frameworks/base/core/java/android/app/ContextImpl.java
fun getSystemService(name: String): Any? {
    return SystemServiceRegistry.getSystemService(this, name)
}

// 2단계: SystemServiceRegistry가 캐시된 Fetcher 호출
// 앱 시작 시 ServiceManager에서 Binder 핸들을 받아
// ActivityManager 프록시 객체를 만들어 두었음

// 3단계: 반환되는 ActivityManager 내부
// IActivityManager mService = IActivityManager.Stub.asInterface(binder)
// → binder는 system_server 안의 AMS를 가리키는 Binder 토큰

// 결론:
// getSystemService 자체는 로컬 캐시 조회 (빠름)
// 반환된 객체의 메서드 호출 → Binder 트랜잭션 (ms 단위)
```

---

## 🔬 내부 동작 원리 — 프록시-스텁 패턴

### 1. AIDL이 만들어내는 프록시와 스텁

```java
// IActivityManager.aidl → 빌드 시 아래 코드 자동 생성
// AOSP 경로: frameworks/base/core/java/android/app/IActivityManager.aidl

// 앱 프로세스에 존재 (프록시)
public static class Proxy implements IActivityManager {
    private IBinder mRemote;

    @Override
    public ComponentName startService(IApplicationThread caller, Intent service, ...) {
        Parcel _data = Parcel.obtain();
        Parcel _reply = Parcel.obtain();
        // 인자를 Parcel에 직렬화
        _data.writeStrongBinder(caller.asBinder());
        _data.writeTypedObject(service, 0);
        // Binder 트랜잭션 실행 (여기서 system_server로 건너감)
        mRemote.transact(Stub.TRANSACTION_startService, _data, _reply, 0);
        // 결과 역직렬화
        ComponentName _result = ComponentName.readFromParcel(_reply);
        return _result;
    }
}

// system_server 프로세스에 존재 (스텁)
// AOSP 경로: frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java
public abstract static class Stub extends Binder implements IActivityManager {
    @Override
    public boolean onTransact(int code, Parcel data, Parcel reply, int flags) {
        switch (code) {
            case TRANSACTION_startService: {
                IApplicationThread caller = IApplicationThread.Stub.asInterface(
                        data.readStrongBinder());
                Intent service = data.readTypedObject(Intent.CREATOR);
                // 실제 로직 실행
                ComponentName result = this.startService(caller, service, ...);
                reply.writeTypedObject(result, 0);
                return true;
            }
        }
    }
}
```

### 2. ServiceManager — Binder 디렉토리

```java
// 앱이 "activity" 서비스의 Binder를 처음 얻는 방법
// AOSP 경로: frameworks/base/core/java/android/os/ServiceManager.java

// ServiceManager 자체도 Binder로 접근 (특별한 핸들 0)
public static IBinder getService(String name) {
    try {
        IBinder service = sCache.get(name);
        if (service != null) {
            return service;
        } else {
            return Binder.allowBlocking(rawGetService(name));
        }
    } catch (RemoteException e) {
        Log.e(TAG, "error in getService", e);
    }
    return null;
}

// "activity" → system_server 안의 AMS Binder 핸들 반환
// 앱 프로세스는 이 핸들로 Proxy 객체 생성
// → 이후 모든 AMS 호출은 이 핸들을 통해 Binder 트랜잭션
```

### 3. 앱 시작 시 Binder 프록시가 준비되는 시점

```java
// ActivityThread.main() (앱 진입점)
// AOSP 경로: frameworks/base/core/java/android/app/ActivityThread.java
public static void main(String[] args) {
    // ...
    Looper.prepareMainLooper();

    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);
    // attach 내부에서 AMS에 bindApplication 요청
    // AMS가 ApplicationThread (역방향 Binder) 등록
    // 이후 AMS → 앱 방향 콜백도 Binder로 이루어짐

    Looper.loop();
}
```

---

## 💻 실험으로 확인하기

### 실험 1: Binder 트랜잭션 카운트 확인

```bash
# 앱 실행 중 Binder 트랜잭션 통계
adb shell cat /sys/kernel/debug/binder/stats | grep -A 5 "proc"

# 특정 PID의 Binder 사용량
PID=$(adb shell pidof com.example.app)
adb shell cat /sys/kernel/debug/binder/proc/$PID
```

### 실험 2: getSystemService 반환 객체 타입 확인

```kotlin
// 개발 빌드에서 확인
val am = getSystemService(Context.ACTIVITY_SERVICE)
Log.d("TAG", am.javaClass.name)
// 출력: android.app.ActivityManager

val field = am.javaClass.getDeclaredField("mService")
field.isAccessible = true
val service = field.get(am)
Log.d("TAG", service.javaClass.name)
// 출력: android.app.IActivityManager$Stub$Proxy ← 프록시임을 확인
```

### 실험 3: 프로세스 경계 확인

```bash
# 앱 프로세스와 system_server가 별도 PID를 가짐을 확인
adb shell ps -A | grep -E "system_server|com.example.app"

# system_server UID는 1000 (system)
# 앱 UID는 10000+ (u0_a...)
# → 완전히 다른 프로세스 공간
```

---

## ⚡ 성능 임팩트

```
Binder 트랜잭션 비용 (실측 기준, Pixel 7 Android 14):

  단순 트랜잭션 (작은 Parcel): ~80~200 마이크로초
  복잡한 트랜잭션 (큰 Parcel): ~0.5~2 밀리초

실제 예:
  startActivity() → AMS 왕복: ~3~10ms
  getPackageInfo()           : ~1~3ms
  bindService()              : ~5~15ms

자주 호출하면 어떻게 되나:
  매 프레임(16ms) getSystemService → 트랜잭션 → 즉시 성능 문제
  getSystemService 반환값은 캐시해두어야 함
  ActivityManager.getRunningAppProcesses() 같은 "조회" API는
  루프 안에서 호출 금지

프록시 캐싱:
  ContextImpl 내부에서 서비스 프록시는 이미 캐시됨
  getSystemService 자체는 빠름 (~수 μs 해시맵 조회)
  반환된 객체의 메서드 호출이 비쌈
```

---

## 🤔 트레이드오프

```
앱-시스템 IPC 강제의 장점:
  ✅ 보안 경계 — 앱이 시스템 내부 상태 직접 조작 불가
  ✅ 안정성 — 앱 크래시가 system_server에 전파되지 않음
  ✅ 권한 시스템 — 커널이 호출자 UID를 보장하므로 권한 우회 불가
  ✅ 다중 앱 지원 — system_server가 모든 앱을 중앙에서 조율

앱-시스템 IPC 강제의 단점:
  ❌ 모든 시스템 API 호출에 IPC 비용 (~0.1~10ms)
  ❌ TransactionTooLargeException — Parcel 크기 제한 (~1MB)
  ❌ 메인 스레드에서 Binder 호출 시 ANR 위험
  ❌ 데드락 — 앱과 system_server가 서로의 Binder 응답을 대기

언제 문제가 되나:
  Intent에 너무 큰 Bitmap 직접 첨부 → TransactionTooLargeException
  메인 스레드에서 bindService → Binder 대기 → ANR
  → 해결: startActivity에는 경량 데이터만, 큰 데이터는 파일/ContentProvider
```

---

## 📌 핵심 정리

```
핵심 원칙: 앱은 별도 프로세스, 시스템은 system_server 프로세스

프로세스 격리가 주는 것
  메모리 격리 — 앱이 system_server 메모리 읽기/쓰기 불가
  UID 격리   — 커널이 호출자 신원을 보장
  크래시 격리 — 앱 죽어도 system_server 살아있음

getSystemService의 실체
  반환값 = Binder 프록시 객체
  메서드 호출 = Binder 트랜잭션 = 프로세스 경계 초과
  getSystemService 자체는 캐시 조회 (빠름)
  반환된 객체 메서드 호출이 비쌈

Binder 프록시-스텁 패턴
  프록시: 앱 프로세스에 있는 가짜 인터페이스
  스텁:   system_server에 있는 실제 구현
  AIDL:  이 양쪽 코드를 자동 생성

다음 챕터 예고
  이 Binder가 실제로 어떻게 동작하나? → Chapter 2
  system_server 내부에는 뭐가 있나?   → Chapter 3
```

---

## 🤔 생각해볼 문제

**Q1.** `startActivity(intent)` 호출 시 Intent 안에 1MB짜리 Bitmap을 `putExtra`로 넣으면 어떤 예외가 발생하며 왜 그런 제한이 존재하는가? 큰 이미지를 다른 액티비티에 넘기려면 어떻게 해야 하는가?

**Q2.** AMS가 앱 프로세스를 죽이고 싶을 때(백그라운드 메모리 회수)는 어떤 방향의 Binder 호출을 사용하는가? 앱 → system_server 방향인가, system_server → 앱 방향인가? 이것이 가능한 구조적 이유는?

**Q3.** 두 앱 A와 B가 서로 `bindService`로 직접 Binder 통신을 하는 것도 가능하다. 이 경우 system_server(AMS)는 어떤 역할을 하는가? 완전히 배제되는가, 아니면 관여하는가?

> 💡 **해설**
>
> **Q1.** `TransactionTooLargeException`이 발생한다. Binder 트랜잭션은 커널 내 공유 버퍼를 사용하는데, 이 버퍼는 프로세스당 약 1MB로 제한된다. Intent를 Binder로 전송하려면 Parcel로 직렬화해야 하므로 이 제한에 걸린다. 제한이 존재하는 이유는 커널 공유 메모리를 무제한 허용하면 메모리 고갈 및 DoS 공격이 가능하기 때문이다. 큰 이미지를 전달하려면 `FileProvider`로 파일 URI를 공유하거나, `ContentProvider`를 통해 스트림으로 읽게 하거나, 공유 메모리(`MemoryFile`/`SharedMemory`)를 사용해야 한다. 데이터 자체가 아닌 "어디서 읽을 수 있는지(URI)"를 Intent에 넣는 것이 올바른 패턴이다.
>
> **Q2.** system_server → 앱 방향이다. 앱이 시작될 때 AMS에 `ApplicationThread`라는 Binder 인터페이스를 역방향으로 등록한다. AMS는 이 `ApplicationThread` Binder를 통해 앱 프로세스에 `scheduleExit()`, `scheduleSuicideRequest()` 등을 호출할 수 있다. 이것이 가능한 이유는 Binder가 양방향 통신을 지원하기 때문이다. 앱 → system_server 방향의 Binder(프록시)와, system_server → 앱 방향의 Binder(ApplicationThread)가 모두 존재한다. 결국 system_server는 앱 프로세스에 "스스로 종료하라"고 지시하거나, 직접 `Process.killProcess`로 OS 레벨에서 시그널을 보내 종료시킨다.
>
> **Q3.** AMS는 `bindService` 과정에서 반드시 관여한다. 앱 A가 앱 B의 서비스에 `bindService`를 호출하면, 이 요청이 AMS에 먼저 전달된다. AMS는 B 프로세스가 살아있는지 확인하고, 없으면 Zygote를 통해 새로 생성한다. B의 서비스가 준비되면 AMS가 A에게 B의 `IBinder` 핸들을 전달(`ServiceConnection.onServiceConnected`)한다. 이후 A-B 간 직접 Binder 통신은 AMS를 거치지 않는다. 즉 AMS는 "연결 중개자"이고, 연결 수립 후의 데이터 전송은 A-B 직접 채널이다. AMS는 B의 서비스 생명주기 관리(언제 살리고 죽일지)는 계속 관여한다.

---

<div align="center">

**[⬅️ 이전: 계층 구조](./01-layered-architecture.md)** | **[다음: system_server 프로세스 ➡️](./03-system-server.md)**

</div>
