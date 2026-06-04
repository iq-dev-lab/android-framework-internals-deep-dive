# 전체 그림 — 탭 한 번에서 onCreate까지의 여정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 런처 아이콘을 탭한 순간부터 `onCreate()`가 실행되기까지 몇 개의 프로세스를 거치는가?
- InputDispatcher가 터치 이벤트를 런처에게 전달하는 메커니즘은?
- AMS가 Zygote에 새 프로세스를 요청하는 방법은?
- `bindApplication`과 `scheduleLaunchActivity`는 왜 두 단계로 나뉘는가?
- 챕터 2~5에서 깊게 다룰 내용은 어느 단계에 해당하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "앱 열기"는 단순해 보이지만 시스템 전체가 움직이는 복잡한 과정이다

런처에서 아이콘 하나를 탭하는 행위는 앱 개발자 눈에 `startActivity()` 한 줄로 보인다. 그러나 그 뒤에서는 5개 이상의 프로세스가 협력하고, Binder IPC가 수십 번 오가며, 새 프로세스가 태어나고, 메시지 큐를 통해 콜백이 전달된다.

```
개발자가 보는 것:
  아이콘 탭 → (마법) → onCreate() 호출

실제로 일어나는 일:
  아이콘 탭 → 터치 이벤트 → InputDispatcher → 런처 → AMS → Zygote fork
  → 새 앱 프로세스 → bindApplication → 메시지 큐 → 콜백 체인 → onCreate()

이 여정에서 등장하는 것들:
  - InputDispatcher (터치 이벤트 라우팅)
  - Binder IPC (프로세스 경계 통신)
  - ActivityManagerService (컴포넌트 관리 중심)
  - Zygote (프로세스 공장)
  - ActivityThread / ApplicationThread (앱 프로세스 진입점)
  - Looper / Handler / MessageQueue (스레드 간 메시지)
  - Instrumentation / LifecycleItem (콜백 디스패치)
```

이 문서는 **챕터 1의 마무리**이자 **챕터 2~5의 예고편**이다. 각 단계를 한 번씩 전체로 보고, 이후 챕터에서 각 단계를 해부한다.

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "startActivity()가 앱을 직접 시작한다"

```kotlin
// ❌ 잘못된 이해
startActivity(Intent(this, TargetActivity::class.java))
// → "이 코드가 TargetActivity를 직접 시작한다"
// → "런처 프로세스가 타겟 앱 코드를 실행한다"

// ✅ 실제:
// startActivity() → Binder → AMS → (프로세스 없으면) Zygote fork
//                              → (프로세스 있으면) 기존 프로세스에 메시지
// AMS가 onCreate()를 직접 호출하는 것도 아님
// Binder → ActivityThread → H 핸들러 → 메시지 큐 → 콜백 → onCreate()
// "직접 호출" 처럼 보이는 모든 것이 사실은 IPC + 메시지 패싱
```

### Before: 흔한 오해 2 — "새 앱이 시작될 때 JVM이 처음부터 부팅된다"

```
❌ 잘못된 이해:
  앱을 처음 열 때 JVM(ART)이 처음부터 초기화된다
  클래스 로딩, JIT 컴파일, 프레임워크 초기화가 모두 새로 일어난다

✅ 실제:
  Zygote 프로세스가 ART와 프레임워크 클래스를 미리 로드해둠
  새 앱 = Zygote fork → Copy-on-Write로 클래스·메모리 즉시 공유
  앱별로 초기화되는 것:
    - 앱 고유 UID 설정
    - SELinux 도메인 전환
    - Application.onCreate() 실행
    - 첫 Activity 시작
  JVM 재부팅 없음 → 수십 ms 만에 프로세스 준비 가능
  → Zygote의 세부는 챕터 6에서
```

---

## ✨ 올바른 이해와 패턴

### After: 전체 여정을 단계로 나누기

```
단계 0: 사용자가 아이콘을 탭
  → 하드웨어 터치 → 리눅스 입력 드라이버 → /dev/input/event*

단계 1: 터치가 런처에 전달
  → InputReader(C++) → InputDispatcher(C++) → WMS → 런처 앱 UI

단계 2: 런처가 startActivity() 호출
  → Launcher.onClick() → startActivity(intent)
  → Binder 프록시 → AMS.startActivity()

단계 3: AMS가 대상 앱 결정
  → PMS에게 인텐트를 처리할 패키지 조회
  → 프로세스가 살아있나? ProcessRecord 확인

단계 4: 프로세스 없으면 Zygote에 fork 요청
  → AMS → LocalSocket → Zygote → fork()

단계 5: 새 프로세스가 ApplicationThread 등록
  → ActivityThread.main() 실행
  → AMS.attachApplication()으로 역방향 Binder 등록

단계 6: AMS가 앱 초기화 요청
  → AMS → ApplicationThread(Binder) → bindApplication
  → Application.onCreate() 실행

단계 7: AMS가 액티비티 시작 요청
  → AMS → ApplicationThread(Binder) → scheduleLaunchActivity
  → H 핸들러 → 메시지 큐 → performLaunchActivity
  → Instrumentation.callActivityOnCreate()
  → Activity.onCreate() ← 여기!
```

---

## 🔬 내부 동작 원리 — 단계별 시퀀스

### 전체 시퀀스 다이어그램 (ASCII)

```
사용자      런처앱           system_server          Zygote      새 앱 프로세스
  │            │           (AMS/WMS/IMS)              │              │
  │   탭!      │                  │                   │              │
  │──────────▶│                  │                   │              │
  │           │                  │                   │              │
  │      [1] InputDispatcher → WMS → 런처 터치 이벤트 전달           │
  │           │                  │                   │              │
  │     [2] startActivity(intent)│                   │              │
  │           │──────────────────▶                   │              │
  │           │      Binder IPC  │                   │              │
  │           │           [3] AMS.startActivity()    │              │
  │           │                  │ PMS: 인텐트 해석   │              │
  │           │                  │ ProcessRecord 조회 │              │
  │           │                  │                   │              │
  │           │            [4] 프로세스 없음           │              │
  │           │                  │──LocalSocket──────▶              │
  │           │                  │   Zygote.forkAndSpecialize       │
  │           │                  │                   │──fork()─────▶│
  │           │                  │                   │              │
  │           │                  │             [5] ActivityThread.main()
  │           │                  │◀──────────────────────────────── │
  │           │                  │    AMS.attachApplication(Binder) │
  │           │                  │                   │              │
  │           │            [6] AMS → bindApplication │              │
  │           │                  │──────────────────────────────────▶
  │           │                  │   Application.onCreate()         │
  │           │                  │                   │              │
  │           │            [7] AMS → scheduleLaunchActivity         │
  │           │                  │──────────────────────────────────▶
  │           │                  │   H 핸들러 → 메시지 큐           │
  │           │                  │   performLaunchActivity()        │
  │           │                  │   Activity.onCreate() ◀──────────│
  │           │                  │                   │              │
```

### 1. 터치 이벤트에서 런처까지 (단계 1)

```cpp
// 네이티브 InputDispatcher가 처리 (C++)
// AOSP 경로: frameworks/native/services/inputflinger/dispatcher/InputDispatcher.cpp

// 1. /dev/input/event* 에서 이벤트 읽음 (InputReader 스레드)
// 2. InputDispatcher가 어느 윈도우에 전달할지 결정 (WMS와 협력)
// 3. 런처 앱의 InputChannel(unix socket pair)으로 이벤트 전송
// 4. 런처의 메인 스레드 Looper가 깨어남 → ViewRootImpl 처리

// → 이 과정은 챕터 4 (Looper/Handler) 에서 상세히
```

### 2. 런처 → AMS startActivity (단계 2~3)

```java
// 런처 앱 코드
// AOSP 경로: packages/apps/Launcher3/src/com/android/launcher3/Launcher.java
public void onClick(View v) {
    // 아이콘 클릭 시
    startActivitySafely(v, intent, item);
}

// Activity.startActivity → Instrumentation → ActivityTaskManager(Binder)
// → AMS (system_server) 로 진입

// AOSP 경로: frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
public int startActivity(IApplicationThread caller, String callingPackage, ...) {
    // 1. 권한 확인
    // 2. 인텐트 해석 (PMS에 위임)
    // 3. ProcessRecord 확인 → 프로세스 살아있나?
    // 4. 없으면 startProcessLocked()
}
```

### 3. Zygote fork (단계 4)

```java
// AMS가 새 프로세스 요청
// AOSP 경로: frameworks/base/services/core/java/com/android/server/am/ProcessList.java
private Process.ProcessStartResult startProcess(HostingRecord hostingRecord, ...) {
    return Process.start(
        "android.app.ActivityThread",  // 진입점 클래스
        uid, gid, gids,               // 새 프로세스의 UID/GID
        runtimeFlags, ...
    );
}

// 내부적으로 ZygoteProcess가 LocalSocket을 통해 Zygote에 요청 전송
// Zygote는 fork() 시스템 콜 실행
// 자식 프로세스는 ActivityThread.main()에서 시작

// → Zygote 세부는 챕터 6에서
```

### 4. ActivityThread → bindApplication → scheduleLaunchActivity (단계 5~7)

```java
// 새 프로세스: ActivityThread.main()
// AOSP 경로: frameworks/base/core/java/android/app/ActivityThread.java

public static void main(String[] args) {
    Looper.prepareMainLooper();          // 메인 루프 준비

    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);     // AMS에 ApplicationThread 등록
    // attach 내부:
    //   IActivityManager am = ActivityManager.getService();
    //   am.attachApplication(mAppThread, startSeq);
    //   → AMS에 역방향 Binder(ApplicationThread) 전달
    //   → 이제 AMS → 앱 방향 Binder 호출 가능

    Looper.loop();  // 메인 루프 시작 (종료하지 않음)
    // → 메인 루프 상세는 챕터 4에서
}

// AMS → 앱: bindApplication 호출
// ApplicationThread (Binder stub in 앱 프로세스)
private class ApplicationThread extends IApplicationThread.Stub {
    public final void bindApplication(String processName, ...) {
        // 메인 스레드로 마샬링
        sendMessage(H.BIND_APPLICATION, data);
    }
}

// 메인 스레드 H 핸들러가 메시지 처리
class H extends Handler {
    public void handleMessage(Message msg) {
        switch (msg.what) {
            case BIND_APPLICATION:
                handleBindApplication((AppBindData) msg.obj);
                // Application 객체 생성
                // Application.attachBaseContext()
                // Application.onCreate()
                break;
            case EXECUTE_TRANSACTION:
                // LaunchActivityItem → performLaunchActivity
                // Activity.onCreate() 호출
                break;
        }
    }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 앱 시작 시간 이벤트 로그로 추적

```bash
# 앱 시작 이벤트 로그 (ActivityManager 태그)
adb logcat -v time | grep -E "am_proc_start|am_activity_launch_time|Displayed"

# 출력 예:
# am_proc_start: [0, PID, UID, com.example.app, activity, ...]
# am_activity_launch_time: [0, HASH, com.example.app/.MainActivity, 423ms, 423ms]
# ActivityTaskManager: Displayed com.example.app/.MainActivity: +423ms
```

### 실험 2: 전체 시작 과정을 Perfetto로 캡처

```bash
# 10초간 시스템 트레이스 캡처 (앱 시작 직전 실행)
adb shell perfetto -o /data/misc/perfetto-traces/launch.trace -t 10s \
  sched freq idle am wm gfx view input

# 트레이스 파일 PC로 가져오기
adb pull /data/misc/perfetto-traces/launch.trace ./

# ui.perfetto.dev 에서 열어서 확인:
# - "system_server" 스레드: AMS 처리 구간
# - "zygote" 스레드: fork 구간
# - 앱 메인 스레드: bindApplication, LaunchActivity 구간
# - "InputDispatcher" 슬라이스: 터치 처리 구간
```

### 실험 3: 단계별 타이밍 확인

```bash
# Cold start (프로세스 없는 상태에서 시작) 측정
adb shell am force-stop com.example.app
adb shell am start-activity -W com.example.app/.MainActivity

# 출력:
# Starting: Intent { act=android.intent.action.MAIN ... }
# Status: ok
# Activity: com.example.app/.MainActivity
# ThisTime: 520         ← 이 액티비티 시작까지 (ms)
# TotalTime: 520        ← 앱 시작부터 이 액티비티까지 (ms)
# WaitTime: 535         ← am start-activity 명령 실행부터 (ms)

# Warm start (프로세스 살아있지만 액티비티 없는 상태)와 비교
adb shell am start-activity -W com.example.app/.MainActivity
# ThisTime: 120 ← Zygote fork 없으므로 훨씬 빠름
```

---

## ⚡ 성능 임팩트

```
Cold Start 타이밍 (Android 14, Pixel 7 기준):

  터치 이벤트 처리 (InputDispatcher → 런처):  ~10~20ms
  런처 → AMS Binder 왕복:                   ~1~3ms
  AMS 인텐트 해석 + 결정:                    ~5~10ms
  Zygote fork:                               ~20~50ms
  ActivityThread 초기화:                     ~30~80ms
  bindApplication + Application.onCreate(): ~50~200ms (앱마다 다름)
  scheduleLaunchActivity → Activity.onCreate(): ~10~50ms
  ──────────────────────────────────────────
  총 Cold Start:                             ~150ms~500ms+

Warm Start (프로세스 있음, 액티비티 없음):
  Zygote fork 불필요 → 총 ~50~150ms

Hot Start (프로세스 + 액티비티 백스택에 있음):
  AMS → resume 명령만 → 총 ~10~50ms

병목은 어디인가?
  대부분의 앱에서 Application.onCreate()가 가장 비쌈
  불필요한 라이브러리 초기화, ContentProvider 등록이 원인
  → 지연 초기화(Lazy initialization), App Startup 라이브러리로 완화
```

---

## 🤔 트레이드오프

```
이 복잡한 여정의 이유:
  ✅ 보안: 앱이 직접 다른 앱을 시작 불가, AMS가 모든 시작 통제
  ✅ 격리: 각 앱이 독립 프로세스에서 시작
  ✅ 효율: Zygote fork로 JVM 재부팅 없이 수십 ms에 새 프로세스 생성
  ✅ 일관성: AMS가 모든 생명주기를 중앙 관리 → 일관된 생명주기 보장

복잡성의 대가:
  ❌ Cold Start 지연: 최소 수백 ms (Zygote fork + 초기화)
  ❌ 디버깅 어려움: 여러 프로세스·스레드에 걸친 흐름 추적 복잡
  ❌ 메모리: 각 앱이 별도 프로세스 → 수십 MB 기본 사용
  ❌ 오버헤드: AMS를 통한 Binder 왕복이 여러 번

각 단계가 다음 챕터와 연결되는 지점:
  Binder IPC (단계 2, 5, 6, 7)    → Chapter 2: Binder IPC
  AMS 내부 (단계 3)               → Chapter 3: 시스템 서비스와 AMS
  Looper/Handler (단계 7)         → Chapter 4: Looper/Handler/MessageQueue
  bindApplication → onCreate (단계 6, 7) → Chapter 5: 생명주기 실제 흐름
  Zygote fork (단계 4)            → Chapter 6: Zygote와 프로세스
```

---

## 📌 핵심 정리

```
탭 → onCreate 여정: 7단계, 4개 프로세스, 수십 번의 IPC

단계 요약:
  1. 터치 이벤트 → InputDispatcher → WMS → 런처
  2. 런처 startActivity() → Binder → AMS
  3. AMS 인텐트 해석, 프로세스 확인
  4. (없으면) AMS → LocalSocket → Zygote.fork()
  5. 새 프로세스 ActivityThread.main() → AMS.attachApplication()
  6. AMS → bindApplication → Application.onCreate()
  7. AMS → scheduleLaunchActivity → H 핸들러 → Activity.onCreate()

핵심 포인트:
  "startActivity() 한 줄 = 수십 번의 IPC + Zygote fork + 메시지 패싱"
  "onCreate()를 호출하는 것은 AMS가 아닌 ActivityThread의 H 핸들러"
  "새 프로세스 생성 = JVM 재부팅이 아닌 Zygote fork (Copy-on-Write)"

다음 챕터 예고:
  Chapter 2: 이 여정에 등장한 Binder가 어떻게 작동하는가
  Chapter 3: AMS 내부 — ProcessRecord, ActivityRecord, 태스크 관리
  Chapter 4: H 핸들러와 Looper.loop()이 어떻게 메시지를 처리하는가
  Chapter 5: bindApplication → onCreate 콜백 체인의 정확한 출처
  Chapter 6: Zygote fork의 세부 — UID 설정, COW, specialize
```

---

## 🤔 생각해볼 문제

**Q1.** `bindApplication`과 `scheduleLaunchActivity`가 하나의 단계가 아닌 두 개의 별도 Binder 호출로 나뉜 이유는 무엇인가? 만약 하나로 합쳤다면 어떤 기능이 불가능해지는가?

**Q2.** AMS가 `Activity.onCreate()`를 직접 호출하지 않고 Binder → ActivityThread → H 핸들러 → 메시지 큐를 거치는 이유는 무엇인가? 이 간접적인 경로가 주는 이점은?

**Q3.** 런처에서 아이콘을 탭한 후 앱이 나타나기까지 500ms가 걸렸다. Perfetto 트레이스를 열었을 때 어느 구간을 먼저 봐야 하며, 각 구간에서 어떤 지표가 "병목"을 가리키는가?

> 💡 **해설**
>
> **Q1.** `bindApplication`은 Application 객체를 초기화하는 단계다. 여기에는 ContentProvider 등록, Application.onCreate() 실행이 포함된다. 이것이 먼저 완료되어야 Activity가 Application 컨텍스트를 안전하게 사용할 수 있다. 둘을 분리한 또 다른 이유는 "하나의 앱 프로세스가 여러 Activity를 호스팅할 수 있다"는 설계 때문이다. 프로세스 초기화(`bindApplication`)는 프로세스당 한 번이지만, `scheduleLaunchActivity`는 같은 프로세스 내에서 여러 번 호출될 수 있다. 하나로 합치면 Activity가 없는 Service나 BroadcastReceiver만 실행하는 경우에도 불필요한 Activity 시작 코드가 섞이고, 멀티 윈도우나 중간에 다른 Activity 삽입 같은 시나리오 처리가 복잡해진다.
>
> **Q2.** AMS는 system_server의 Binder 스레드 풀에서 실행된다. 만약 AMS가 직접 `onCreate()`를 호출하면, AMS의 Binder 스레드가 Activity 초기화 완료까지 블로킹된다. 이 동안 다른 앱의 AMS 요청이 지연된다. 메시지 큐를 통하면 AMS는 `scheduleLaunchActivity` 메시지를 앱 메인 스레드 큐에 넣은 뒤 즉시 반환할 수 있다. 또한 이 구조 덕분에 Activity 콜백이 항상 메인 스레드에서 실행되는 것이 보장된다 — `scheduleLaunchActivity` 메시지가 메인 Looper의 MessageQueue에 들어가므로, 메인 스레드가 처리한다. AMS 스레드에서 직접 호출하면 스레드 안전성 문제가 발생한다.
>
> **Q3.** 먼저 Perfetto에서 `system_server` 프로세스의 `startActivity` 슬라이스부터 찾는다. 이 슬라이스가 길면(>10ms) AMS 내부 처리(인텐트 해석, 권한 확인)가 병목이다. 다음으로 `zygote` 프로세스의 fork 슬라이스를 확인한다. fork 시간이 길면(>50ms) 시스템 메모리 압박이나 CoW 페이지 폴트가 의심된다. 새 앱 프로세스의 메인 스레드에서 `bindApplication` 슬라이스가 길면(>100ms) `Application.onCreate()`에 초기화 비용이 집중된 것이다. `ContentProvider` 슬라이스가 길게 보이면 ContentProvider 초기화가 시작 시간을 잡아먹는 것으로, Jetpack App Startup 라이브러리로 통합하거나 Lazy 초기화로 개선할 수 있다. `performLaunchActivity` 이후 첫 프레임 완료(`Choreographer#doFrame`) 시간이 길면 `onCreate()` 또는 `onStart()`/`onResume()`에서 메인 스레드 블로킹이 발생한 것이다.

---

<div align="center">

**[⬅️ 이전: 앱 프로세스와 샌드박스](./04-app-process-sandbox.md)** | **[홈으로 🏠](../README.md)**

</div>
