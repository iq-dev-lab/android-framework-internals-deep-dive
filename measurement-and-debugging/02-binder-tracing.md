# Binder 추적 — 트랜잭션을 눈으로 보기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `/sys/kernel/debug/binder/stats`에서 무엇을 읽으면 과도한 IPC를 잡을 수 있는가?
- 한 프레임에 Binder 호출이 몇 번 일어나는지 어떻게 확인하는가?
- `oneway` 플래그가 빠져서 메인 스레드가 블로킹되는 상황을 어떻게 진단하는가?
- Perfetto의 `android.binder_metrics` 모듈이 debugfs보다 어떤 점이 나은가?

---

## 🔍 왜 이게 존재하는가

### 보이지 않는 IPC 비용

Binder 호출은 개발자 코드에서 일반 메서드 호출처럼 보인다. `getSystemService()`를 호출하거나, ContentProvider에서 데이터를 읽거나, 서비스와 통신할 때 — 이 모든 것이 내부적으로 Binder 트랜잭션이다.

```
개발자가 보는 것:
  val name = packageManager.getApplicationLabel(info)  // 평범한 메서드 호출

실제로 일어나는 것:
  앱 프로세스 → /dev/binder 드라이버 → system_server 프로세스 (PMS)
  → 응답 대기 → 드라이버 → 앱 프로세스로 결과 복귀
  
  이 왕복에 보통 0.1ms ~ 1ms 소요
  16ms 프레임 예산에서 100번 호출하면 10ms ~ 100ms 낭비
```

문제는 이 비용이 메서드 호출 스택에는 나타나지 않는다는 것이다. CPU 프로파일러에서는 "메서드 실행 시간"으로만 잡히는데, 실제로는 그 시간의 대부분이 Binder IPC 대기다. 그래서 Binder 호출을 직접 추적하는 도구가 필요하다.

---

## 😱 흔한 오해

### Before: IPC 비용을 무시한다

```kotlin
// RecyclerView 어댑터 안에서, 항목마다 호출
override fun onBindViewHolder(holder: ViewHolder, position: Int) {
    val appInfo = packageManager.getApplicationInfo(packageName, 0)  // Binder!
    val label = packageManager.getApplicationLabel(appInfo)           // Binder!
    val icon = packageManager.getApplicationIcon(appInfo)             // Binder!
    holder.bind(label, icon)
}

// 100개 항목 = 300번 Binder 호출
// 각 호출 ~0.5ms = 150ms IPC 비용
// 16ms 프레임 예산의 9배
// → 심각한 jank 유발
```

### Before: oneway를 빠뜨린 AIDL 인터페이스

```aidl
// 잘못된 설계
interface IEventCallback {
    void onEvent(in Event event);  // oneway 없음 → 동기 호출
}

// 서버가 이 콜백을 메인 스레드에서 호출하면:
// 클라이언트 메인 스레드 → onEvent 완료 대기 → 응답 올 때까지 블로킹
// 클라이언트가 느리면 서버도 블로킹
// 서로 블로킹하면 → 데드락 가능성
```

---

## ✨ 올바른 이해

### debugfs로 Binder 통계 읽기

커널의 debugfs를 통해 Binder 드라이버의 내부 통계를 직접 볼 수 있다.

```bash
# Binder 전역 통계
adb shell cat /sys/kernel/debug/binder/stats

# 진행 중인 트랜잭션 목록
adb shell cat /sys/kernel/debug/binder/transactions

# 특정 프로세스의 상세 정보
adb shell cat /sys/kernel/debug/binder/proc/<pid>
```

단, Android 9+에서는 `/sys/kernel/debug`에 대한 접근이 제한된 기기가 많다. 이럴 때는 Perfetto의 `android.binder_metrics` 모듈을 사용한다.

---

## 🔬 내부 동작 원리

### /sys/kernel/debug/binder/stats 읽기

```bash
adb shell cat /sys/kernel/debug/binder/stats
```

실제 출력:

```
binder stats:
BC_TRANSACTION: 482934
BC_REPLY: 481892
BC_FREE_BUFFER: 963214
BC_INCREFS: 8432
BC_ACQUIRE: 8432
BC_RELEASE: 8420
BC_DECREFS: 8420
BC_INCREFS_DONE: 8432
BC_ACQUIRE_DONE: 8432
BC_REGISTER_LOOPER: 24
BC_ENTER_LOOPER: 12
BC_EXIT_LOOPER: 0
BR_TRANSACTION: 482934
BR_REPLY: 481892
BR_DEAD_REPLY: 4
BR_FAILED_REPLY: 2
BR_ERROR: 0
BR_OK: 963828
BR_TRANSACTION_COMPLETE: 482936
BR_INCREFS: 8432
BR_ACQUIRE: 8432
BR_RELEASE: 8420
BR_DECREFS: 8420
BR_NOOP: 0
BR_SPAWN_LOOPER: 8
```

**핵심 수치:**

| 필드 | 의미 |
|------|------|
| `BC_TRANSACTION` | 클라이언트가 서버에 보낸 동기 트랜잭션 총수 |
| `BC_REPLY` | 서버가 클라이언트에게 보낸 응답 총수 |
| `BR_DEAD_REPLY` | 상대 프로세스가 이미 죽어 실패한 트랜잭션 |
| `BR_FAILED_REPLY` | 기타 이유로 실패한 트랜잭션 |
| `BR_SPAWN_LOOPER` | Binder 드라이버가 스레드 풀 확장을 요청한 횟수 |

`BR_SPAWN_LOOPER`가 많다는 건 기본 15개 스레드로 부족해서 계속 스레드를 추가로 요청했다는 뜻이다. Binder 스레드 풀이 포화 상태라는 신호다.

---

### /sys/kernel/debug/binder/transactions 읽기

```bash
adb shell cat /sys/kernel/debug/binder/transactions
```

실제 출력:

```
binder transactions:
outgoing transactions for context manager (pid 234):
  pending: none
  
incoming transactions for context manager (pid 234):
  pending: none

proc 18742 (com.example.myapp):
outgoing transactions:
  t18923: to proc 745 thread 746 code 8 flags 0 pri 0:99 r1
    node 2341 size 132:0 data 0x7f8a3b20c0 offsets 0x7f8a3b20c8 outstanding buffers 1

incoming transactions:
  t18924: from proc 745 thread 789 to thread 18745 code 8 flags 0 pri 0:99 r0
    node 2342 size 64:0 outstanding buffers 0
```

**읽는 법:**

| 필드 | 의미 |
|------|------|
| `t18923` | 트랜잭션 ID |
| `to proc 745` | system_server 프로세스 (PID 745) 에 보내는 중 |
| `code 8` | AIDL 인터페이스의 트랜잭션 코드 번호 |
| `flags 0` | 0 = 동기(sync), 1 = oneway(비동기) |
| `size 132:0` | Parcel 데이터 크기 (data:offsets 바이트) |
| `outstanding buffers 1` | 아직 해제되지 않은 버퍼가 1개 있음 |

`flags 0`인 트랜잭션이 메인 스레드에서 진행 중이라면 응답이 올 때까지 메인 스레드는 블로킹된다.

---

### /sys/kernel/debug/binder/proc/<pid> 읽기

특정 프로세스의 상세한 Binder 상태를 본다.

```bash
# 내 앱의 PID를 먼저 확인
adb shell pidof com.example.myapp

# 해당 PID로 상세 정보
adb shell cat /sys/kernel/debug/binder/proc/18742
```

실제 출력:

```
binder proc state:
proc 18742
context binder
  threads: 4
  requested threads: 0+0/15
  ready threads: 3
  free async space: 520192
  nodes: 3
  refs: 12: 12 strong 12 weak
  buffers: 1 allocated 0 pending
  pending transactions: 0
  
  thread 18742: l 12 need_return 1 tr 0
  thread 18745: l 11 need_return 0 tr 0
  thread 18749: l 11 need_return 0 tr 0
  thread 18751: l 11 need_return 0 tr 0
  
  node 1234: u0000007f3b4c5678 c0000007f3b4c5670 pri 0:99 hs 1 hw 1 ls 1 lw 1 is 1 iw 1 tr 1 proc 745
  node 2341: u0000007f3b4c1234 c0000007f3b4c123c pri 0:99 hs 1 hw 1 ls 1 lw 1 is 1 iw 1 tr 0 proc 745
  
  ref 12: desc 12 node 5678 s 1 w 1 death 0000000000000000
  ref 15: desc 15 node 9012 s 1 w 1 death 0000000000000000
```

**읽는 법:**

| 필드 | 의미 |
|------|------|
| `threads: 4` | 현재 이 프로세스의 Binder 스레드 수 |
| `requested threads: 0+0/15` | 현재 대기 중/요청 중 / 최대 한도 |
| `ready threads: 3` | 새 트랜잭션을 받을 수 있는 스레드 수 |
| `free async space: 520192` | oneway 트랜잭션을 위한 남은 버퍼 공간 (bytes) |
| `pending transactions: 0` | 처리 대기 중인 트랜잭션 수 |

`ready threads: 0`이 되면 새 트랜잭션은 스레드가 풀릴 때까지 대기한다. `free async space`가 0에 가까워지면 oneway 트랜잭션이 실패하거나 지연된다.

---

### 과도한 IPC 진단 — 한 프레임 안의 Binder 호출 세기

```bash
# Before 캡처: 특정 프로세스의 BC_TRANSACTION 카운터 기록
adb shell cat /sys/kernel/debug/binder/proc/18742 | grep "pending transactions"

# 앱에서 문제 시나리오 실행 (예: RecyclerView 스크롤)

# After 캡처: 다시 카운터 확인
adb shell cat /sys/kernel/debug/binder/proc/18742 | grep "pending transactions"

# 더 정밀한 방법: Perfetto로 Binder 슬라이스 캡처
adb shell perfetto \
  -o /data/misc/perfetto-traces/binder_trace \
  -t 5s \
  -c - <<EOF
buffers: { size_kb: 32768 }
data_sources: { config { name: "android.binder_metrics" } }
data_sources: { config { name: "linux.ftrace"
  ftrace_config { ftrace_events: "binder/binder_transaction"
                  ftrace_events: "binder/binder_transaction_received"
                  ftrace_events: "binder/binder_transaction_alloc_buf" } } }
EOF
```

---

### oneway 누락 진단

동기 Binder 호출이 메인 스레드에서 발생하고 있는지 확인하는 방법:

```bash
# 1. strict mode 활성화 (개발 중)
# 앱 코드에서:
StrictMode.setThreadPolicy(
    StrictMode.ThreadPolicy.Builder()
        .detectCustomSlowCalls()
        .detectNetwork()
        .penaltyLog()     // logcat에 기록
        .penaltyDeath()   // 또는 크래시로 강제 발견
        .build()
)

# 메인 스레드에서 Binder 호출 시 logcat에:
# StrictMode policy violation; ~duration=234 ms: android.os.StrictMode$StrictModeCustomViolation
```

Perfetto에서 확인하는 방법:

```
ui.perfetto.dev에서 트레이스 열기
→ 앱 메인 스레드 트랙 클릭
→ "binder transaction" 슬라이스 찾기
→ 슬라이스 클릭 → 오른쪽 패널에서
   "is_oneway: false" + 긴 duration → 문제
   "is_oneway: true"                → 비동기, 블로킹 없음
```

**AIDL 수정:**

```aidl
// 잘못된 설계 (응답이 필요 없는 이벤트 콜백인데 동기)
interface IEventCallback {
    void onEvent(in Event event);
}

// 올바른 설계
interface IEventCallback {
    oneway void onEvent(in Event event);
    // oneway = 클라이언트가 응답을 기다리지 않고 즉시 반환
    // 단, 반환값을 받을 수 없고, 예외도 전달되지 않음
}
```

---

### Perfetto android.binder_metrics 모듈

debugfs보다 구조화된 방식으로 Binder를 분석할 수 있다.

```bash
adb shell perfetto \
  -o /data/misc/perfetto-traces/trace.perfetto \
  -t 10s \
  sched binder_driver binder_lock
```

또는 설정 파일로:

```
# perfetto_config.pbtxt
buffers: { size_kb: 65536 }
data_sources: {
  config {
    name: "android.binder_metrics"
    android_binder_config {
      record_alloc_info: true
    }
  }
}
data_sources: {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "binder/binder_transaction"
      ftrace_events: "binder/binder_transaction_received"
      ftrace_events: "binder/binder_transaction_alloc_buf"
      ftrace_events: "binder/binder_lock"
      ftrace_events: "binder/binder_locked"
      ftrace_events: "binder/binder_unlock"
    }
  }
}
```

```bash
adb shell perfetto --txt -c /data/local/tmp/perfetto_config.pbtxt \
  -o /data/misc/perfetto-traces/binder.perfetto
adb pull /data/misc/perfetto-traces/binder.perfetto .
```

ui.perfetto.dev에서 열면 "Binder Transactions" 트랙이 나타나고, 각 트랜잭션 슬라이스에서 다음을 볼 수 있다:

```
슬라이스 정보:
  name: "binder transaction"
  duration: 2.4ms
  args:
    transaction_id: 18923
    dest_pid: 745
    dest_name: system_server
    is_reply: false
    is_oneway: false    ← 동기 호출!
    code: 8
    data_size: 132
    offsets_size: 0
```

PerfettoSQL로 분석:

```sql
-- 앱 메인 스레드에서 발생한 동기 Binder 호출과 소요 시간
SELECT
  t.name,
  s.dur / 1e6 AS dur_ms,
  args.string_value AS dest_name
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread t ON tt.utid = t.utid
JOIN process p ON t.upid = p.upid
LEFT JOIN args ON s.arg_set_id = args.arg_set_id
  AND args.key = 'dest_name'
WHERE p.name = 'com.example.myapp'
  AND t.name = 'main'
  AND s.name = 'binder transaction'
  AND s.dur > 1000000  -- 1ms 이상인 것만
ORDER BY s.dur DESC;
```

---

## 💻 실험으로 확인하기

### 시나리오: RecyclerView에서 과도한 IPC 발견

```bash
# 1. 앱 실행 후 PID 확인
PID=$(adb shell pidof com.example.myapp)

# 2. 스크롤 전 Binder 통계 스냅샷
adb shell cat /sys/kernel/debug/binder/stats > binder_before.txt

# 3. 앱에서 RecyclerView를 빠르게 스크롤
# (5초간 스크롤)

# 4. 스크롤 후 스냅샷
adb shell cat /sys/kernel/debug/binder/stats > binder_after.txt

# 5. 차이 비교
diff binder_before.txt binder_after.txt

# BC_TRANSACTION 카운터 증가량 = 5초간 Binder 호출 횟수
# 초당 100+이면 과도한 IPC
```

### 시나리오: oneway 누락으로 인한 메인 스레드 블로킹

```bash
# Perfetto로 Binder 추적
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 5s \
  sched binder_driver

# 트레이스 pull
adb pull /data/misc/perfetto-traces/trace ./binder_trace.perfetto

# ui.perfetto.dev에서 열고:
# 1. 앱 메인 스레드 트랙 찾기
# 2. "binder transaction" 슬라이스 중 긴 것 클릭
# 3. is_oneway: false 인지 확인
# 4. "dest_name: system_server" 와 "code" 번호로 어떤 API인지 역추적
```

---

## ⚡ 성능 임팩트

```
Binder 트랜잭션 비용 측정값 (Pixel 7, Android 14):

  동기 트랜잭션 (양방향):
    작은 Parcel (< 100 bytes):   0.08ms ~ 0.3ms
    중간 Parcel (1KB):           0.2ms  ~ 0.8ms
    큰 Parcel (100KB):           1ms    ~ 5ms

  oneway 트랜잭션 (단방향):
    작은 Parcel (< 100 bytes):   0.04ms ~ 0.1ms
    (응답 대기가 없으므로 약 절반)

16ms 프레임 예산 환산:
  동기 IPC 50회:  4ms ~ 15ms → 프레임 예산의 25~93%
  동기 IPC 100회: 8ms ~ 30ms → 프레임 드롭 확실

권장:
  UI 바인딩 코드에서 Binder 호출 < 5회/프레임
  콜백/이벤트에는 oneway 적극 사용
  호출 결과를 캐싱 (메모리 vs IPC 트레이드오프)
```

---

## 🤔 트레이드오프

**Binder 추적의 강점:**
- 실제 트랜잭션 수와 소요 시간을 정확히 측정
- 동기/비동기 구분으로 메인 스레드 블로킹 원인 특정
- debugfs는 추가 도구 없이 즉시 사용 가능

**한계:**
- debugfs 접근이 제한된 기기(Android 9+ 일부)에서는 Perfetto 필요
- 트랜잭션 코드 번호만 보이고 어떤 API인지 역추적이 필요
- 누적 카운터라서 특정 시간 구간만 분리하려면 스냅샷 2회 찍어야 함

**oneway의 트레이드오프:**
- oneway 사용 시: 메인 스레드 블로킹 없음, 처리량 증가
- 대신: 반환값 없음, 예외 전달 불가, 순서 보장 약함(같은 Binder 객체라면 순서 보장)
- 이벤트/알림 성격의 콜백에 적합, 결과가 필요한 쿼리에는 부적합

---

## 📌 핵심 정리

```
Binder 추적 치트시트

# 전역 통계 (누적)
adb shell cat /sys/kernel/debug/binder/stats

# 진행 중 트랜잭션
adb shell cat /sys/kernel/debug/binder/transactions

# 프로세스별 상세
adb shell cat /sys/kernel/debug/binder/proc/<pid>

# Perfetto로 슬라이스 캡처
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 5s \
  sched binder_driver binder_lock

진단 시나리오:
  메인 스레드 블로킹:
    Perfetto → 메인 스레드 → "binder transaction" 슬라이스
    is_oneway: false + 1ms 이상 → AIDL에 oneway 추가 검토

  과도한 IPC:
    binder/stats의 BC_TRANSACTION 스냅샷 전/후 비교
    스크롤 5초간 100+ 증가 → IPC 횟수 줄이기 (캐싱, 배치)

  스레드 풀 포화:
    binder/proc/<pid>에서 ready threads: 0
    BR_SPAWN_LOOPER 빈번 → 서비스 처리 속도 개선 필요
```

---

## 🤔 생각해볼 문제

**Q1.** `binder/proc/<pid>`에서 `free async space: 0`에 가까운 값이 관찰됐다. 이는 어떤 상황을 의미하며, 어떤 증상으로 이어지고 어떻게 해결하는가?

> 💡 **해설**
> `free async space`는 아직 처리되지 않은 oneway 트랜잭션들이 대기하는 버퍼의 여유 공간이다. 기본 크기는 프로세스당 약 512KB이며, 이게 0에 가까워진다는 건 oneway 트랜잭션이 생성되는 속도가 처리되는 속도보다 빠르다는 뜻이다. 이 상태가 계속되면 새 oneway 트랜잭션 전송 시 `FAILED_TRANSACTION`이 반환된다. 발신자가 예외 처리를 안 했다면 조용히 실패하고, 했다면 `DeadObjectException`이나 `RemoteException`이 발생한다. 해결 방법은 두 가지다. 첫째, 수신 측 처리를 빠르게 만든다 — Binder 스레드 풀에서 무거운 작업을 할 경우 별도 스레드로 넘긴다. 둘째, 발신 측에서 oneway 호출 빈도를 줄인다 — 이벤트를 배치로 묶어 보내거나 debounce를 적용한다. Perfetto에서는 `binder_transaction_alloc_buf` 이벤트의 accumulated size가 빠르게 증가하는 패턴으로 이를 사전에 감지할 수 있다.

**Q2.** AIDL 인터페이스의 모든 메서드에 `oneway`를 붙이면 안 되는 이유와, oneway를 사용할 수 없는 상황의 예시를 들어라.

> 💡 **해설**
> oneway는 발신자가 응답을 기다리지 않고 즉시 반환하기 때문에, 결과값이 필요한 연산에는 사용할 수 없다. AIDL에서 `oneway` 메서드는 반환 타입이 반드시 `void`여야 하며, `out`이나 `inout` 파라미터도 사용할 수 없다. 예시: `String getDeviceId()` — 이 메서드는 결과를 받아야 하므로 oneway 불가. `boolean hasPermission(String permission)` — 권한 확인 결과가 필요하므로 불가. 또한 예외 전달도 안 된다 — 서버 측에서 RuntimeException이 발생해도 클라이언트는 알 수 없다. oneway가 적합한 경우는 "알림"이나 "이벤트 전달"처럼 결과가 필요 없는 단방향 흐름이다: `oneway void onLocationChanged(in Location loc)`, `oneway void onEvent(in Event event)`. 결론적으로 콜백 인터페이스의 메서드는 대부분 oneway로 만들 수 있고, 서비스 인터페이스의 쿼리 메서드는 동기여야 한다.

**Q3.** 두 프로세스가 서로의 Binder 호출 완료를 기다리는 데드락이 발생하는 구체적인 시나리오를 설명하고, 이를 Binder 추적으로 어떻게 발견하는가?

> 💡 **해설**
> 프로세스 A의 스레드가 프로세스 B에 동기 Binder 호출을 보내고 응답을 기다리는 상황에서, 프로세스 B가 그 호출을 처리하면서 다시 프로세스 A에 동기 Binder 호출을 보내는 경우다. A는 B의 응답을 기다리고, B는 A의 응답을 기다리므로 영원히 진행되지 않는다. Binder 드라이버는 이 경우 "transaction nesting"으로 감지해서 자신의 스레드로 돌아오는 Binder 호출은 같은 스레드에서 처리하도록 하는 재진입(reentrance) 메커니즘이 있어 단순한 경우는 자동으로 해결된다. 하지만 다른 스레드가 개입하면 데드락이 발생한다. 추적 방법: `dumpsys activity processes`와 ANR 발생 시 `traces.txt`를 보면 두 스레드가 각각 `Binder:call`과 `Binder:reply` 사이에서 블로킹된 스택 트레이스가 나타난다. Perfetto에서는 두 프로세스의 Binder 슬라이스가 시간적으로 겹치면서 서로 상대방의 완료를 기다리는 패턴을 시각적으로 볼 수 있다. 예방책은 콜백 인터페이스에 oneway를 사용하거나, 콜백을 별도 스레드에서 호출해서 호출 스레드가 Binder 락 없는 상태에서 콜백을 받도록 설계하는 것이다.

---

<div align="center">

**[⬅️ 이전: dumpsys](./01-dumpsys.md)** | **[다음: Perfetto와 systrace ➡️](./03-perfetto-systrace.md)**

</div>
