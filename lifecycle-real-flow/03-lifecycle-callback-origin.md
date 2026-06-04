# 생명주기 콜백의 출처 — 누가 어떤 메시지로 호출하나

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `onCreate`, `onStart`, `onResume`, `onPause`, `onStop`, `onDestroy`는 각각 어떤 `ClientTransactionItem`에서 비롯되는가?
- AMS의 어떤 내부 메서드 호출이 각 생명주기 콜백을 촉발하는가?
- 두 액티비티가 전환될 때 두 액티비티의 생명주기 이벤트가 어떤 순서로 발생하는가?
- `TransactionExecutor`가 `ClientTransaction`을 처리하는 흐름은 무엇인가?
- `callActivityOnCreate` vs `performCreate` 같은 여러 레이어가 존재하는 이유는 무엇인가?

---

## 🔍 왜 이게 존재하는가

안드로이드 생명주기는 단순히 "Activity 클래스 안에 정의된 메서드"가 아니다. 각 콜백은 `system_server`의 AMS가 보내는 **명시적 명령**에 의해 트리거된다. AMS는 앱의 화면 전환, 홈 버튼, 전화 수신, 구성 변경 등 수많은 외부 이벤트에 반응해서 언제 어떤 생명주기를 호출할지 결정한다.

이 메커니즘을 이해하지 못하면, 예를 들어 "왜 `onPause`가 `onStop`보다 먼저 호출되는가", "두 액티비티 전환 중 어느 쪽이 먼저 일시정지되는가" 같은 질문에 "문서에서 그렇게 말했으니까"라는 답밖에 할 수 없다. 원리를 알면 예외 상황에서도 동작을 예측할 수 있다.

---

## 😱 흔한 오해

### Before: "생명주기는 Activity 내부에서 알아서 호출된다"

```kotlin
// ❌ 잘못된 이해
class MyActivity : AppCompatActivity() {
    override fun onCreate(...) { /* ... */ }
    override fun onStart()     { /* ... */ }
    override fun onResume()    { /* ... */ }
    // → 이 메서드들이 Activity 클래스 내부 타이머나 로직으로 호출된다?

    // ✅ 실제: 모두 system_server의 AMS가 Binder로 보낸 명령이 원천
    // AMS → ApplicationThread → H 핸들러 → TransactionExecutor
    //   → LaunchActivityItem / ResumeActivityItem / ... → 각 콜백
}
```

### Before: "onPause와 onStop은 차이가 없다"

```
❌ 잘못된 이해: 두 콜백 모두 "백그라운드로 갈 때 호출"

✅ 실제:
  onPause:   AMS가 현재 액티비티를 새 액티비티로 *교체하기 시작*할 때 (PauseActivityItem)
             새 액티비티의 onCreate/onStart/onResume보다 *먼저* 호출됨
             가능한 한 빠르게 리턴해야 함 (긴 작업 금지)

  onStop:    새 액티비티가 완전히 가시화된 *이후* AMS가 전송 (StopActivityItem)
             이미 화면에서 완전히 사라진 상태
             오래 걸리는 정리 작업 가능 (단, 메인 스레드이므로 비동기 권장)
```

---

## ✨ 올바른 이해

### 6개 콜백과 7개 ClientTransactionItem

| 콜백 | 트리거 아이템 | AMS 출발점 | 조건 |
|------|-------------|-----------|------|
| `onCreate` | `LaunchActivityItem` | `ATMS.startActivity()` → `ActivityStarter.startActivityUnchecked()` | 액티비티 신규 생성 |
| `onStart` | `StartActivityItem` / 트랜잭션 묶음 | `LaunchActivityItem` 이후 | `onCreate` 직후 자동 |
| `onResume` | `ResumeActivityItem` | `ATMS.resumeTopActivity()` | 포그라운드 포커스 획득 |
| `onPause` | `PauseActivityItem` | `ATMS.startPausingLocked()` | 새 액티비티 시작 직전 |
| `onStop` | `StopActivityItem` | `ATMS.activityPaused()` 이후 AMS 스케줄 | 새 액티비티 resume 후 |
| `onDestroy` | `DestroyActivityItem` | `ATMS.finishActivity()` / `ATMS.destroyActivityLocked()` | 명시적 finish 또는 시스템 회수 |
| (구성 변경) | `DestroyActivityItem` + `LaunchActivityItem` | `ATMS.relaunchActivityLocked()` | 화면 회전 등 |

---

## 🔬 내부 동작 원리

### ClientTransactionItem 계층 구조

```
ClientTransactionItem (추상)
├── LaunchActivityItem    → handleLaunchActivity → onCreate
├── StartActivityItem     → handleStartActivity  → onStart
├── ResumeActivityItem    → handleResumeActivity → onResume
├── PauseActivityItem     → handlePauseActivity  → onPause
├── StopActivityItem      → handleStopActivity   → onStop
└── DestroyActivityItem   → handleDestroyActivity → onDestroy
```

각 아이템은 `execute(ClientTransactionHandler, ActivityClientRecord, PendingTransactionActions)` 메서드를 구현한다. `ClientTransactionHandler`는 `ActivityThread`가 구현하는 추상 클래스다.

### TransactionExecutor — 아이템 실행 조율

```java
// frameworks/base/core/java/android/app/servertransaction/TransactionExecutor.java
public void execute(ClientTransaction transaction) {
    // 1. 콜백 아이템들 실행 (예: LaunchActivityItem)
    executeCallbacks(transaction);
    // 2. 최종 상태로 전환 (예: RESUMED 상태)
    executeLifecycleState(transaction);
}

private void executeCallbacks(ClientTransaction transaction) {
    final List<ClientTransactionItem> callbacks = transaction.getCallbacks();
    if (callbacks == null || callbacks.isEmpty()) return;

    for (int i = 0, size = callbacks.size(); i < size; ++i) {
        final ClientTransactionItem item = callbacks.get(i);
        item.execute(mTransactionHandler, token, mPendingActions);
        item.postExecute(mTransactionHandler, token, mPendingActions);
        // ...
    }
}

private void executeLifecycleState(ClientTransaction transaction) {
    final ActivityLifecycleItem lifecycleItem = transaction.getLifecycleStateRequest();
    if (lifecycleItem == null) return;

    // 현재 상태에서 목표 상태까지 필요한 콜백들을 순서대로 실행
    cycleToPath(r, lifecycleItem.getTargetState(), true, transaction);
    lifecycleItem.execute(mTransactionHandler, token, mPendingActions);
}
```

### onCreate — LaunchActivityItem 실행

```java
// frameworks/base/core/java/android/app/servertransaction/LaunchActivityItem.java
@Override
public void execute(ClientTransactionHandler client, ActivityClientRecord r,
        PendingTransactionActions pendingActions) {
    Trace.traceBegin(TRACE_TAG_ACTIVITY_MANAGER, "activityStart");
    // client = ActivityThread
    client.handleLaunchActivity(r, pendingActions, null /* customIntent */);
    Trace.traceEnd(TRACE_TAG_ACTIVITY_MANAGER);
}
```

```java
// frameworks/base/core/java/android/app/ActivityThread.java
@Override
public Activity handleLaunchActivity(ActivityClientRecord r,
        PendingTransactionActions pendingActions, Intent customIntent) {
    // WindowManagerGlobal 초기화 등 선행 작업
    final Activity a = performLaunchActivity(r, customIntent);
    // ...
    return a;
}
```

`performLaunchActivity`는 앞서 01 문서에서 본 것처럼 `Activity.attach()` → `Instrumentation.callActivityOnCreate()` → `Activity.onCreate()`로 이어진다.

### onResume — ResumeActivityItem 실행

```java
// frameworks/base/core/java/android/app/servertransaction/ResumeActivityItem.java
@Override
public void execute(ClientTransactionHandler client, ActivityClientRecord r,
        PendingTransactionActions pendingActions) {
    Trace.traceBegin(TRACE_TAG_ACTIVITY_MANAGER, "activityResume");
    client.handleResumeActivity(r, true /* finalStateRequest */, mIsForward,
            "RESUME_ACTIVITY");
    Trace.traceEnd(TRACE_TAG_ACTIVITY_MANAGER);
}
```

```java
// frameworks/base/core/java/android/app/ActivityThread.java
@Override
public void handleResumeActivity(ActivityClientRecord r, boolean finalStateRequest,
        boolean isForward, String reason) {
    // performResumeActivity 내에서 onResume 호출
    r = performResumeActivity(r, finalStateRequest, reason);
    // ViewRootImpl을 통해 Window가 화면에 attach됨
    // → 이후 첫 프레임이 그려짐
}
```

`onResume` 이후 뷰가 실제로 화면에 그려지기 시작한다는 점이 중요하다. `ViewRootImpl.setView()`가 호출되는 시점이 바로 여기다.

### onPause — PauseActivityItem 실행과 타임아웃

```java
// frameworks/base/core/java/android/app/servertransaction/PauseActivityItem.java
@Override
public void execute(ClientTransactionHandler client, ActivityClientRecord r,
        PendingTransactionActions pendingActions) {
    Trace.traceBegin(TRACE_TAG_ACTIVITY_MANAGER, "activityPause");
    client.handlePauseActivity(r, mFinished, mUserLeaving, mConfigChanges,
            pendingActions, "PAUSE_ACTIVITY");
    Trace.traceEnd(TRACE_TAG_ACTIVITY_MANAGER);
}
```

`onPause`는 **시간 제한**이 있다. AMS는 `PauseActivityItem`을 전송한 뒤 일정 시간 안에 응답이 없으면 "pause 완료"로 가정하고 다음 단계로 진행한다. 이 임계값은 약 500ms다.

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java
// pause 타임아웃 설정
private static final int PAUSE_TIMEOUT = 500;  // ms

void schedulePauseTimeout() {
    pauseTime = SystemClock.uptimeMillis();
    mAtmService.mH.sendMessageDelayed(
            mAtmService.mH.obtainMessage(PAUSE_TIMEOUT, this), PAUSE_TIMEOUT);
}
```

이것이 `onPause()`에서 무거운 작업을 하면 안 되는 실질적인 이유다. 500ms 안에 리턴하지 않으면 AMS가 강제로 진행하기 때문에 데이터가 불완전하게 저장될 수 있다.

### onStop — StopActivityItem과 비동기 스케줄링

```java
// frameworks/base/core/java/android/app/servertransaction/StopActivityItem.java
@Override
public void execute(ClientTransactionHandler client, ActivityClientRecord r,
        PendingTransactionActions pendingActions) {
    Trace.traceBegin(TRACE_TAG_ACTIVITY_MANAGER, "activityStop");
    client.handleStopActivity(r, mConfigChanges, pendingActions,
            true /* finalStateRequest */, "STOP_ACTIVITY");
    Trace.traceEnd(TRACE_TAG_ACTIVITY_MANAGER);
}
```

`onStop`은 `onPause` 이후 즉시 오지 않는다. AMS는 새 액티비티가 `onResume`을 완료했음을 확인한 뒤에 이전 액티비티에 `StopActivityItem`을 전송한다. 이 사이에 수백 밀리초의 간격이 있을 수 있다.

### onDestroy — DestroyActivityItem과 최종 정리

```java
// frameworks/base/core/java/android/app/servertransaction/DestroyActivityItem.java
@Override
public void execute(ClientTransactionHandler client, ActivityClientRecord r,
        PendingTransactionActions pendingActions) {
    Trace.traceBegin(TRACE_TAG_ACTIVITY_MANAGER, "activityDestroy");
    client.handleDestroyActivity(r, mFinished, mConfigChanges,
            false /* getNonConfigInstance */, "DestroyActivityItem.execute()");
    Trace.traceEnd(TRACE_TAG_ACTIVITY_MANAGER);
}
```

`handleDestroyActivity`는 `activity.performDestroy()` → `activity.onDestroy()`를 호출한 뒤, `mActivities`에서 해당 레코드를 제거한다.

### 액티비티 전환 시 생명주기 순서

B를 시작할 때 A의 생명주기와 B의 생명주기가 어떻게 교차하는가:

```
A: onPause()          ← PauseActivityItem (B 시작 전 필수)
         ↓
B: onCreate()         ← LaunchActivityItem
B: onStart()
B: onResume()         ← ResumeActivityItem (B가 화면에 나타남)
         ↓
A: onStop()           ← StopActivityItem (B resume 완료 후)
```

이 순서가 보장되는 이유: AMS는 A에 `PauseActivityItem`을 보내고 A가 `activityPaused()`를 Binder로 응답할 때까지 기다린 뒤에야 B의 `LaunchActivityItem`을 전송한다.

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
// A의 pause 완료 콜백
@Override
public final void activityPaused(IBinder token) {
    synchronized (mGlobalLock) {
        ActivityRecord r = ActivityRecord.forTokenLocked(token);
        if (r != null) {
            r.activityPaused(false);  // → 다음 액티비티 resume 시작
        }
    }
}
```

---

## 💻 실험으로 확인하기

### adb logcat으로 생명주기 이벤트 추적

```bash
# 이벤트 버퍼에서 am_ 이벤트 확인 (AMS 측 이벤트)
adb logcat -b events | grep "am_on_"

# 출력 예시:
# am_on_create_called: [PID, com.example.app.MainActivity, create]
# am_on_start_called:  [PID, com.example.app.MainActivity, performStart]
# am_on_resume_called: [PID, com.example.app.MainActivity, performResume]
# am_on_paused_called: [PID, com.example.app.MainActivity, performPause]
# am_on_stop_called:   [PID, com.example.app.MainActivity, performStop]
# am_on_destroy_called:[PID, com.example.app.MainActivity, performDestroy]
```

### 두 액티비티 전환 순서 직접 확인

```bash
# 두 액티비티 A → B 전환 시 이벤트 순서 확인
adb logcat -b events | grep -E "am_on_pause|am_on_resume|am_on_create" | head -20

# 예상 출력:
# am_on_paused_called [A의 PID, ActivityA]
# am_on_create_called [B의 PID, ActivityB]
# am_on_resume_called [B의 PID, ActivityB]
# am_on_stop_called   [A의 PID, ActivityA]
```

### dumpsys로 액티비티 상태 확인

```bash
# 현재 액티비티 스택과 상태 확인
adb shell dumpsys activity activities | grep -A 3 "mActivityComponent\|state="

# 특정 앱의 액티비티 상태
adb shell dumpsys activity activities | grep -B 2 -A 5 "com.example.app"
```

---

## ⚡ 성능 임팩트

```
각 생명주기 콜백의 AMS → 앱 전달 시간:
  Binder 트랜잭션 (AMS → ApplicationThread): ~0.2~1ms
  H 핸들러 메시지 큐 대기: ~0~수ms (메인 스레드 부하에 따라)

PauseActivityItem 타임아웃: 500ms
  → onPause에서 이 시간을 초과하면 데이터 손실 위험

onPause와 onStop 사이 간격:
  최소: 새 액티비티 onCreate+onStart+onResume 시간 (보통 50~200ms)
  최대: 이론적으로 무제한 (새 액티비티가 매우 느리면)

onDestroy의 보장:
  프로세스가 LMK에 의해 죽으면 onDestroy가 호출되지 않을 수 있음
  → 중요 데이터는 onStop이나 onSaveInstanceState에서 저장해야 함
```

---

## 🤔 트레이드오프

```
onPause → onStop 분리:
  ✅ 새 액티비티가 화면에 먼저 나타난 뒤 이전 액티비티를 정리
     (사용자 경험: 새 화면이 즉시 보임)
  ✅ onStop에서 더 무거운 작업 가능
  ❌ 두 액티비티가 동시에 "살아있는" 짧은 순간 존재
     (메모리 순간 압박)

ClientTransaction 묶음 전송:
  ✅ onCreate+onStart+onResume을 한 Binder 호출로 처리
  ✅ IPC 왕복 횟수 최소화
  ❌ 트랜잭션 안에서 실패하면 중간 상태 롤백이 복잡

AMS의 pause 완료 대기:
  ✅ 새 액티비티가 이전 액티비티의 저장 완료를 기다림
  ❌ onPause가 느리면 전체 전환 지연
  ❌ 개발자가 onPause를 느리게 짜면 ANR은 아니어도 전환 버벅임 발생
```

---

## 📌 핵심 정리

```
6개 생명주기 콜백 출처:

  onCreate   ← LaunchActivityItem  ← ATMS.startActivity()
  onStart    ← (LaunchActivityItem 트랜잭션 내 자동 포함)
  onResume   ← ResumeActivityItem  ← ATMS.resumeTopActivity()
  onPause    ← PauseActivityItem   ← ATMS.startPausingLocked()
  onStop     ← StopActivityItem    ← activityPaused() 이후 스케줄
  onDestroy  ← DestroyActivityItem ← ATMS.finishActivity()

공통 실행 경로:
  AMS → ClientLifecycleManager → scheduleTransaction()
  → Binder → ApplicationThread → H 핸들러 EXECUTE_TRANSACTION
  → TransactionExecutor → XxxActivityItem.execute()
  → ActivityThread.handleXxxActivity()
  → Instrumentation.callActivityOnXxx()
  → Activity.onXxx() ✅

액티비티 전환 순서:
  A.onPause() → B.onCreate() → B.onStart() → B.onResume() → A.onStop()
  (A의 pause 응답이 와야 B의 launch 시작)
```

---

## 🤔 생각해볼 문제

**Q1.** `onPause()`에서 SharedPreferences에 데이터를 `apply()`가 아닌 `commit()`으로 저장하면 어떤 문제가 생길 수 있는가?

> 💡 **해설**: `commit()`은 동기적으로 디스크에 쓰기 때문에 메인 스레드를 블록한다. `onPause()`는 새 액티비티 전환 전에 AMS가 대기하는 500ms 타임아웃 안에 완료되어야 한다. 디스크 I/O가 느릴 경우(플래시 메모리 마모, 다른 I/O 경합 등) `commit()`이 100ms 이상 걸릴 수 있다. 이 시간 동안 메인 스레드가 블록되면 AMS가 타임아웃 전에 강제로 진행하거나, 사용자 입장에서는 화면 전환이 뚝뚝 끊기는 느낌을 받는다. `apply()`는 즉시 리턴하고 백그라운드에서 비동기로 쓰기 때문에 `onPause()`에 적합하다. 단, `apply()`는 Activity가 종료되는 시점(`onStop()` 이후)까지 완료를 기다리는 메커니즘이 없으므로, 프로세스가 갑자기 죽으면 저장이 안 될 수 있다는 위험이 있다.

**Q2.** `A.onStop()`이 `B.onResume()` 이후에 호출된다는 보장이 있는가? 이 순서가 보장되지 않는 예외 케이스가 있는가?

> 💡 **해설**: 일반적인 경우 `A.onStop()`은 `B.onResume()` 이후에 AMS가 스케줄링하므로 이 순서가 보장된다. 하지만 예외가 있다. 첫째, B가 투명 액티비티(`android:windowIsTranslucent="true"`)이거나 다이얼로그 스타일 액티비티인 경우, A가 여전히 부분적으로 보이기 때문에 AMS는 A에 `onStop()`을 보내지 않는다. A는 `onPause()` 상태로 남아 있는다. 둘째, 구성 변경으로 재생성되는 경우 동일 액티비티의 `onDestroy()`와 `onCreate()`가 연달아 일어나므로 순서가 약간 다를 수 있다. 셋째, 프로세스가 LMK에 의해 죽으면 `onStop()` 자체가 호출되지 않을 수 있다. 따라서 "반드시 onStop에서 해야 하는 작업"은 프로세스 사망에 대한 대비도 함께 필요하다.

**Q3.** `Instrumentation.callActivityOnCreate()`라는 추가 레이어가 존재하는 이유는 무엇인가? 직접 `activity.onCreate()`를 호출하면 안 되는 이유가 있는가?

> 💡 **해설**: `Instrumentation`은 테스트 프레임워크가 생명주기 흐름에 개입할 수 있는 공식 확장점이다. `callActivityOnCreate()`를 통하면 `Instrumentation` 서브클래스가 `onCreate()` 전후에 추가 로직(예: Espresso의 IdlingResource 관리, 테스트용 스텁 주입, 생명주기 이벤트 기록)을 삽입할 수 있다. 안드로이드 테스트 프레임워크는 실제로 `MockInstrumentation`이나 `InstrumentationRegistry`를 통해 테스트 실행 중 `Activity`를 직접 생성하고 제어한다. 만약 `activity.onCreate()`를 직접 호출한다면 이 확장점이 우회돼 테스트 인프라가 동작하지 않는다. 또한 `callActivityOnCreate()`는 `performCreate()` → `dispatchActivityCreated()` (LifecycleCallbacks 알림) 순서도 책임진다.

---

<div align="center">

**[⬅️ 이전: ActivityThread와 ApplicationThread](./02-activity-thread.md)** | **[다음: 구성 변경과 재생성 ➡️](./04-config-change-recreate.md)**

</div>
