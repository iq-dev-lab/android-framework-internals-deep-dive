# ActivityManagerService(AMS) — 모든 상태 변화의 종착점

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- AMS가 "모든 상태 변화의 종착점"이라는 말은 정확히 무슨 의미인가?
- `ActivityRecord`, `ProcessRecord`, `TaskRecord`는 무엇을 추상화하며 어떤 관계인가?
- Android R(11) 이후 `ActivityTaskManagerService`(ATMS)가 분리된 이유는 무엇인가?
- 거의 모든 시스템 호출이 AMS를 경유하는 구조가 왜 필요한가?

---

## 🔍 왜 이게 존재하는가

안드로이드에서 앱은 독립된 프로세스로 실행된다. 각 앱은 자신의 액티비티가 어떤 상태인지, 다른 앱의 프로세스가 몇 개 살아 있는지, 메모리가 얼마나 남았는지 모른다. 이 모든 전역 상태를 추적하고 조율하는 단일 중심이 필요하다. 그 역할이 `ActivityManagerService`다.

```
AMS가 책임지는 영역:
  - 컴포넌트 시작/종료 (Activity, Service, BroadcastReceiver, ContentProvider)
  - 프로세스 생성 및 생명주기 관리
  - 태스크·백스택 관리
  - 권한 검사
  - ANR 감지
  - oom_adj 계산 및 LMK와 협조
  - Broadcast 디스패치
  - URI 권한 부여
```

이 목록을 보면 "모든 상태 변화의 종착점"이라는 표현이 과장이 아님을 알 수 있다. AMS 없이는 앱이 화면에 뜨지도, 백그라운드 작업을 하지도, 다른 앱과 데이터를 교환하지도 못한다.

---

## 😱 흔한 오해

### Before: "AMS는 Activity만 관리한다"

```
❌ 잘못된 이해:
   ActivityManagerService = Activity 전담 서비스
   Service나 BroadcastReceiver는 별도 서비스가 관리
```

이름에 "Activity"가 들어가 있지만 AMS는 안드로이드 4대 컴포넌트를 모두 관리한다. `startService()`, `bindService()`, `sendBroadcast()`, `getContentResolver().query()` 모두 AMS를 경유한다. Android R 이후 액티비티/태스크 관련 로직이 ATMS로 분리됐지만, ATMS 자체도 AMS의 하위에서 긴밀하게 협조한다.

### Before: "startActivity는 앱이 직접 처리한다"

```
❌ 잘못된 이해:
   startActivity(intent) → 프레임워크가 intent에서 액티비티 클래스를 찾아 바로 띄움
   → AMS는 어딘가 뒤에서 통보받는 정도

✅ 실제:
   startActivity → (Binder 경계) → AMS.startActivity() → AMS가 결정
   - 어떤 액티비티를 띄울지
   - 기존 태스크에 붙일지 새 태스크를 만들지
   - 대상 프로세스가 없으면 Zygote fork 요청
   - 띄우기 완료 후 ApplicationThread를 통해 앱에 알림
```

앱은 요청만 한다. 결정은 AMS가 한다.

---

## ✨ 올바른 이해 — 핵심 자료구조

### ActivityRecord

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java
// (Android R 이후 wm 패키지로 이동)

class ActivityRecord extends WindowToken {
    final ActivityInfo info;        // 매니페스트 정보
    final Intent intent;            // 시작에 사용된 Intent
    ActivityStack stack;            // 소속된 스택
    Task task;                      // 소속된 태스크
    ProcessRecord app;              // 실행 중인 프로세스
    ActivityLifecycleItem lifecycleItem; // 현재 생명주기 상태
    int mState;                     // INITIALIZING / RESUMED / PAUSED / STOPPED 등

    // 핵심: 앱 측 ActivityThread가 아니라 AMS 측 표현
    // 앱이 실제로 Activity 객체를 가지고 있어도
    // 시스템은 ActivityRecord를 통해서만 상태를 추적한다
}
```

`ActivityRecord`는 AMS(더 정확히는 ATMS)가 관리하는 액티비티의 서버 측 표현이다. 앱 프로세스의 `Activity` 객체와 1:1 대응하지만, 앱이 죽어도 `ActivityRecord`는 남아서 태스크 복원 등에 사용된다.

### ProcessRecord

```java
// frameworks/base/services/core/java/com/android/server/am/ProcessRecord.java

class ProcessRecord {
    final ApplicationInfo info;     // 앱 메타데이터
    final String processName;       // 프로세스 이름
    int pid;                        // Linux PID
    UidRecord uidRecord;            // UID 레코드 (같은 UID 앱 공유)
    IApplicationThread thread;      // 앱 측 ApplicationThread Binder
    int setAdj;                     // 현재 oom_adj 값
    int curAdj;                     // 계산된 최신 oom_adj
    ProcessState mState;            // PERSISTENT / TOP / FOREGROUND_SERVICE 등
    ArraySet<ActivityRecord> activities; // 이 프로세스의 액티비티들
    ArraySet<ServiceRecord> services;   // 이 프로세스의 서비스들
}
```

`ProcessRecord`에서 가장 중요한 필드는 `thread`다. 이 `IApplicationThread` Binder를 통해 AMS는 앱 프로세스에 역방향으로 명령을 보낸다. 앱이 `attachApplication()`으로 AMS에 자신을 등록할 때 이 Binder를 전달한다.

### TaskRecord / Task

```java
// frameworks/base/services/core/java/com/android/server/wm/Task.java
// (Android R 이후 TaskRecord → Task로 이름 변경)

class Task extends WindowContainer<WindowContainer> {
    int taskId;                     // 고유 태스크 ID
    Intent baseIntent;             // 태스크를 시작한 Intent
    ArrayList<ActivityRecord> mActivities; // 태스크 내 액티비티 스택
    int mUserId;                    // 소유 사용자
    // launchMode, taskAffinity, flags가 태스크 귀속을 결정
}
```

태스크는 사용자가 "멀티태스킹 화면"에서 보는 하나의 카드에 해당한다. 하나의 태스크 안에 여러 앱의 액티비티가 섞일 수 있다 (예: 이메일 앱에서 카메라 앱을 열면 같은 태스크).

---

## 🔬 내부 동작 원리

### ATMS 분리 배경 (Android R+)

```
Android Q까지:
  AMS가 Activity/Task 관리 + Process 관리 + Broadcast 등
  → 하나의 거대한 클래스 (수만 줄)
  → WindowManager와 Lock 경합 심각 (AMS 락 vs WM 락 → 데드락 위험)

Android R(11) 이후:
  ActivityTaskManagerService (ATMS) 분리
    → Activity / Task / Stack 관리 전담
    → WindowManagerService와 같은 락(WM Global Lock) 사용
  AMS:
    → Process / Broadcast / Service / ContentProvider 관리
    → ATMS와 협조
```

```java
// frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

public class ActivityManagerService extends IActivityManager.Stub {
    // R+ 이후 Activity 관련은 mAtmInternal을 통해 ATMS에 위임
    ActivityTaskManagerInternal mAtmInternal;

    // 여전히 AMS가 직접 처리하는 것들:
    ProcessList mProcessList;       // 프로세스 목록
    BroadcastQueue mBroadcastQueue; // 브로드캐스트 큐
    ActiveServices mServices;       // 서비스 관리
    ProviderMap mProviderMap;       // ContentProvider 맵
}
```

### AMS 초기화 — system_server에서

```java
// frameworks/base/services/java/com/android/server/SystemServer.java

private void startBootstrapServices(SystemServerManager ssm) {
    // AMS는 "bootstrap" 단계에서 가장 먼저 시작
    ActivityTaskManagerService atm =
        mSystemServiceManager.startService(ActivityTaskManagerService.Lifecycle.class)
            .getService();

    mActivityManagerService = ActivityManagerService.Lifecycle.startService(
        mSystemServiceManager, atm);
    mActivityManagerService.setSystemServiceManager(mSystemServiceManager);

    // ServiceManager에 등록
    ServiceManager.addService(Context.ACTIVITY_SERVICE, mActivityManagerService);
    // → "activity" 이름으로 등록
}
```

### 거의 모든 호출이 AMS를 경유하는 이유

```
시스템 전역 상태가 AMS에 집중돼 있기 때문이다.

예시 — startActivity가 단순히 클래스 인스턴스화가 아닌 이유:
  1. Intent 해석: 어떤 앱·액티비티가 대상인가? (PMS에 질의)
  2. 권한 검사: 호출자가 대상 액티비티를 시작할 권한이 있는가?
  3. 태스크 결정: 기존 태스크에 붙일까, 새 태스크를 만들까?
                  (launchMode, taskAffinity, FLAG_ACTIVITY_* 조합)
  4. 프로세스 결정: 대상 프로세스가 살아 있는가? 없으면 fork 요청
  5. 현재 포커스 처리: 기존 foreground 액티비티에 onPause 전달
  6. 생명주기 연쇄: onPause → onCreate → onResume 순서 보장
  7. oom_adj 재계산: 새 액티비티가 foreground가 되면 우선순위 갱신
  8. WMS 알림: 새 윈도우 토큰 생성 요청

  이 중 하나라도 빠지면 시스템이 일관성을 잃는다.
  중앙 집중 없이는 불가능한 조율이다.
```

### AMS의 핵심 락 구조

```java
// frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

// AMS는 두 종류의 락을 사용
final Object mGlobalLock = new Object();  // 구버전, AMS 전체 락
// R+ 이후: WindowManagerGlobalLock (ATMS와 공유)

// 거의 모든 public 메서드:
public final int startActivity(...) {
    synchronized (mGlobalLock) {
        // 여기서 모든 상태 변경
        return mAtmInternal.startActivity(...);
    }
}

// 락의 문제점:
// - 단일 락이 모든 컴포넌트 작업을 직렬화
// - Binder 스레드들이 락 경합 → 지연 발생
// - AMS가 느리면 앱 전체가 영향받음
```

---

## 💻 실험으로 확인하기

```bash
# AMS가 관리하는 액티비티 상태 확인
adb shell dumpsys activity activities
# TASK #1 com.example.app id=42
#   ACTIVITY com.example.app/.MainActivity RESUMED
#   ACTIVITY com.example.app/.DetailActivity STOPPED

# 프로세스 목록 및 oom_adj 확인
adb shell dumpsys activity processes
# PID=12345 ProcessRecord{...} com.example.app
#   Adj: 0 curAdj=0 setAdj=0 (FOREGROUND)

# AMS 전체 상태 덤프 (양이 매우 많음)
adb shell dumpsys activity

# 브로드캐스트 큐 상태
adb shell dumpsys activity broadcasts

# 서비스 상태
adb shell dumpsys activity services
```

```
// AOSP 소스 경로:
// frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java
// frameworks/base/services/core/java/com/android/server/am/ProcessRecord.java
// frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java
// frameworks/base/services/core/java/com/android/server/wm/Task.java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
```

---

## ⚡ 성능 임팩트

```
AMS 락 경합:
  - 모든 컴포넌트 시작/종료가 동일한 락 아래 직렬화
  - 바쁜 시스템에서 수 ms 지연 발생 가능
  - 이것이 "시스템이 바쁘면 앱 시작도 느려지는" 이유

startActivity 왕복 비용:
  - 앱 → AMS Binder 트랜잭션: ~1ms
  - AMS 내 Intent 해석 + 태스크 결정: ~수 ms
  - Zygote fork가 필요하면: ~추가 100ms+
  - 총 콜드 스타트: 수백 ms ~ 1초+

ProcessRecord 관리 비용:
  - oom_adj 재계산이 프로세스 상태 변화마다 트리거
  - updateOomAdjLocked: 모든 프로세스를 순회하는 O(n) 작업
  - 자주 호출될수록 CPU 오버헤드 누적
```

---

## 🤔 트레이드오프

```
중앙 집중형 AMS:
  ✅ 시스템 전역 일관성 보장 — 한 곳에서 모든 상태를 관리
  ✅ 보안 경계 명확 — 앱은 직접 상태를 변경할 수 없음
  ✅ 디버깅 용이 — dumpsys activity로 전체 상태 파악
  ❌ 단일 락이 병목
  ❌ AMS가 죽으면 system_server 재시작 → 단말 리부트
  ❌ 수만 줄의 복잡도 (유지보수 어려움)

ATMS 분리 효과:
  ✅ WMS와 락 충돌 감소 (같은 락 사용으로 데드락 해소)
  ✅ Activity/Task 관련 코드 독립 → 테스트 용이
  ❌ AMS-ATMS 간 IPC/콜백 복잡도 증가
  ❌ 분리 과정에서 두 버전 호환 필요
```

---

## 📌 핵심 정리

```
AMS = 안드로이드 시스템의 중앙 조율자

핵심 자료구조:
  ActivityRecord  → 액티비티 서버 측 표현 (생명주기 상태)
  ProcessRecord   → 프로세스 표현 (PID, oom_adj, ApplicationThread)
  Task            → 태스크/백스택 표현 (멀티태스킹 카드 하나)

Android R+ 구조:
  AMS → Process / Broadcast / Service / Provider
  ATMS → Activity / Task / Stack (WM Global Lock 공유)

모든 컴포넌트 시작이 AMS를 경유하는 이유:
  Intent 해석, 권한 검사, 태스크 결정, 프로세스 결정,
  생명주기 연쇄, oom_adj 갱신, WMS 알림
  → 어느 하나도 앱 혼자 결정할 수 없는 전역 상태
```

---

## 🤔 생각해볼 문제

**Q1.** `ActivityRecord`가 앱 측 `Activity` 객체와 별도로 AMS에 존재하는 이유는 무엇인가? 앱 프로세스가 죽어도 `ActivityRecord`가 남아있으면 무슨 일이 가능해지는가?

**Q2.** AMS가 단일 락(mGlobalLock)으로 모든 상태를 보호하는 방식의 한계는 구체적으로 어떻게 나타나는가? 실제 앱 개발에서 이 한계를 간접적으로 경험하는 시나리오는?

**Q3.** Android R에서 ATMS가 분리된 후에도 AMS와 ATMS가 "같은 락"을 사용한다. 완전히 다른 락으로 분리하지 않은 이유는 무엇인가?

> 💡 **해설**
>
> **Q1.** AMS의 `ActivityRecord`는 시스템이 액티비티의 상태를 추적하기 위한 서버 측 표현이다. 앱 프로세스가 LMK에 의해 죽어도 `ActivityRecord`는 AMS에 남아있어서, 사용자가 해당 태스크로 돌아왔을 때 `savedInstanceState`를 포함한 재생성 흐름을 시작할 수 있다. 또한 "Don't keep activities" 설정이나 프로세스 사망 시뮬레이션에서도 태스크 복원이 가능한 것은 `ActivityRecord`가 생존해 있기 때문이다. 앱 측 `Activity` 객체의 생명주기와 AMS 측 `ActivityRecord`의 생명주기는 독립적이다.
>
> **Q2.** AMS 단일 락의 한계는 "시스템이 바쁠 때 내 앱의 화면 전환이 느려지는" 경험으로 나타난다. `startActivity()`를 호출하면 Binder 스레드가 AMS 락을 기다려야 하는데, 다른 앱이 BroadcastReceiver를 처리하거나 백그라운드 서비스를 시작하는 중이라면 락이 잡혀있다. ANR 분석 시 메인 스레드 스택에 `ActivityManagerService.startActivity → synchronized` 대기가 찍히는 경우가 이 경합이다. 특히 launch-time 기준 성능 측정에서 이 락 경합이 수십 ms를 잡아먹는 것을 Perfetto로 확인할 수 있다.
>
> **Q3.** Activity/Task 관리와 WindowManager는 긴밀하게 얽혀있다. 액티비티 상태가 바뀔 때마다 윈도우 상태도 함께 바꿔야 하는데, 두 락이 다르면 "AMS 락은 잡았는데 WM 락을 못 잡아" 데드락이 발생한다. 실제로 Android Q 이전 AMS-WMS 인터페이스에서 데드락이 발생하는 버그가 여러 건 보고됐다. ATMS를 WM 락을 쓰도록 설계한 것은, AMS와 WMS 사이의 경계를 "락 수준에서" 명확히 하면서도 ATMS-WMS 사이에는 데드락이 없도록 하기 위한 타협점이다.

---

<div align="center">

**[⬅️ 이전: ServiceManager](./01-service-manager.md)** | **[다음: 컴포넌트 시작 흐름 ➡️](./03-component-start-flow.md)**

</div>
