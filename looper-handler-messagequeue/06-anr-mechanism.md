# ANR의 메커니즘 — 5초의 정체

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- ANR의 5초/10초/20초 타임아웃은 어디에서 왔는가?
- ANR은 "메시지 처리 시간"이 아니라 정확히 무엇을 측정하는가?
- AMS는 어떻게 앱이 응답하지 않음을 감지하는가?
- `traces.txt`는 어떤 과정으로 채워지는가?
- WatchdogService와 ANR의 차이는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 앱이 응답하지 않는데 사용자는 그 이유를 모른다

메인 스레드가 무거운 작업을 수행 중이면 터치 이벤트가 처리되지 않는다. 사용자는 버튼을 눌러도 반응이 없고, 화면이 멈춘 것처럼 보인다. 이 상태가 일정 시간 지속되면 시스템이 "앱이 응답하지 않습니다" 다이얼로그를 표시하고 앱을 강제 종료할 기회를 제공한다.

이것이 **ANR(Application Not Responding)**이다. ANR은 앱의 버그가 아니라 사용자 경험을 보호하기 위한 시스템 안전장치다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "메시지 하나가 5초를 넘으면 ANR이 발생한다"

가장 흔한 오해다. ANR은 "한 메시지 처리 시간"을 측정하지 않는다. ANR은 **디스패치 요청에 대한 응답 시간**을 측정한다.

```
오해:
  handler.post { Thread.sleep(6_000) }  → ANR ← 반드시 그런 건 아님
  (처리 중이라는 건 시스템이 알고 있을 수도 있음)

실제:
  AMS: "5초 전에 입력 이벤트를 보냈는데 왜 아직 안 받았어?"
  → ANR
```

### Before: "ANR = 크래시"

ANR은 앱 크래시(예외)가 아니다. 앱 프로세스는 살아있지만 응답하지 않는 상태다. 크래시는 `crash_log`에, ANR은 `/data/anr/traces.txt`에 기록된다.

---

## ✨ 올바른 이해와 사용

ANR은 세 가지 시나리오에서 각기 다른 타임아웃으로 발생한다.

| 시나리오 | 타임아웃 | 담당 |
|---------|---------|------|
| 입력 이벤트 무응답 | 5초 | InputDispatcher |
| BroadcastReceiver (전경 앱) | 10초 | AMS |
| BroadcastReceiver (백그라운드 앱) | 60초 | AMS |
| Service.onCreate / onStartCommand | 20초 | AMS |
| Service.onBind | 20초 | AMS |

---

## 🔬 내부 동작 원리

### 1. 입력 이벤트 ANR — InputDispatcher가 감시

입력 ANR은 AMS가 아니라 `InputDispatcher`(네이티브 레이어)가 처리한다.

```cpp
// frameworks/native/services/inputflinger/dispatcher/InputDispatcher.cpp

// 5초 상수
static constexpr std::chrono::nanoseconds DEFAULT_INPUT_DISPATCHING_TIMEOUT =
    5s;  // 5,000,000,000 ns

// 디스패치 타임아웃 체크
nsecs_t InputDispatcher::processAnrsLocked() {
    // 보낸 이벤트에 대한 완료(finish) 응답이 오지 않으면 ANR
    for (const auto& connection : mAnrTracker) {
        if (isConnectionResponsive(*connection)) continue;

        // 응답이 없으면 ANR 보고
        onAnrLocked(connection);
    }
}
```

흐름:

```
터치 발생
    │
    ▼
InputDispatcher가 앱의 InputChannel에 이벤트 전송
    │
    │  타이머 시작 (5초)
    ▼
앱 메인 스레드 처리
    │  (만약 메인 스레드가 블록되면...)
    │
5초 경과, 완료 응답 없음
    │
    ▼
InputDispatcher → AnrReporter → AMS.inputDispatchingTimedOut()
    │
    ▼
ANR 다이얼로그 표시 + traces.txt 수집
```

중요한 것은 **입력 이벤트를 전송한 시각부터 앱이 처리 완료 응답을 보낼 때까지**의 시간이다. 앱이 다른 무거운 작업을 하고 있어서 입력 메시지 자체를 큐에서 꺼내지 못하는 상황도 ANR을 트리거한다.

### 2. BroadcastReceiver ANR — AMS 감시

```java
// frameworks/base/services/core/java/com/android/server/am/BroadcastQueue.java

// 타임아웃 상수 (전경 브로드캐스트)
static final int BROADCAST_FG_TIMEOUT = 10 * 1000;  // 10초

// 백그라운드 브로드캐스트
static final int BROADCAST_BG_TIMEOUT = 60 * 1000;  // 60초

void processNextBroadcastLocked(boolean fromMsg, boolean skipOomAdj) {
    // 브로드캐스트 디스패치 전에 타임아웃 예약
    setBroadcastTimeoutLocked(timeoutTime);
    // ...
    performReceiveLocked(filter.receiverList.app, filter.receiverList.receiver,
                        new Intent(r.intent), r.resultCode, ...);
}

final void setBroadcastTimeoutLocked(long timeoutTime) {
    if (!mPendingBroadcastTimeoutMessage) {
        Message msg = mHandler.obtainMessage(BROADCAST_TIMEOUT_MSG, this);
        mHandler.sendMessageAtTime(msg, timeoutTime);
        mPendingBroadcastTimeoutMessage = true;
    }
}

// 타임아웃 발생 시
final void broadcastTimeoutLocked(boolean fromMsg) {
    // r.receiver가 타임아웃 내에 완료 신호를 보내지 않은 경우
    Slog.w(TAG, "Timeout of broadcast " + r + " - receiver=" + r.receiver);
    // ANR 처리
    mService.appNotResponding(anrProcess, ...);
}
```

`sendBroadcast()` → AMS가 `BroadcastReceiver.onReceive()` 호출을 디스패치 → 10초 타이머 시작 → `onReceive()`가 반환하거나 `goAsync()`+`PendingResult.finish()`로 완료 신호 → 타이머 취소.

### 3. Service ANR — AMS 감시

```java
// frameworks/base/services/core/java/com/android/server/am/ActiveServices.java

// Service 시작 타임아웃 상수
static final int SERVICE_TIMEOUT = 20 * 1000;      // 전경: 20초
static final int SERVICE_BACKGROUND_TIMEOUT = SERVICE_TIMEOUT * 10;  // 백그라운드: 200초

void scheduleServiceTimeoutLocked(ProcessRecord proc) {
    if (proc.executingServices.size() == 0 || proc.thread == null) {
        return;
    }
    Message msg = mAm.mHandler.obtainMessage(
            ActivityManagerService.SERVICE_TIMEOUT_MSG);
    msg.obj = proc;
    // SERVICE_TIMEOUT 후에 타임아웃 메시지 발송
    mAm.mHandler.sendMessageDelayed(msg,
            proc.execServicesFg ? SERVICE_TIMEOUT : SERVICE_BACKGROUND_TIMEOUT);
}
```

`startService()` → AMS가 `Service.onCreate()` / `onStartCommand()` 호출 → 20초 타이머 → 메서드 반환 → 타이머 취소.

### ANR 다이얼로그 트리거 흐름

```java
// frameworks/base/services/core/java/com/android/server/am/
//   ProcessErrorStateRecord.java (Android 12+에서 분리)
// 또는 ActivityManagerService.java (구버전)

void appNotResponding(ProcessRecord app, ActivityRecord activity,
        ActivityRecord parent, boolean aboveSystem, String annotation) {

    // 1. ANR 정보 수집
    ArrayList<Integer> firstPids = new ArrayList<>(5);
    // app.pid (ANR 발생 앱)
    // system_server pid
    // ...

    // 2. SIGQUIT 전송 → 모든 pid의 스택 트레이스 덤프
    //    → /data/anr/traces.txt 또는 /data/anr/anr_<timestamp>
    dumpStackTraces(true, firstPids, ...);

    // 3. ANR 정보 기록
    mService.addErrorToDropBox("anr", app, ...);

    // 4. 사용자에게 ANR 다이얼로그 표시
    mService.mUiHandler.sendMessage(
        Message.obtain(mService.mUiHandler,
                       ActivityManagerService.SHOW_NOT_RESPONDING_UI_MSG, ...));
}
```

### traces.txt 수집 흐름 — SIGQUIT

```java
// frameworks/base/services/core/java/com/android/server/am/
//   ProcessRecord.java

static void dumpStackTraces(String tracesFile, ArrayList<Integer> pids, ...) {
    // 각 pid에 SIGQUIT(3) 전송
    for (int pid : pids) {
        Os.kill(pid, OsConstants.SIGQUIT);
    }
    // 잠시 대기 후 덤프 완료 확인
}
```

```
SIGQUIT(3) 전송 → ART 런타임의 시그널 핸들러 실행
    │
    ▼
art/runtime/signal_catcher.cc (SignalCatcher 스레드)
    │  모든 자바 스레드의 스택 트레이스 수집
    ▼
/data/anr/traces.txt 또는 /data/anr/anr_<timestamp>.txt 파일 작성
```

### traces.txt 직접 유발

```bash
# 1. 대상 앱 PID 확인
adb shell pidof com.example.myapp

# 2. SIGQUIT으로 스택 덤프 강제 유발 (ANR 없이도 가능)
adb shell kill -3 <pid>

# 3. 덤프 파일 위치 확인
adb shell ls -la /data/anr/

# 4. 파일 읽기 (루트 또는 debuggable 빌드 필요)
adb shell cat /data/anr/traces.txt

# 또는 adb bugreport로 전체 수집
adb bugreport ./bugreport.zip
```

### traces.txt 구조 읽기

```
----- pid 12345 at 2024-01-15 10:30:00 -----
Cmd line: com.example.myapp
Build fingerprint: '...'

ABI: 'arm64'

"main" prio=5 tid=1 Blocked
  | group="main" sCount=1 ...
  | state=S ...
  at android.database.sqlite.SQLiteConnection.nativeExecute(Native Method)
  - waiting to lock <0x1234> (a android.database.sqlite.SQLiteDatabase)
  at android.database.sqlite.SQLiteDatabase.query(...)
  at com.example.myapp.DataRepository.getData(...)      ← 원인!
  at com.example.myapp.MainActivity.onClick(...)
  at android.view.View.performClick(...)
  at android.os.MessageQueue.next(...)
  at android.os.Looper.loopOnce(...)
  at android.os.Looper.loop(...)
  at android.app.ActivityThread.main(...)

"DatabaseThread" prio=5 tid=15 Blocked
  | ...
  at ...                                                 ← 락 소유자
  - locked <0x1234> (a android.database.sqlite.SQLiteDatabase)
```

ANR 원인 파악 포인트:
1. "main" 스레드의 상태: `Blocked`, `Waiting`, `Sleeping`
2. `waiting to lock`이 있으면 어떤 스레드가 락을 보유 중인지 확인
3. 호출 스택에서 앱 코드(패키지명)가 보이는 지점이 원인

### ANR 기록 확인 (traces.txt 없이도)

```bash
# AMS의 ANR 기록 확인
adb shell dumpsys activity | grep -A 20 "ANR in"

# 최근 ANR 이력
adb shell dumpsys activity processes | grep -i "anr"

# DropBox에서 ANR 이벤트 확인
adb shell dumpsys dropbox --print | grep -A 50 "anr"
```

### WatchdogService와 ANR의 차이

```
ANR (Application Not Responding):
  대상: 앱 프로세스
  감시자: InputDispatcher, AMS
  기준: 입력 처리/브로드캐스트/서비스 응답 시간
  결과: ANR 다이얼로그 (사용자가 기다리거나 종료 선택)

WatchdogService (system_server 내부 감시자):
  대상: system_server 자체
  감시자: com.android.server.Watchdog
  기준: 핵심 시스템 서비스 스레드의 응답성
  결과: system_server 프로세스 재시작 → 기기 재부팅
```

```java
// frameworks/base/services/core/java/com/android/server/Watchdog.java

public class Watchdog extends Thread {
    // system_server의 여러 핸들러 스레드를 감시
    // 각 핸들러에 "heartbeat" 메시지를 보내고
    // 일정 시간 내에 처리되지 않으면 system_server kill → 재부팅

    static final int DEFAULT_TIMEOUT = 60 * 1000;  // 60초

    @Override
    public void run() {
        while (true) {
            // 모든 Monitor에 체크 요청
            for (HandlerChecker checker : mHandlerCheckers) {
                checker.scheduleCheckLocked();
            }
            // 30초 대기 후 결과 확인
            Thread.sleep(DEFAULT_TIMEOUT / 2);

            if (isOverdueLocked()) {
                // 응답 없음 → system_server 종료 → 재부팅
                Process.killProcess(Process.myPid());
            }
        }
    }
}
```

ANR은 앱 레벨의 안전장치, WatchdogService는 시스템 레벨의 안전장치다.

---

## 💻 실험으로 확인하기

### ANR 의도적으로 재현

```kotlin
// 이 코드를 메인 스레드에서 실행하면 입력 ANR이 발생한다
// (실험용 코드, 프로덕션에서 사용 금지)
button.setOnClickListener {
    Thread.sleep(10_000)  // 10초 블로킹 → 5초 후 ANR
}
```

```bash
# logcat에서 ANR 감지 로그 관찰
adb logcat -v time | grep -E "ANR|anr|ActivityManager"

# 예상 출력:
# E/ActivityManager: ANR in com.example.myapp
#   PID: 12345
#   Reason: Input dispatching timed out (com.example.myapp/.MainActivity,
#            Waiting to send non-key event because the touched window has
#            not finished processing certain input events ...)
#   Load: 0.1 / 0.1 / 0.1
#   ...
```

### traces.txt 수동 덤프 및 분석

```bash
# 1. 앱 실행 중에 즉시 덤프
adb shell kill -3 $(adb shell pidof com.example.myapp)

# 2. 생성된 파일 확인
adb shell ls -la /data/anr/

# 3. PC로 가져오기 (debuggable 빌드)
adb pull /data/anr/traces.txt ./

# 4. 메인 스레드 상태 추출
grep -A 50 '"main"' traces.txt | head -60
```

### ANR 이후 AMS 기록 확인

```bash
# ANR 이후 dumpsys로 기록 확인
adb shell dumpsys activity | grep -B 2 -A 30 "ACTIVITY MANAGER CRASH"

# 또는 directly
adb shell dumpsys activity | grep -E "ANR|not responding"
```

### Perfetto로 ANR 직전 메인 스레드 분석

```bash
# ANR 재현 직전 Perfetto 시작
adb shell perfetto -o /data/misc/perfetto-traces/anr_trace.pb -t 15s \
  sched freq idle am gfx view input

# ui.perfetto.dev에서 열기
# - 메인 스레드 트랙에서 긴 슬라이스 (블로킹 작업) 확인
# - InputDispatcher의 타임아웃 슬라이스 확인
# - "not responding" 마커 찾기
```

---

## ⚡ 성능 임팩트

| 타임아웃 종류 | 시간 | 앱 영향 |
|------------|-----|--------|
| 입력 이벤트 무응답 | 5초 | 터치 반응 없음, 사용자 체감 즉각적 |
| BroadcastReceiver (전경) | 10초 | 앱 전체 멈춤 |
| BroadcastReceiver (백그라운드) | 60초 | 백그라운드 작업 중단 |
| Service 시작 | 20초 | 서비스 시작 불가 |

실제로 ANR이 발생하지 않더라도, 메인 스레드가 수백 밀리초 블록되면 사용자는 이미 앱이 느리다고 느낀다. 16ms 기준으로 생각해야 한다.

```
16ms  → 한 프레임. 이 안에 처리 안 되면 프레임 드롭
100ms → 사용자가 지연 체감 시작
300ms → "앱이 느리다"
1000ms → "버그인가?"
5000ms → ANR 다이얼로그
```

---

## 🤔 트레이드오프

**ANR 메커니즘의 장점:**
- 사용자가 응답 없는 앱에서 빠져나올 수 있는 탈출구 제공
- 개발 중 문제를 강제로 드러냄 (traces.txt 분석)
- 시스템 전체 안정성 유지 (한 앱이 시스템 리소스를 독점하지 못하게)

**단점과 오해:**
- 타임아웃이 고정되어 있어 일부 합법적인 긴 작업(예: 보안 키 생성)도 ANR을 유발
- traces.txt 덤프 자체가 수백 밀리초의 CPU 부하를 유발 (시스템 전체에 SIGQUIT)
- 실 사용자 환경에서는 Play Console의 ANR 리포트가 더 실용적

**Play Console ANR 리포트:**
```bash
# 로컬 traces.txt와 달리 Play Console은
# - 기기 모델, OS 버전, 발생 빈도, 영향받는 사용자 수 제공
# - symbolicated 스택 트레이스 (난독화 해제)
# - 유사 ANR 클러스터링
```

---

## 📌 핵심 정리

```
ANR 3종류와 타임아웃
  입력 이벤트: 5초 (InputDispatcher 감시)
  BroadcastReceiver 전경: 10초 (AMS 감시)
  Service onCreate/onStartCommand: 20초 (AMS 감시)

ANR ≠ 메시지 처리 시간
  ANR = 디스패치 요청 → 완료 응답까지의 시간
  메인 스레드가 다른 작업 중이어도 ANR 가능
  (입력 이벤트가 큐에서 꺼내지지 않는 상황)

traces.txt 수집 흐름
  AMS → SIGQUIT(3) → ART SignalCatcher 스레드
    → 모든 자바 스레드 스택 수집
    → /data/anr/traces.txt 작성

traces.txt 분석 핵심
  "main" 스레드 상태 (Blocked/Waiting/Sleeping)
  waiting to lock → 어떤 스레드가 락 보유 중인지
  스택에서 앱 패키지명이 보이는 곳이 원인

수동 덤프
  adb shell kill -3 <pid>     ← SIGQUIT으로 ANR 없이 덤프
  adb pull /data/anr/traces.txt

WatchdogService ≠ ANR
  Watchdog: system_server 내부 감시, 60초, 재부팅
  ANR: 앱 감시, 5~60초, 다이얼로그

예방 원칙
  메인 스레드에서 블로킹 IO, 락 경합, 대용량 계산 금지
  무거운 작업 → HandlerThread / Dispatchers.IO / WorkManager
```

---

## 🤔 생각해볼 문제

**Q1.** `BroadcastReceiver.onReceive()`에서 `goAsync()`를 호출하면 10초 타임아웃이 어떻게 바뀌는가?

> 💡 **해설:** `goAsync()`는 `PendingResult` 객체를 반환하며, `onReceive()` 자체는 즉시 return한다. 이 시점에서 AMS는 `onReceive()`가 완료됐다고 보지 않고 타이머를 계속 유지한다. 실제 완료는 `PendingResult.finish()`를 호출할 때 AMS에 신호가 간다. 따라서 `goAsync()`를 써도 총 허용 시간은 여전히 10초(전경)다. 흔한 실수는 `goAsync()`로 비동기 처리를 시작했지만 `finish()`를 호출하는 것을 잊는 것이다. 이 경우 타이머가 취소되지 않아 10초 후 ANR이 발생한다. `finish()`는 반드시 `try-finally`로 보호해야 한다. Android 12+에서는 `goAsync()` 사용 시 추가 시간이 부여되지 않으며, 여전히 10초 이내에 `finish()`를 호출해야 한다.

**Q2.** 메인 스레드에서 `synchronized` 블록으로 락을 기다리는 상황과 `Thread.sleep(6000)`으로 잠드는 상황은 ANR 측면에서 어떻게 다른가?

> 💡 **해설:** ANR 발생 결과는 같지만 원인과 traces.txt 내용이 다르다. `Thread.sleep(6000)` 상황에서 메인 스레드 상태는 `Sleeping`이고, 스택에 `Thread.sleep`이 보인다. 락 대기 상황에서는 `Blocked` 상태이고 `waiting to lock <0x...>`과 락을 소유한 스레드가 함께 표시된다. 후자가 더 복잡한 이유는 락을 소유한 스레드가 메인 스레드가 아닌 백그라운드 스레드일 수 있고, 그 스레드가 또 다른 무언가를 기다리는 데드락일 수 있기 때문이다. traces.txt에서 "held mutexes" 필드와 락 소유자 스레드 스택을 추적하는 것이 디버깅의 핵심이다. `Thread.sleep`은 원인이 코드에 직접 드러나지만, 락 경합은 여러 스레드를 교차 분석해야 한다.

**Q3.** ANR이 발생했을 때 "기다리기" 버튼을 누르면 어떤 일이 일어나는가? 앱은 정상화되는가?

> 💡 **해설:** "기다리기"를 선택하면 ANR 다이얼로그가 닫히고 앱에 더 시간이 주어진다. AMS는 타임아웃 카운터를 리셋하지 않고 단지 다이얼로그를 숨긴다. 메인 스레드가 블로킹 중이라면 그 작업이 완료될 때까지 계속 응답 불능 상태다. 작업이 완료되면 메인 스레드가 다시 메시지를 처리할 수 있게 되고 UI가 반응한다. 반면 블로킹이 해소되지 않으면 잠시 후 다시 ANR 다이얼로그가 표시될 수 있다. "강제 종료"를 선택하면 AMS가 `Process.killProcess(pid)`로 앱 프로세스를 죽인다. 중요한 것은 ANR 다이얼로그 자체가 별도의 시스템 오버레이 윈도우로 표시되므로, 앱 메인 스레드의 상태와 무관하게 사용자 입력을 받을 수 있다.

---

<div align="center">

**[⬅️ 이전: 비동기 패턴](./05-async-patterns.md)** | **[홈으로 🏠](../README.md)**

</div>
