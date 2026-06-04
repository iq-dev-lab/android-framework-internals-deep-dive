# 액티비티 시작 전체 경로 — Intent에서 onCreate까지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `startActivity(intent)`를 호출한 뒤 `onCreate`가 불릴 때까지 정확히 어떤 경로를 거치는가?
- Intent는 어떻게 Binder를 통해 `system_server`로 건너가는가?
- 앱 프로세스가 없을 때와 있을 때 흐름이 어떻게 갈리는가?
- `ClientTransaction`과 `LaunchActivityItem`은 무엇이며, 왜 Android R(API 30)에서 도입됐는가?
- `H` 핸들러의 어떤 메시지가 최종적으로 `onCreate`를 호출하는가?

---

## 🔍 왜 이게 존재하는가

안드로이드는 **모든 컴포넌트가 별도 프로세스**에서 실행된다는 설계 원칙을 갖고 있다. 앱 프로세스와 `system_server` 프로세스는 완전히 분리된 VM 위에서 돌아가기 때문에, 한 앱이 다른 앱의 액티비티를 띄우려면 커널 드라이버인 Binder를 통해야 한다.

`startActivity`가 그냥 메서드 호출처럼 보이는 이유는 AIDL이 생성한 **프록시 객체** 덕분이다. 실제로는 앱 → Binder 드라이버 → `system_server` → Binder 드라이버 → 앱 프로세스로의 **IPC 왕복**이 일어난다. 이 왕복 경로가 "생명주기 콜백이 어디서 오는가"라는 질문의 핵심이다.

---

## 😱 흔한 오해

### Before: "startActivity가 바로 Activity를 만든다"

```kotlin
// ❌ 잘못된 이해
startActivity(Intent(this, TargetActivity::class.java))
// → 이 줄이 실행되면 TargetActivity가 즉시 생성된다?

// ✅ 실제: 이 줄은 IPC 요청을 큐에 넣는 것뿐
// 실제 생성은 system_server가 판단하고 명령을 내려야 일어난다
// 현재 메서드가 리턴된 후, 메시지 큐 처리 사이클에서 응답이 온다
```

많은 개발자가 `startActivity()` 직후에 뭔가를 바로 기대하거나, 결과가 즉시 반영된다고 생각한다. 실제로는 IPC → AMS 판단 → 메시지 큐 → 콜백 디스패치라는 **비동기 체인**이다.

---

## ✨ 올바른 이해

전체 경로는 크게 **세 구간**으로 나뉜다.

1. **앱 → AMS**: 인텐트를 Binder로 전달, AMS가 어떤 액티비티를 어느 프로세스에서 띄울지 결정
2. **AMS → Zygote (프로세스 없을 때)**: 새 프로세스를 fork해 앱을 초기화
3. **AMS → 앱 프로세스**: `ClientTransaction`으로 생명주기 명령을 Binder로 전달, 앱 메시지 큐에서 처리

---

## 🔬 내부 동작 원리

### 전체 시퀀스 다이어그램

```
앱 프로세스                   system_server               Zygote
─────────────────            ─────────────────           ──────────
Activity.startActivity()
  ↓
Instrumentation
  .execStartActivity()
  ↓
ActivityTaskManager
  .getService()              ← Binder 프록시
  .startActivity(...)
                    ──────────────────────────────►
                             ATMS.startActivity()
                               ↓
                             ActivityStarter
                               .execute()
                                 ↓
                             [프로세스 있음?]
                               No ↓
                             AMS.startProcessLocked()
                                              ──────────►
                                                        fork()
                                              ◄──────────
                                             (새 PID)
                               ↓
                             [bindApplication]
                    ◄──────────────────────────────
bindApplication 수신
  ↓
ActivityThread
  .handleBindApplication()
  (Application.onCreate 호출됨)
                    ──────────────────────────────►
                             [앱 초기화 완료]
                             ClientLifecycleManager
                               .scheduleTransaction()
                    ◄──────────────────────────────
ApplicationThread
  .scheduleTransaction()
  ↓
H 핸들러 (EXECUTE_TRANSACTION)
  ↓
TransactionExecutor
  .execute(ClientTransaction)
  ↓
LaunchActivityItem.execute()
  ↓
ActivityThread
  .performLaunchActivity()
  ↓
Activity.attach()
  ↓
Instrumentation
  .callActivityOnCreate()
  ↓
Activity.onCreate() ✅
```

### 1단계: 앱에서 AMS로 — Instrumentation이 중간에 있는 이유

```java
// frameworks/base/core/java/android/app/Activity.java
public void startActivity(Intent intent) {
    startActivityForResult(intent, -1);
}

public void startActivityForResult(Intent intent, int requestCode) {
    // ...
    Instrumentation.ActivityResult ar =
        mInstrumentation.execStartActivity(
            this, mMainThread.getApplicationThread(),
            mToken, this, intent, requestCode, options);
}
```

`Instrumentation`은 안드로이드 테스트 프레임워크의 연결 고리다. 모든 액티비티 시작은 이 클래스를 통과하도록 설계됐다. 테스트 도구가 액티비티 흐름을 가로채거나 계측할 수 있는 지점이 바로 여기다.

```java
// frameworks/base/core/java/android/app/Instrumentation.java
public ActivityResult execStartActivity(
        Context who, IBinder contextThread, IBinder token, Activity target,
        Intent intent, int requestCode, Bundle options) {
    // ...
    try {
        // ActivityTaskManager.getService() 는 IActivityTaskManager 프록시 반환
        // 실제 호출은 Binder 트랜잭션으로 system_server에 전달됨
        int result = ActivityTaskManager.getService()
            .startActivity(whoThread, who.getOpPackageName(), who.getAttributionTag(),
                    intent, intent.resolveTypeIfNeeded(who.getContentResolver()),
                    token, target != null ? target.mEmbeddedID : null,
                    requestCode, 0, null, options);
        checkStartActivityResult(result, intent);
    } catch (RemoteException e) {
        throw new RuntimeException("Failure from system", e);
    }
    return null;
}
```

### 2단계: AMS 내부 — ActivityTaskManagerService와 ActivityStarter

`ActivityTaskManagerService(ATMS)`는 Android 10(Q)에서 AMS에서 분리된 액티비티·태스크 전담 서비스다.

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
@Override
public final int startActivity(IApplicationThread caller, String callingPackage,
        String callingFeatureId, Intent intent, String resolvedType,
        IBinder resultTo, String resultWho, int requestCode, ...) {
    return startActivityAsUser(caller, callingPackage, callingFeatureId, intent,
            resolvedType, resultTo, resultWho, requestCode, startFlags,
            profilerInfo, bOptions, userId, /*validateIncomingUser=*/ true);
}
```

ATMS는 내부적으로 `ActivityStarter`에 일을 위임하고, `ActivityStarter`는:

1. **매니페스트에서 ActivityRecord를 생성** (PMS에 인텐트 해석 요청)
2. **태스크 스택 결정** (싱글탑, 싱글태스크 등 launchMode 적용)
3. **프로세스 확인** → 없으면 `AMS.startProcessLocked()`로 Zygote fork 요청

### 3단계: Zygote fork (프로세스 없을 때)

Zygote는 미리 클래스를 로드해 둔 템플릿 프로세스다. AMS가 소켓으로 fork 요청을 보내면 Zygote는 `fork()`로 자식 프로세스를 만들고, 자식은 `ActivityThread.main()`에서 시작된다.

```java
// frameworks/base/core/java/android/app/ActivityThread.java
public static void main(String[] args) {
    // ...
    Looper.prepareMainLooper();  // 메인 Looper 생성
    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);  // AMS에 bindApplication 요청
    Looper.loop();  // 메시지 큐 시작 — 여기서 무한 루프
}
```

### 4단계: bindApplication — 앱 초기화

`attach()`는 AMS의 `attachApplication()`을 Binder로 호출한다. AMS는 `ApplicationThread.bindApplication()`으로 앱에게 "초기화하라"고 명령한다.

```java
// frameworks/base/core/java/android/app/ActivityThread.java (H 핸들러 내부)
private void handleBindApplication(AppBindData data) {
    // Application 객체 생성
    Application app = data.info.makeApplication(data.restrictedBackupMode, null);
    // attachBaseContext 호출됨
    // Application.onCreate() 호출됨
    mInitialApplication = app;
    // ...
    app.onCreate();
}
```

### 5단계: ClientTransaction과 LaunchActivityItem (Android R 이후)

Android R(API 30)에서 생명주기 명령 전달 방식이 **트랜잭션 추상화**로 통일됐다. 이전에는 `scheduleLaunchActivity()`, `scheduleResumeActivity()` 같은 개별 Binder 메서드가 존재했지만, 지금은 `scheduleTransaction(ClientTransaction)`이라는 단일 메서드로 통합됐다.

```java
// frameworks/base/services/core/java/com/android/server/wm/ClientLifecycleManager.java
void scheduleTransaction(ClientTransaction transaction) throws RemoteException {
    final IApplicationThread client = transaction.getClient();
    transaction.schedule();  // ApplicationThread.scheduleTransaction() 호출
    // ...
}
```

```java
// frameworks/base/core/java/android/app/servertransaction/LaunchActivityItem.java
public class LaunchActivityItem extends ClientTransactionItem {
    // 액티비티 시작에 필요한 모든 정보를 담은 아이템
    private final Intent mIntent;
    private final ActivityInfo mInfo;
    private final Configuration mCurConfig;
    // ...

    @Override
    public void execute(ClientTransactionHandler client, ActivityClientRecord r,
            PendingTransactionActions pendingActions) {
        // client = ActivityThread
        client.handleLaunchActivity(r, pendingActions, null);
    }
}
```

`ClientTransaction`은 여러 생명주기 아이템을 하나의 묶음으로 전달할 수 있다. 예를 들어 "onCreate → onStart → onResume"을 한 번의 Binder 호출로 처리하는 것이 가능하다.

### 6단계: H 핸들러에서 performLaunchActivity로

```java
// frameworks/base/core/java/android/app/ActivityThread.java
class H extends Handler {
    public static final int EXECUTE_TRANSACTION = 159;

    public void handleMessage(Message msg) {
        switch (msg.what) {
            case EXECUTE_TRANSACTION:
                final ClientTransaction transaction = (ClientTransaction) msg.obj;
                mTransactionExecutor.execute(transaction);
                // TransactionExecutor가 LaunchActivityItem.execute() 호출
                break;
        }
    }
}
```

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    // 1. Activity 클래스 리플렉션으로 인스턴스 생성
    Activity activity = mInstrumentation.newActivity(
            cl, component.getClassName(), r.intent);

    // 2. Context 설정
    Application app = r.packageInfo.makeApplication(false, mInstrumentation);

    // 3. Activity.attach() — Window, Context, 스레드 연결
    activity.attach(appContext, this, getInstrumentation(), r.token,
            r.ident, app, r.intent, r.activityInfo, title, r.parent, ...);

    // 4. onCreate 호출
    mInstrumentation.callActivityOnCreate(activity, r.state);

    return activity;
}
```

```java
// frameworks/base/core/java/android/app/Instrumentation.java
public void callActivityOnCreate(Activity activity, Bundle icicle) {
    // ...
    activity.performCreate(icicle);
    // → activity.onCreate(icicle) 호출
}
```

---

## 💻 실험으로 확인하기

### adb로 액티비티 시작 로그 관찰

```bash
# 생명주기 이벤트 필터링 (ActivityThread 태그 포함)
adb logcat -v time | grep -E "ActivityThread|am_on_create|am_activity_launch"

# am_* 이벤트로 AMS 측 이벤트 확인
adb logcat -b events | grep "am_"

# 직접 액티비티 시작
adb shell am start -n com.example.app/.MainActivity

# 현재 포그라운드 액티비티 확인
adb shell dumpsys activity activities | grep "mFocusedActivity\|mResumedActivity"
```

### Perfetto로 전체 경로 시각화

```bash
# 시스템 트레이스 캡처 (10초)
adb shell perfetto -o /data/misc/perfetto-traces/launch.trace -t 10s \
  sched freq idle am wm gfx view input

# PC로 복사
adb pull /data/misc/perfetto-traces/launch.trace ~/launch.trace

# ui.perfetto.dev 에서 열면:
# - system_server 프로세스에서 ActivityStart 슬라이스
# - Zygote 프로세스에서 fork 이벤트
# - 앱 프로세스의 bindApplication → handleLaunchActivity 슬라이스
```

---

## ⚡ 성능 임팩트

```
Cold start 경로 (프로세스 없음):
  Zygote fork:         ~10~30ms
  bindApplication:     ~50~200ms (ContentProvider 초기화 포함)
  Activity inflate:    ~10~50ms
  총합:                ~100~300ms (앱 복잡도에 따라)

Warm start 경로 (프로세스 있음, 액티비티만 재생성):
  Binder IPC 왕복:     ~1~2ms
  handleLaunchActivity: ~5~20ms
  총합:                ~10~30ms

Hot start (액티비티 스택에 남아있음):
  메시지 큐 처리 + ResumeActivityItem: ~5ms 미만

IPC 비용:
  Binder 트랜잭션 왕복: ~0.2~1ms (커널 컨텍스트 스위치 포함)
  ClientTransaction 직렬화(Parcel): 수 KB 수준
```

---

## 🤔 트레이드오프

```
ClientTransaction 추상화 (Android R+):
  ✅ 생명주기 명령을 하나의 Binder 호출로 묶어 IPC 횟수 감소
  ✅ 새 생명주기 아이템 추가가 쉬움 (OCP 준수)
  ✅ 테스트에서 트랜잭션 단위로 검증 가능
  ❌ 디버깅 스택에 추상화 레이어가 늘어남

Instrumentation 경유:
  ✅ 테스트 프레임워크가 모든 액티비티 시작을 가로챌 수 있음
  ✅ Espresso, UIAutomator의 기반이 되는 확장점
  ❌ 프로덕션 코드에서는 오버헤드 (미미하지만 존재)

AMS → ATMS 분리 (Android Q):
  ✅ 액티비티·태스크 관리가 독립된 서비스로 SRP 준수
  ✅ window manager와의 결합도 낮춤
  ❌ 코드 추적 시 두 서비스를 오가며 읽어야 함
```

---

## 📌 핵심 정리

```
Intent에서 onCreate까지 요약:

1. Activity.startActivity()
     ↓ Instrumentation.execStartActivity()
     ↓ ActivityTaskManager 프록시 (Binder 호출)

2. system_server (ATMS)
     ↓ ActivityStarter: 태스크·스택 결정
     ↓ [프로세스 없으면] AMS → Zygote fork

3. 새 앱 프로세스 (또는 기존 프로세스)
     ↓ ActivityThread.main() → Looper.loop() 시작
     ↓ bindApplication → Application.onCreate()

4. AMS → ClientLifecycleManager → scheduleTransaction()
     ↓ Binder → ApplicationThread.scheduleTransaction()
     ↓ H 핸들러 EXECUTE_TRANSACTION 메시지

5. TransactionExecutor → LaunchActivityItem.execute()
     ↓ ActivityThread.performLaunchActivity()
     ↓ Activity.attach() + Instrumentation.callActivityOnCreate()
     ↓ Activity.onCreate() ✅

핵심 클래스:
  앱 측: ActivityThread, ApplicationThread, Instrumentation, H 핸들러
  서버 측: ATMS, ActivityStarter, ClientLifecycleManager
  공유: ClientTransaction, LaunchActivityItem (Parcelable)
```

---

## 🤔 생각해볼 문제

**Q1.** `startActivity()`를 호출하면 해당 메서드가 리턴되기 전에 대상 액티비티가 생성되는가? 왜 그렇게 되거나 되지 않는가?

> 💡 **해설**: 리턴되기 전에 대상 액티비티가 생성되지 않는다. `startActivity()`는 Binder 트랜잭션을 통해 AMS에 요청을 전달하고 즉시 리턴된다. AMS는 `system_server`의 스레드에서 비동기적으로 처리하고, 처리 결과로 대상 앱 프로세스의 `ApplicationThread`에 `scheduleTransaction()`을 Binder로 호출한다. 이 Binder 콜백은 앱의 메인 스레드 메시지 큐에 `EXECUTE_TRANSACTION` 메시지를 넣는다. 메인 스레드가 현재 처리 중인 메시지(즉, `startActivity`를 부른 코드)를 완료하고 루프를 돌아야 다음 메시지가 처리된다. 따라서 `startActivity(intent)` 다음 줄이 실행되는 시점에는 대상 액티비티가 아직 생성되지 않았다.

**Q2.** Android R에서 도입된 `ClientTransaction` 추상화 이전에는 어떤 방식으로 생명주기 명령이 전달됐는가? 그 방식의 문제점은 무엇인가?

> 💡 **해설**: R 이전에는 `IApplicationThread` 인터페이스에 `scheduleLaunchActivity()`, `scheduleResumeActivity()`, `schedulePauseActivity()` 등 생명주기 단계별 Binder 메서드가 각각 존재했다. 문제는 두 가지였다. 첫째, 새 생명주기 상태가 추가될 때마다 AIDL 인터페이스에 메서드를 추가해야 하므로 확장성이 낮았다. 둘째, "onCreate→onStart→onResume"처럼 연속된 생명주기 전환을 할 때 Binder 트랜잭션이 여러 번 일어나 IPC 오버헤드가 불필요하게 증가했다. `ClientTransaction`은 여러 `ClientTransactionItem`을 묶어 단 한 번의 Binder 호출로 전달하는 방식으로 이를 해결한다.

**Q3.** `performLaunchActivity`에서 `Activity.attach()`는 `onCreate()` 전에 호출된다. `attach()`에서 무엇이 초기화되며, 개발자가 `onCreate` 안에서 `Window`나 `Context`에 접근할 수 있는 이유가 무엇인가?

> 💡 **해설**: `Activity.attach()`는 액티비티의 핵심 인프라를 연결하는 초기화 메서드다. 여기서 `PhoneWindow` 인스턴스가 생성되고(`mWindow = new PhoneWindow(this, window, activityConfigCallback)`), `Activity`의 `Context`가 `attachBaseContext()`를 통해 설정되며, 현재 스레드(`ActivityThread`), 앱 인스턴스, Binder 토큰(`mToken`)이 모두 연결된다. `mToken`은 AMS가 이 액티비티를 식별하는 고유 핸들로, 이후 생명주기 명령에서 쓰인다. 이 모든 초기화가 `onCreate()` 호출 전에 완료되기 때문에, 개발자는 `onCreate` 안에서 `getWindow()`, `getApplicationContext()`, `getSystemService()` 등을 아무 문제 없이 호출할 수 있다.

---

<div align="center">

**[다음: ActivityThread와 ApplicationThread ➡️](./02-activity-thread.md)**

</div>
