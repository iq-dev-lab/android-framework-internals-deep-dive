# 컴포넌트 시작 흐름 — startActivity가 도는 길

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `startActivity(intent)`를 호출하면 코드가 실제로 어떤 경로를 타는가?
- AMS 내부에서 `ActivityStarter`, `resolveIntent`, 권한 검사는 어떤 순서로 실행되는가?
- 대상 프로세스가 없을 때와 있을 때 어떻게 경로가 갈리는가?
- `ApplicationThread.scheduleLaunchActivity`는 왜 Binder 콜백인가?

---

## 🔍 왜 이게 존재하는가

`startActivity()`는 안드로이드에서 가장 자주 쓰이는 API 중 하나다. 그러나 이 한 줄의 호출이 얼마나 복잡한 시스템 경로를 타는지 아는 개발자는 많지 않다. 이 흐름을 이해하면 다음이 분명해진다.

```
- 왜 startActivity 후 화면이 즉시 뜨지 않는가
- 왜 startActivity 이후 결과는 onActivityResult로 비동기 수신하는가
- 왜 Intent가 Parcelable이어야 하는가 (프로세스 경계를 넘어야 함)
- 콜드 스타트가 웜 스타트보다 훨씬 느린 이유
- launchMode가 태스크 동작에 영향을 주는 시점이 언제인가
```

---

## 😱 흔한 오해

### Before: "startActivity는 대상 클래스를 직접 인스턴스화한다"

```
❌ 잘못된 이해:
   startActivity(new Intent(this, DetailActivity.class))
   → 프레임워크가 DetailActivity를 new로 만들어 반환

✅ 실제:
   → Binder 경계를 넘어 AMS로 → AMS가 판단
   → 대상 프로세스의 ApplicationThread에 Binder 콜백
   → ApplicationThread가 메인 스레드에 메시지 포스팅
   → Handler가 받아서 ActivityThread.handleLaunchActivity()
   → 거기서 Activity 인스턴스를 생성하고 onCreate 호출
```

### Before: "같은 앱 내 startActivity는 IPC가 없다"

```
❌ 잘못된 이해:
   같은 앱이니까 직접 호출 → IPC 없음

✅ 실제:
   같은 앱이라도 반드시 AMS를 경유한다
   호출자 앱 → AMS (Binder) → 대상 앱 ApplicationThread (Binder 역방향)
   단, 대상 프로세스가 같은 경우 Binder는 프로세스 내 최적화되나
   논리 흐름은 동일하다
```

---

## ✨ 올바른 이해 — 전체 흐름 개요

```
startActivity 완전한 경로 (콜드 스타트 기준):

[앱 프로세스]
Activity.startActivity(intent)
  → Activity.startActivityForResult()
    → Instrumentation.execStartActivity()
      → ActivityTaskManager.getService().startActivity()
        [Binder 경계 → system_server]

[system_server / ATMS]
ActivityTaskManagerService.startActivity()
  → ActivityStarter.execute()
    → resolveActivity() → PMS.resolveIntent()
    → 권한 검사
    → 태스크/스택 결정
    → 대상 프로세스 확인
      ├── 존재: 바로 scheduleLaunchActivity 단계로
      └── 없음: AMS.startProcessLocked() → Zygote fork

[Zygote fork 후 새 프로세스]
ActivityThread.main()
  → attachApplication() → AMS
    [Binder → system_server]
    → AMS가 pendingActivity를 ApplicationThread에 전달

[앱 프로세스 — ApplicationThread (Binder 스레드)]
ApplicationThread.scheduleLaunchActivity()
  → ActivityThread.H 핸들러에 EXECUTE_TRANSACTION 메시지
    [메인 스레드]
    → LaunchActivityItem.execute()
      → ActivityThread.handleLaunchActivity()
        → Activity 인스턴스 생성
        → onCreate() 호출
```

---

## 🔬 내부 동작 원리

### 1단계: 앱 측 호출 체인

```java
// frameworks/base/core/java/android/app/Activity.java

public void startActivity(Intent intent) {
    startActivityForResult(intent, -1);
}

public void startActivityForResult(Intent intent, int requestCode) {
    // Instrumentation을 통해 실제 시작
    Instrumentation.ActivityResult ar =
        mInstrumentation.execStartActivity(
            this, mMainThread.getApplicationThread(),
            mToken,  // ← 현재 액티비티의 Binder 토큰 (WMS가 인식하는 신원)
            this, intent, requestCode, options
        );
}
```

```java
// frameworks/base/core/java/android/app/Instrumentation.java

public ActivityResult execStartActivity(...) {
    // ActivityTaskManager.getService() = IActivityTaskManager Binder 프록시
    // ServiceManager.getService("activity_task")로 캐시된 프록시
    int result = ActivityTaskManager.getService().startActivity(
        whoThread,   // IApplicationThread (Binder) ← 역콜백용
        who.getPackageName(),
        intent,
        intent.resolveTypeIfNeeded(who.getContentResolver()),
        token,
        target,
        requestCode,
        0, null, options
    );
    // checkStartActivityResult: SecurityException 등 처리
    checkStartActivityResult(result, intent);
}
```

### 2단계: AMS/ATMS 내부 처리

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java

public final int startActivity(...) {
    return startActivityAsUser(..., UserHandle.getCallingUserId());
}

// 실제 처리는 ActivityStarter에 위임
int startActivityAsUser(...) {
    return getActivityStartController()
        .obtainStarter(intent, "startActivityAsUser")
        .setCaller(caller)
        .setIntent(intent)
        .setResultTo(resultTo)
        .setRequestCode(requestCode)
        .execute();
}
```

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java

int execute() {
    // 1. resolveActivity: PMS에 질의해 대상 컴포넌트 결정
    mRequest.resolveActivity(mSupervisor);
    // → PackageManagerService.resolveIntent()
    // → 매니페스트의 intent-filter 매칭
    // → 여러 앱이 매칭되면 앱 선택 다이얼로그

    // 2. 권한 검사
    // → 대상 액티비티가 exported=false이면 같은 앱만 허용
    // → permission 속성이 있으면 checkPermission

    // 3. 태스크 결정 (launchMode + Intent 플래그 조합)
    // → SINGLE_TOP: 이미 있으면 onNewIntent
    // → SINGLE_TASK: 태스크 루트로 재사용
    // → FLAG_ACTIVITY_NEW_TASK: 새 태스크 생성

    // 4. 대상 프로세스 확인 및 액티비티 시작
    startActivityUnchecked(...);
}
```

### 3단계: 프로세스 결정 및 fork

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskSupervisor.java

void startSpecificActivity(ActivityRecord r, boolean andResume, boolean checkConfig) {
    // ProcessRecord 확인
    final WindowProcessController wpc = mService.getProcessController(
        r.processName, r.info.applicationInfo.uid
    );

    if (wpc != null && wpc.hasThread()) {
        // 프로세스 존재 → 바로 realStartActivityLocked
        realStartActivityLocked(r, wpc, andResume, checkConfig);
    } else {
        // 프로세스 없음 → AMS를 통해 fork 요청
        mService.startProcessAsync(r, knownToBeDead, isTop, isTop ? "top-activity" : "activity");
        // → AMS.startProcessLocked()
        // → Process.start("android.app.ActivityThread", ...)
        // → Zygote에 소켓으로 요청 → fork
    }
}
```

### 4단계: Zygote fork 후 앱 등록

```java
// frameworks/base/core/java/android/app/ActivityThread.java

public static void main(String[] args) {
    // 새 프로세스 진입점
    Looper.prepareMainLooper();
    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);
    // → AMS.attachApplication(mAppThread) 호출
    //   mAppThread = ApplicationThread (Binder 서버, 역콜백 수신용)
    Looper.loop();
}
```

```java
// AMS.attachApplication 내부:
// → bindApplication: 앱 초기화 (Application.onCreate)
// → mAtmInternal.attachApplication: 대기 중인 ActivityRecord 처리
//   → realStartActivityLocked → scheduleLaunchActivity
```

### 5단계: ApplicationThread 역방향 Binder 콜백

```java
// frameworks/base/core/java/android/app/ActivityThread.java (내부 클래스)

private class ApplicationThread extends IApplicationThread.Stub {

    // AMS가 원격으로 호출 (Binder 스레드에서 실행됨)
    public void scheduleTransaction(ClientTransaction transaction) {
        ActivityThread.this.scheduleTransaction(transaction);
        // → H 핸들러(메인 스레드)에 EXECUTE_TRANSACTION 메시지 포스팅
    }
}

// 메인 스레드에서 처리:
void handleLaunchActivity(ActivityClientRecord r, ...) {
    // Activity 클래스 로드 및 인스턴스 생성
    Activity a = performLaunchActivity(r, customIntent);
    // → Activity.attach() → Activity.onCreate() 호출
}
```

### 시퀀스 다이어그램

```
앱 프로세스          system_server (ATMS/AMS)      Zygote       새 앱 프로세스
     │                      │                        │                │
     │ startActivity(intent) │                        │                │
     │──────────────────────>│                        │                │
     │                      │                        │                │
     │                      │ resolveIntent (PMS)     │                │
     │                      │──────┐                  │                │
     │                      │<─────┘                  │                │
     │                      │                        │                │
     │                      │ 권한검사, 태스크결정    │                │
     │                      │                        │                │
     │                      │ 프로세스 없음           │                │
     │                      │────────────────────────>│                │
     │                      │                        │ fork()          │
     │                      │                        │───────────────>│
     │                      │                        │                │
     │                      │                  attachApplication       │
     │                      │<────────────────────────────────────────│
     │                      │                        │                │
     │                      │ bindApplication         │                │
     │                      │────────────────────────────────────────>│
     │                      │                        │ Application.onCreate
     │                      │                        │                │
     │                      │ scheduleTransaction     │                │
     │                      │ (LaunchActivityItem)    │                │
     │                      │────────────────────────────────────────>│
     │                      │                        │ [메인스레드]   │
     │                      │                        │ handleLaunchActivity
     │                      │                        │ → Activity.onCreate
```

---

## 💻 실험으로 확인하기

```bash
# startActivity 흐름을 로그로 추적
adb logcat -v time | grep -E "am_|ActivityTaskManager|ActivityStarter"

# 실제 am 이벤트 로그 (event log)
adb logcat -b events | grep "am_activity_launch"

# 특정 앱의 액티비티 시작 추적
adb shell am start -W com.example.app/.MainActivity
# -W 플래그: 시작 완료까지 대기 후 시간 출력
# ThisTime: 이번 액티비티 시작 시간
# TotalTime: 콜드 스타트 포함 전체 시간
# WaitTime: am 명령이 기다린 총 시간

# Perfetto로 startActivity 전체 슬라이스 캡처
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s \
  sched freq idle am wm gfx view binder_driver

# AMS 내부에서 처리 중인 pending 상태
adb shell dumpsys activity activities | grep -A3 "PENDING"
```

```
// AOSP 소스 경로:
// frameworks/base/core/java/android/app/Activity.java
// frameworks/base/core/java/android/app/Instrumentation.java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
// frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskSupervisor.java
// frameworks/base/core/java/android/app/ActivityThread.java
```

---

## ⚡ 성능 임팩트

```
웜 스타트 vs 콜드 스타트 비용:

웜 스타트 (프로세스 이미 존재):
  앱 → AMS Binder: ~1ms
  AMS 내부 처리: ~수 ms
  ApplicationThread → 메인스레드 핸들러: ~수십 μs
  handleLaunchActivity: Activity 생성 + onCreate 비용

콜드 스타트 추가 비용:
  Zygote fork: ~10ms
  새 프로세스 초기화: ~수십 ms
  Application.onCreate: 앱마다 다름 (수십 ~ 수백 ms)
  총합: 300ms ~ 1초+

startActivity 비동기 특성:
  호출 즉시 반환 (결과는 onActivityResult로 비동기)
  호출 후 현재 액티비티는 계속 실행되다가 onPause 받음
  → startActivity 직후 UI를 바꾸는 코드는 실행된다 (주의)
```

---

## 🤔 트레이드오프

```
중앙 집중형 startActivity (AMS 경유):
  ✅ 보안: 권한 검사가 앱이 속일 수 없는 시스템 레벨에서 수행
  ✅ 일관성: launchMode, taskAffinity가 시스템 차원에서 강제
  ✅ 격리: 앱이 다른 앱 액티비티를 직접 인스턴스화할 수 없음
  ❌ 비용: 모든 화면 전환에 최소 2번의 Binder IPC
  ❌ 지연: AMS 락 경합 시 추가 지연
  ❌ 복잡성: 에러 발생 시 스택 트레이스가 길고 읽기 어려움

비동기 왕복 구조:
  ✅ 앱 UI가 화면 전환 중에도 응답 가능
  ✅ AMS가 비동기로 처리하는 동안 앱은 onPause 처리
  ❌ "startActivity 후 바로 뭔가 확인"하는 패턴이 불가
  ❌ onActivityResult가 비동기 → ActivityResultLauncher API 필요
```

---

## 📌 핵심 정리

```
startActivity 전체 경로:

앱 측:
  Activity.startActivity()
    → Instrumentation.execStartActivity()
      → ActivityTaskManager.getService().startActivity()  [Binder →]

system_server 측 (ATMS/AMS):
  ActivityStarter.execute()
    → resolveIntent (PMS)
    → 권한 검사
    → 태스크/스택 결정 (launchMode + flags)
    → 프로세스 분기:
        존재 → realStartActivityLocked
        없음 → Zygote fork → attachApplication 대기

앱 측 (역방향 콜백):
  ApplicationThread.scheduleTransaction()  [← Binder]
    → H 핸들러 → 메인 스레드
      → handleLaunchActivity()
        → Activity 생성 + onCreate()

핵심:
  - startActivity는 요청, 실행은 AMS가 결정
  - 반드시 2번의 Binder IPC 왕복
  - Intent는 프로세스 경계를 넘으므로 Parcelable이어야 함
```

---

## 🤔 생각해볼 문제

**Q1.** `startActivity`가 반드시 Binder IPC를 거쳐 AMS를 경유해야 한다면, 왜 같은 앱 내 화면 전환도 더 빠른 "직접 경로"를 만들지 않았는가?

**Q2.** `ActivityStarter`가 `launchMode`와 `Intent.FLAG_ACTIVITY_*` 플래그를 조합해 태스크를 결정할 때, 두 설정이 충돌하면 어떻게 해결하는가?

**Q3.** `ApplicationThread.scheduleTransaction`이 Binder 스레드에서 호출된 후, 왜 직접 `onCreate`를 호출하지 않고 메인 스레드에 메시지를 포스팅하는가?

> 💡 **해설**
>
> **Q1.** "직접 경로"를 만들면 권한 검사, 태스크 관리, launchMode 처리를 앱이 직접 하거나 생략해야 한다. 이는 보안 모델 붕괴로 이어진다. 예를 들어 앱이 `exported=false` 액티비티를 직접 인스턴스화하는 것을 막을 수 없게 된다. 또한 백스택, 멀티태스킹, 최근 앱 화면의 일관성을 유지하려면 AMS가 모든 상태 변화를 알아야 한다. 성능 최적화는 Binder 트랜잭션 자체의 비용을 줄이는 방향(커널 레벨 최적화, 캐시)으로 이루어지고, 경로를 우회하지는 않는다.
>
> **Q2.** Intent 플래그가 매니페스트의 launchMode보다 우선순위가 높다. `FLAG_ACTIVITY_SINGLE_TOP`은 `singleTop` launchMode와 같은 효과를 런타임에 부여한다. 충돌보다는 "더 제한적인 쪽이 이긴다"는 규칙이 적용된다. `ActivityStarter`의 `computeLaunchingTaskFlags()`가 이 조합 로직을 담당하며, 최종적으로 `mLaunchFlags`에 합산된 플래그를 기준으로 태스크 동작을 결정한다. 세부 우선순위는 AOSP 소스의 주석에 명시돼 있다.
>
> **Q3.** Binder 스레드에서 직접 `onCreate`를 호출하면 안드로이드의 싱글 메인 스레드 원칙이 깨진다. UI 컴포넌트(View, Activity)는 메인 스레드에서만 접근할 수 있도록 설계돼 있다. Binder 스레드는 여러 개가 병렬로 존재할 수 있으므로, 여기서 직접 `onCreate`를 호출하면 여러 생명주기 콜백이 병렬로 실행되는 레이스 컨디션이 발생한다. 메시지 큐를 통해 메인 스레드에 직렬화하는 것은 이 안전성을 보장하는 핵심 설계다.

---

<div align="center">

**[⬅️ 이전: ActivityManagerService(AMS)](./02-ams.md)** | **[다음: PackageManager와 WindowManager ➡️](./04-pms-and-wms.md)**

</div>
