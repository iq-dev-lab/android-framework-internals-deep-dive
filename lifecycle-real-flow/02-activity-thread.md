# ActivityThread와 ApplicationThread — 앱 프로세스의 진짜 main

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `ActivityThread`가 앱 프로세스의 진정한 메인 클래스인 이유는 무엇인가?
- `ApplicationThread`는 무엇이고 `ActivityThread`와 어떤 관계인가?
- AMS의 Binder 콜백이 어떻게 메인 스레드의 `H` 핸들러로 마샬링되는가?
- `mActivities`, `mServices` 같은 내부 자료구조는 어떤 정보를 추적하는가?
- 앱 개발자가 직접 다루지 않는데 이걸 알아야 하는 이유는 무엇인가?

---

## 🔍 왜 이게 존재하는가

안드로이드 앱을 시작하면 JVM 위에서 실행되는 첫 번째 사용자 코드는 `Application.onCreate()`다. 하지만 **그 이전에** 누군가가 `Looper`를 준비하고, AMS에 자신을 등록하고, 생명주기 명령을 받을 준비를 해야 한다. 그 "누군가"가 바로 `ActivityThread`다.

`ActivityThread`는 `public static void main(String[] args)` 메서드를 갖는다. 즉, Zygote가 fork한 새 프로세스에서 JVM이 진입하는 지점이 바로 `ActivityThread.main()`이다. 개발자에게는 감춰져 있지만, 모든 앱 프로세스에서 가장 먼저 실행되는 코드다.

---

## 😱 흔한 오해

### Before: "앱의 진입점은 Application.onCreate()"

```kotlin
// ❌ 많은 개발자의 이해
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // 여기가 앱의 시작점?
        // → 아니다. 이건 ActivityThread가 초기화를 마친 뒤 호출하는 콜백이다.
    }
}

// ✅ 실제 진입점
// ActivityThread.main() → Looper 준비 → AMS 등록
//   → bindApplication → Application.onCreate() → Looper.loop()
// Application.onCreate는 콜백이지, 진입점이 아니다.
```

### Before: "ApplicationThread는 Application의 스레드다"

```
❌ 잘못된 추론: ApplicationThread = Application + Thread
   → Application 클래스와 관련된 스레드?

✅ 실제: ApplicationThread는 ActivityThread 안의 내부 클래스
   IApplicationThread Binder 인터페이스를 구현한 스텁
   AMS가 앱 프로세스에 명령을 내릴 때 쓰는 Binder 엔드포인트
   스레드가 아니라 Binder 서버다.
```

---

## ✨ 올바른 이해

### ActivityThread와 ApplicationThread의 관계

```
앱 프로세스
┌─────────────────────────────────────────────────────┐
│                  ActivityThread                      │
│  (메인 스레드에서 실행)                              │
│                                                      │
│  main() → Looper.prepareMainLooper()                │
│         → new ActivityThread()                       │
│         → attach() [AMS에 자신 등록]                │
│         → Looper.loop() [무한 메시지 루프]           │
│                                                      │
│  내부 클래스:                                        │
│  ┌────────────────────────────────────┐             │
│  │        ApplicationThread           │             │
│  │  (IApplicationThread Binder 스텁)  │             │
│  │                                    │             │
│  │  AMS로부터 Binder 트랜잭션 수신    │             │
│  │  → H 핸들러로 메시지 post          │             │
│  └────────────────────────────────────┘             │
│                                                      │
│  H (Handler, 메인 스레드 Looper에 바인딩)            │
│  mActivities, mServices, mProviders 자료구조         │
└─────────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리

### ActivityThread.main() — 모든 앱의 시작

```java
// frameworks/base/core/java/android/app/ActivityThread.java
public static void main(String[] args) {
    Trace.traceBegin(Trace.TRACE_TAG_ACTIVITY_MANAGER, "ActivityThreadMain");

    // 환경 설정
    AndroidOs.install();
    CloseGuard.setEnabled(false);
    Environment.initForCurrentUser();

    // 메인 Looper 준비 — 이 스레드가 메인 스레드임을 선언
    Looper.prepareMainLooper();

    // ActivityThread 생성 (싱글턴은 아니지만 프로세스당 하나)
    ActivityThread thread = new ActivityThread();

    // AMS에 자신을 등록 (ApplicationThread를 Binder 토큰으로 전달)
    thread.attach(false, startSeq);

    // H 핸들러를 sMainThreadHandler에 저장
    if (sMainThreadHandler == null) {
        sMainThreadHandler = thread.getHandler();
    }

    Trace.traceEnd(Trace.TRACE_TAG_ACTIVITY_MANAGER);

    // 메시지 루프 시작 — 여기서 스레드는 블록되며 메시지만 처리
    Looper.loop();

    // 여기에 도달하면 안 됨 — 앱 종료를 의미
    throw new RuntimeException("Main thread loop unexpectedly exited");
}
```

`Looper.loop()` 이후 코드는 정상적으로는 절대 실행되지 않는다. 앱 프로세스는 메시지 루프가 종료되면 강제로 예외를 던지도록 설계됐다. 이는 메인 스레드가 어떤 이유로든 loop를 빠져나오면 앱이 비정상 상태임을 나타낸다.

### attach() — AMS에 자신을 등록

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private void attach(boolean system, long startSeq) {
    sCurrentActivityThread = this;  // 프로세스 전역 참조

    if (!system) {
        // 비시스템 앱의 경우
        RuntimeInit.setApplicationObject(mAppThread.asBinder());

        // AMS에 ApplicationThread를 Binder 토큰으로 등록
        final IActivityManager mgr = ActivityManager.getService();
        try {
            mgr.attachApplication(mAppThread, startSeq);
            // mAppThread = ApplicationThread 인스턴스
            // AMS는 이를 저장하고, 이후 모든 명령을 이 인터페이스로 보낸다
        } catch (RemoteException ex) {
            throw ex.rethrowFromSystemServer();
        }
    }
    // ...
}
```

`mAppThread`는 `ApplicationThread` 인스턴스다. 이것이 AMS에 등록되면, AMS는 이 Binder 참조를 통해 언제든지 앱 프로세스에 명령을 내릴 수 있다.

### ApplicationThread — AMS의 리모트 컨트롤

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private class ApplicationThread extends IApplicationThread.Stub {
    // IApplicationThread는 AIDL로 정의된 인터페이스
    // .Stub은 Binder 서버 측 구현 기반 클래스 (자동 생성)

    // AMS가 액티비티 시작을 명령할 때 호출됨 (Android R+)
    @Override
    public void scheduleTransaction(ClientTransaction transaction)
            throws RemoteException {
        // 주목: 이 메서드는 Binder 스레드 풀에서 실행됨
        // 메인 스레드가 아니다!
        ActivityThread.this.scheduleTransaction(transaction);
    }

    // bindApplication: AMS가 앱 초기화를 명령
    @Override
    public final void bindApplication(String processName,
            ApplicationInfo appInfo, ...) {
        // 마찬가지로 Binder 스레드에서 호출됨
        AppBindData data = new AppBindData();
        data.processName = processName;
        data.appInfo = appInfo;
        // ...
        sendMessage(H.BIND_APPLICATION, data);
        // → H 핸들러를 통해 메인 스레드에서 처리
    }

    // 현재 앱의 메모리 트리밍 요청
    @Override
    public void scheduleTrimMemory(int level) {
        sendMessage(H.TRIM_MEMORY, null, level);
    }

    // ... 수십 개의 메서드가 모두 같은 패턴: sendMessage(...)
}
```

**핵심 패턴**: `ApplicationThread`의 모든 메서드는 Binder 스레드에서 호출되지만, 실제 처리는 반드시 메인 스레드에서 해야 한다. 그래서 모든 메서드 본문은 `sendMessage()`로 끝난다. 이것이 Binder → 메인 스레드 마샬링의 핵심이다.

### H 핸들러 — Binder와 메인 스레드의 다리

```java
// frameworks/base/core/java/android/app/ActivityThread.java
class H extends Handler {
    // 메시지 코드 상수들
    public static final int BIND_APPLICATION         = 110;
    public static final int RECEIVER                 = 113;
    public static final int CREATE_SERVICE           = 114;
    public static final int BIND_SERVICE             = 121;
    public static final int UNBIND_SERVICE           = 122;
    public static final int EXECUTE_TRANSACTION      = 159;  // Android R+
    public static final int RELAUNCH_ACTIVITY        = 160;
    // ...

    public void handleMessage(Message msg) {
        switch (msg.what) {
            case BIND_APPLICATION:
                Trace.traceBegin(Trace.TRACE_TAG_ACTIVITY_MANAGER,
                        "bindApplication");
                AppBindData data = (AppBindData)msg.obj;
                handleBindApplication(data);
                Trace.traceEnd(Trace.TRACE_TAG_ACTIVITY_MANAGER);
                break;

            case EXECUTE_TRANSACTION:
                final ClientTransaction transaction = (ClientTransaction) msg.obj;
                mTransactionExecutor.execute(transaction);
                if (isSystem()) {
                    transaction.recycle();
                }
                break;

            case RELAUNCH_ACTIVITY:
                handleRelaunchActivityLocally((IBinder) msg.obj);
                break;

            // ... 수십 개의 case
        }
    }
}
```

`H`는 메인 스레드 Looper에 바인딩된 Handler다. Binder 스레드에서 `sendMessage()`로 메시지를 넣으면, 메인 스레드가 `Looper.loop()`에서 깨어나 이를 처리한다. 이것이 Chapter 4에서 배운 메시지 큐 패턴이 생명주기 흐름에 적용되는 방식이다.

### 내부 자료구조 — 앱 상태 추적

```java
// frameworks/base/core/java/android/app/ActivityThread.java
public final class ActivityThread extends ClientTransactionHandler
        implements ActivityThreadInternal {

    // 프로세스 내의 모든 ActivityRecord를 추적
    // key: IBinder (Activity의 토큰, AMS와 식별 키 공유)
    final ArrayMap<IBinder, ActivityClientRecord> mActivities = new ArrayMap<>();

    // 프로세스 내의 모든 Service를 추적
    final ArrayMap<IBinder, Service> mServices = new ArrayMap<>();

    // ContentProvider 추적 (권한 → ProviderClientRecord)
    final ArrayMap<String, ProviderClientRecord> mProviderMap = new ArrayMap<>();

    // 패키지 정보 (APK 로딩, 리소스 접근)
    final ArrayMap<String, WeakReference<LoadedApk>> mPackages = new ArrayMap<>();

    // 현재 Configuration
    Configuration mConfiguration;

    // 메인 Application 인스턴스
    Application mInitialApplication;

    // ApplicationThread (Binder 서버)
    final ApplicationThread mAppThread = new ApplicationThread();

    // H 핸들러
    final H mH = new H();
}
```

`mActivities`는 Binder 토큰(`IBinder`)을 키로 사용한다. AMS가 특정 액티비티에 생명주기 명령을 내릴 때 이 토큰을 포함시키면, 앱 측에서 `mActivities.get(token)`으로 해당 `ActivityClientRecord`를 찾아 처리한다.

### ActivityClientRecord — AMS와 앱 사이의 공유 상태

```java
// frameworks/base/core/java/android/app/ActivityThread.java
public static final class ActivityClientRecord {
    public IBinder token;            // AMS와 공유하는 식별 토큰
    public Intent intent;            // 시작 Intent
    public ActivityInfo activityInfo; // 매니페스트 정보
    public Activity activity;        // 실제 Activity 인스턴스 (생성 후)
    public Window window;            // 연결된 Window
    public boolean paused;           // 현재 일시정지 상태?
    public boolean stopped;          // 현재 정지 상태?
    public Bundle state;             // 저장된 instance state
    public PersistableBundle persistentState;
    public List<ResultInfo> pendingResults; // 대기 중인 onActivityResult
    public boolean isForward;        // 포워드로 시작됐는가?
    // ...
}
```

이 자료구조는 AMS가 알고 있는 액티비티 상태와 앱 프로세스가 알고 있는 상태를 동기화하는 역할을 한다.

---

## 💻 실험으로 확인하기

### ActivityThread 확인

```bash
# 앱 프로세스의 스레드 목록 확인
adb shell ps -T -p $(adb shell pidof com.example.app)
# main 스레드 이름이 "main"으로 표시됨
# binder:PID_N 스레드들이 Binder 스레드 풀

# ActivityThread.main()의 스택 덤프 (SIGQUIT)
adb shell kill -3 $(adb shell pidof com.example.app)
adb shell cat /data/anr/traces.txt | head -50
# "main" 스레드가 Looper.loop → MessageQueue.next에서 블록된 것 확인
```

### ApplicationThread의 Binder 엔드포인트 확인

```bash
# Binder 트랜잭션 통계에서 앱 프로세스 확인
adb shell cat /sys/kernel/debug/binder/stats | grep -A 5 "proc $(adb shell pidof com.example.app)"

# 앱이 사용 중인 Binder 스레드 수 확인
adb shell cat /sys/kernel/debug/binder/proc/$(adb shell pidof com.example.app)
```

### H 핸들러 메시지 로그

```bash
# ActivityThread 관련 로그 (메시지 처리 시점)
adb logcat -v threadtime | grep -E "ActivityThread|handleLaunchActivity|handleResumeActivity"

# Perfetto에서 ActivityThread 슬라이스 확인
# ui.perfetto.dev → 앱 프로세스 → 메인 스레드 → "launch" 슬라이스
```

---

## ⚡ 성능 임팩트

```
Binder 스레드 → H 핸들러 마샬링 비용:
  sendMessage() 자체:    ~0.01ms (큐에 메시지 삽입)
  메인 스레드 wake-up:   ~0.1~0.5ms (epoll_wait 해제)
  → 총 마샬링 오버헤드:  ~0.1~0.5ms (무시 가능)

ApplicationThread.scheduleTransaction() → EXECUTE_TRANSACTION 처리:
  LaunchActivityItem 실행: ~10~50ms (Activity inflate 포함)
  ResumeActivityItem 실행: ~1~5ms
  PauseActivityItem 실행:  ~1~3ms

mActivities ArrayMap 조회:
  O(n) 이지만 n이 매우 작음 (앱당 활성 액티비티는 보통 1~3개)
  실질적 O(1)

Binder 스레드 풀:
  기본 최대 16개 스레드 (안드로이드 14+ 변경 가능)
  각 스레드 스택: ~8KB~64KB
  앱이 동시에 많은 Binder 요청을 처리하면 스레드 풀 포화 가능
```

---

## 🤔 트레이드오프

```
ApplicationThread Binder 스텁 방식:
  ✅ AMS가 언제든지 앱에 명령을 push할 수 있음
  ✅ 앱이 메시지를 처리할 준비가 됐을 때 처리 (메시지 큐 방식)
  ❌ 즉각적인 처리 보장 불가 (메인 스레드가 블록되면 지연)
  ❌ Binder 스레드 → 메인 스레드 간 컨텍스트 스위치 비용

sendMessage() 마샬링 패턴:
  ✅ 스레드 안전성 자동 보장 (모든 UI 작업이 메인 스레드)
  ✅ 메시지 우선순위 조절 가능
  ❌ 메시지 처리에 약간의 지연 (최소 한 Looper 사이클)

ActivityClientRecord 자료구조:
  ✅ AMS와 앱 간 상태 동기화를 명시적으로 관리
  ❌ 상태 불일치 발생 시 디버깅이 어려움
     (AMS의 ActivityRecord와 앱의 ActivityClientRecord가 다를 수 있음)
```

---

## 📌 핵심 정리

```
ActivityThread:
  앱 프로세스의 진짜 main 클래스
  ActivityThread.main() = Zygote fork 후 JVM 진입점
  메인 스레드에서 실행, Looper.loop()으로 메시지 대기

ApplicationThread:
  ActivityThread의 내부 클래스
  IApplicationThread Binder 스텁 (서버 측)
  AMS → 앱으로 오는 모든 명령의 수신 창구
  Binder 스레드 풀에서 실행됨

H 핸들러:
  ApplicationThread의 Binder 콜백을 메인 스레드로 마샬링
  모든 생명주기 처리의 실질적인 진입점
  EXECUTE_TRANSACTION 메시지가 생명주기 실행

핵심 자료구조:
  mActivities: IBinder → ActivityClientRecord (토큰으로 액티비티 식별)
  mServices:   IBinder → Service
  mProviderMap: 권한 문자열 → ProviderClientRecord

흐름 요약:
  AMS가 명령 → Binder 트랜잭션
  → ApplicationThread 메서드 (Binder 스레드)
  → sendMessage(H.EXECUTE_TRANSACTION, ...)
  → H.handleMessage() (메인 스레드)
  → 생명주기 처리
```

---

## 🤔 생각해볼 문제

**Q1.** `ApplicationThread`의 메서드들이 Binder 스레드에서 실행된다는 사실이 왜 중요한가? 만약 직접 메인 스레드에서 실행된다면 어떤 문제가 발생하겠는가?

> 💡 **해설**: Binder 스레드에서 실행된다는 것은 AMS가 앱에 명령을 내리는 동안 앱의 메인 스레드를 블록하지 않는다는 의미다. 만약 AMS 명령이 메인 스레드에서 직접 처리된다면, AMS가 트랜잭션을 완료하기 전까지 메인 스레드가 정지하게 된다. 이 상태에서 UI 응답이 없으면 ANR이 발생할 수 있다. Binder 스레드에서 수신 후 `sendMessage()`로 메인 스레드 큐에 넣는 방식은, 메인 스레드가 현재 처리 중인 작업을 마치고 자연스럽게 다음 메시지를 처리하게 해 준다. 동시에 Binder 트랜잭션 응답도 즉시 반환할 수 있어 `system_server`의 블로킹도 최소화된다.

**Q2.** `mActivities`의 키가 `Activity` 인스턴스가 아니라 `IBinder` 토큰인 이유는 무엇인가?

> 💡 **해설**: `IBinder` 토큰을 키로 사용하는 이유는 AMS와 앱 프로세스가 동일한 식별자를 공유해야 하기 때문이다. AMS의 `ActivityRecord`도 같은 `IBinder` 토큰을 알고 있다. AMS가 특정 액티비티에 대한 명령(예: pause, stop, destroy)을 내릴 때 이 토큰을 포함시키면, 앱은 `mActivities.get(token)`으로 해당 `ActivityClientRecord`를 즉시 찾을 수 있다. `Activity` 인스턴스를 직접 키로 쓸 수 없는 이유는 구성 변경 등으로 `Activity` 인스턴스가 재생성되면 키가 달라지지만, `IBinder` 토큰은 동일한 논리적 액티비티를 계속 식별하기 때문이다.

**Q3.** `ActivityThread`가 `public`이지만 앱 개발자가 직접 인스턴스를 생성하거나 접근할 수 없는 이유는 무엇인가? `currentActivityThread()`는 예외인데, 이를 직접 사용하면 어떤 문제가 있는가?

> 💡 **해설**: `ActivityThread`는 `@hide` 어노테이션이 붙어 있어 공개 SDK에서는 접근할 수 없다. 시스템 앱이나 AOSP 빌드에서만 직접 접근 가능하다. 일반 앱이 리플렉션으로 `ActivityThread.currentActivityThread()`에 접근하는 것은 가능하지만 몇 가지 위험이 있다. 첫째, Android 버전마다 내부 구현이 달라져 이전 버전과 호환성이 깨질 수 있다. 둘째, Android 9(P)부터 숨겨진 API 제한 정책이 강화돼 리플렉션 접근이 경고 또는 차단될 수 있다. 셋째, `mActivities`나 `mH` 같은 내부 상태를 직접 조작하면 AMS와의 상태 불일치가 생겨 예측 불가능한 동작이 발생한다. 내부 구현 지식은 디버깅과 원리 이해에는 필수적이지만, 직접 의존해서는 안 된다.

---

<div align="center">

**[⬅️ 이전: 액티비티 시작 전체 경로](./01-activity-launch-path.md)** | **[다음: 생명주기 콜백의 출처 ➡️](./03-lifecycle-callback-origin.md)**

</div>
