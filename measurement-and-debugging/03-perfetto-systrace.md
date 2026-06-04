# Perfetto와 systrace — 시각화

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- Perfetto 트레이스를 캡처하는 명령 옵션은 무엇이고 각각 언제 쓰는가?
- ui.perfetto.dev에서 system_server, 앱 메인 스레드, RenderThread를 동시에 보려면 어떻게 하는가?
- "performTraversals"와 "doFrame" 슬라이스는 무엇을 나타내는가?
- PerfettoSQL로 메트릭을 추출하는 기본 패턴은?

---

## 🔍 왜 이게 존재하는가

### 스냅샷을 넘어 시간의 흐름으로

`dumpsys`는 현재 상태의 스냅샷이다. "지금" 어떤 상태인지는 보여주지만, "1초 전부터 지금까지 무슨 일이 일어났는가"는 보여주지 못한다.

jank(프레임 드롭)는 대부분 짧은 순간에 발생한다. 메인 스레드가 18ms 동안 블로킹됐다가 돌아오면 `dumpsys`로는 이미 흔적이 없다. 이를 잡으려면 *시간 흐름을 연속적으로 기록*하는 도구가 필요하다.

Perfetto(구: systrace)는 커널의 ftrace 인프라 위에서 동작하며, 마이크로초 단위로 CPU 스케줄링, I/O, Binder 트랜잭션, 앱 레벨 커스텀 이벤트를 모두 하나의 타임라인에 기록한다. 프레임이 왜 늦었는지, Binder 대기가 얼마나 걸렸는지, VSync 신호에 앱이 얼마나 늦게 반응했는지 — 이것들을 밀리초 단위로 시각화한다.

---

## 😱 흔한 오해

### Before: logcat 타임스탬프로 성능 측정

```
// 이렇게 하면 안 된다
Log.d(TAG, "[START] onDraw called")
// ... 실제 작업
Log.d(TAG, "[END] onDraw done")

문제:
  logcat 자체가 I/O를 유발해 측정값을 오염시킴
  logcat 타임스탬프 해상도가 ms 단위 (Perfetto는 μs)
  다른 스레드의 이벤트와 교차 비교 불가
  VSync와의 타이밍 관계를 볼 수 없음
```

### Before: CPU 프로파일러만 사용

```
Android Studio CPU Profiler의 한계:
  앱 프로세스 내부만 보임
  system_server의 동작은 보이지 않음
  Binder 대기 시간이 "그냥 대기"로만 보임
  Choreographer/VSync와 연결 안 됨
  → "어디서 시간 소비하는지"는 보이지만
    "왜 시스템이 느린지"는 보이지 않음
```

---

## ✨ 올바른 접근

### Perfetto 캡처 기본 명령

```bash
# 기본 캡처 (10초, 앱 + 시스템 이벤트)
adb shell perfetto \
  -o /data/misc/perfetto-traces/trace \
  -t 10s \
  sched freq idle am wm gfx view input

# 트레이스 파일 pull
adb pull /data/misc/perfetto-traces/trace ./my_trace.perfetto

# ui.perfetto.dev에서 파일 열기
```

주요 데이터 소스:

| 소스 | 기록하는 내용 |
|------|--------------|
| `sched` | CPU 스케줄러 — 어떤 스레드가 언제 실행됐는지 |
| `freq` | CPU 주파수 변화 |
| `idle` | CPU idle 상태 |
| `am` | ActivityManager 이벤트 (액티비티 시작/종료) |
| `wm` | WindowManager 이벤트 |
| `gfx` | GPU 렌더링 파이프라인 |
| `view` | View 시스템 — measure/layout/draw |
| `input` | 입력 이벤트 디스패치 |
| `binder_driver` | Binder 트랜잭션 |

---

## 🔬 내부 동작 원리

### 캡처 설정 파일 사용 (더 세밀한 제어)

```bash
# 설정 파일 작성
cat > /tmp/perfetto_config.pbtxt << 'EOF'
buffers: {
  size_kb: 65536
  fill_policy: RING_BUFFER
}

duration_ms: 10000

data_sources: {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "sched/sched_wakeup"
      ftrace_events: "sched/sched_waking"
      ftrace_events: "power/cpu_frequency"
      ftrace_events: "power/cpu_idle"
      ftrace_events: "binder/binder_transaction"
      ftrace_events: "binder/binder_transaction_received"
      ftrace_events: "binder/binder_lock"
      ftrace_events: "binder/binder_locked"
      ftrace_events: "binder/binder_unlock"
      atrace_categories: "am"
      atrace_categories: "wm"
      atrace_categories: "gfx"
      atrace_categories: "view"
      atrace_categories: "input"
      atrace_categories: "sched"
      atrace_apps: "com.example.myapp"
    }
  }
}

data_sources: {
  config {
    name: "android.surfaceflinger.frametimeline"
  }
}

data_sources: {
  config {
    name: "android.gpu.memory"
  }
}
EOF

# 기기에 전송 후 캡처
adb push /tmp/perfetto_config.pbtxt /data/local/tmp/
adb shell perfetto \
  --txt \
  -c /data/local/tmp/perfetto_config.pbtxt \
  -o /data/misc/perfetto-traces/trace.perfetto

adb pull /data/misc/perfetto-traces/trace.perfetto .
```

---

### ui.perfetto.dev에서 트레이스 분석

트레이스 파일을 ui.perfetto.dev에 드래그하면 타임라인이 열린다.

**핵심 트랙 찾기:**

```
왼쪽 트랙 목록에서 찾아야 할 것들:

1. "system_server" 프로세스
   → ActivityManagerService, WindowManagerService의 이벤트들
   → "activityStart", "bindService", "broadcastReceive" 슬라이스

2. 앱 메인 스레드 (프로세스명 = 패키지명)
   → "main" 스레드
   → "Choreographer#doFrame", "performTraversals", "draw" 슬라이스
   → Binder 트랜잭션 슬라이스

3. "RenderThread" (앱 프로세스 안에서)
   → "DrawFrame", "flush commands", "syncFrameState" 슬라이스
   → GPU에 명령 전송 완료 시점

4. "SurfaceFlinger" 프로세스
   → "postComposition", "onMessageReceived" 슬라이스
   → 실제 화면에 합성되는 시점

5. "Choreographer" 트랙
   → VSync 신호와 doFrame 호출 타이밍
```

---

### 핵심 슬라이스 읽기

**doFrame 슬라이스:**

```
Choreographer#doFrame
├── input  (입력 이벤트 처리)
├── animation  (애니메이터 업데이트)
├── traversal  (performTraversals 전체)
│   ├── measure  (뷰 크기 계산)
│   ├── layout   (뷰 위치 계산)
│   └── draw     (Canvas에 그리기 명령 기록)
└── [commit → RenderThread로 넘김]

doFrame 전체가 16ms 이내여야 60fps
doFrame이 16ms를 넘으면 그 프레임은 드롭
```

**performTraversals 슬라이스:**

```
performTraversals
├── relayoutWindow (WMS에 Binder 호출)
│   duration: 1.2ms → Binder 대기
├── measure (ViewGroup.measure 반복)
│   duration: 3.4ms
├── layout (ViewGroup.layout 반복)
│   duration: 1.1ms
└── draw (ViewGroup.draw → DisplayList 기록)
    duration: 4.2ms

총합: 9.9ms → 괜찮음
하지만 relayoutWindow가 4ms 이상이면 WMS 이슈
```

**activityStart 슬라이스 (system_server):**

```
system_server 트랙에서:
"activityStart"
├── "startActivity" (AMS 처리 시작)
├── "startProcessLocked" (새 프로세스 필요시)
│   └── "Process.start" (Zygote fork 요청)
└── "scheduleLaunchActivity" (앱 프로세스에 Binder 전달)

이 슬라이스와 앱 메인 스레드의
"performLaunch" 슬라이스 사이 간격 = Binder 전달 지연
```

---

### 슬라이스 비교: Before vs After

**Before (jank 있는 경우):**

```
타임라인 모습 (글로 묘사):
  VSync 신호 --|--|--|--|--|--|
  doFrame      [===32ms===]    [===34ms===]
                         ← 프레임 드롭
  Binder wait           [=====18ms=====]
  (performTraversals 안에서 동기 IPC 대기)

특징:
  doFrame 하나가 32ms (2프레임 분량)
  "binder transaction" 슬라이스가 doFrame 안에서 18ms 차지
  다음 VSync가 왔는데도 이전 doFrame이 아직 실행 중
```

**After (최적화 후):**

```
타임라인 모습:
  VSync 신호 --|--|--|--|--|--|
  doFrame      [=9ms=][=8ms=][=10ms=]
  (각 doFrame이 16ms 이내)
  Binder wait  [0.3ms][0.2ms]
  (oneway로 변경 또는 캐싱 적용)

특징:
  doFrame이 10ms 이내
  Binder 대기가 0.3ms 수준으로 줄어듦
```

---

### PerfettoSQL로 메트릭 추출

ui.perfetto.dev 상단의 "SQL" 아이콘을 클릭하면 SQL 창이 열린다.

```sql
-- 1. 앱의 doFrame 시간 목록
SELECT
  s.name,
  s.ts / 1e6 AS start_ms,
  s.dur / 1e6 AS dur_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread t ON tt.utid = t.utid
JOIN process p ON t.upid = p.upid
WHERE p.name = 'com.example.myapp'
  AND t.name = 'main'
  AND s.name LIKE '%doFrame%'
ORDER BY s.ts;
```

```sql
-- 2. 16ms를 넘은 doFrame 찾기 (jank 프레임)
SELECT
  s.ts / 1e6 AS start_ms,
  s.dur / 1e6 AS dur_ms,
  s.dur / 1e6 - 16 AS over_budget_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread t ON tt.utid = t.utid
JOIN process p ON t.upid = p.upid
WHERE p.name = 'com.example.myapp'
  AND t.name = 'main'
  AND s.name LIKE '%doFrame%'
  AND s.dur > 16000000  -- 16ms 초과
ORDER BY s.dur DESC;
```

```sql
-- 3. 메인 스레드에서 가장 오래 걸린 슬라이스 TOP 10
SELECT
  s.name,
  COUNT(*) AS count,
  AVG(s.dur) / 1e6 AS avg_ms,
  MAX(s.dur) / 1e6 AS max_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread t ON tt.utid = t.utid
JOIN process p ON t.upid = p.upid
WHERE p.name = 'com.example.myapp'
  AND t.name = 'main'
GROUP BY s.name
ORDER BY MAX(s.dur) DESC
LIMIT 10;
```

```sql
-- 4. 액티비티 시작 시간 측정 (system_server 기준)
SELECT
  s.name,
  s.ts / 1e6 AS start_ms,
  s.dur / 1e6 AS dur_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread t ON tt.utid = t.utid
JOIN process p ON t.upid = p.upid
WHERE p.name = 'system_server'
  AND (s.name LIKE '%activityStart%' OR s.name LIKE '%startActivity%')
ORDER BY s.ts;
```

---

### 앱에서 커스텀 트레이스 이벤트 추가

```kotlin
// 자신의 코드에 Perfetto 슬라이스 추가
import android.os.Trace

class MyAdapter : RecyclerView.Adapter<ViewHolder>() {
    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        Trace.beginSection("onBindViewHolder #$position")
        try {
            // 실제 바인딩 작업
            holder.bind(data[position])
        } finally {
            Trace.endSection()
        }
    }
}

// Perfetto 트레이스에서 "onBindViewHolder #0" 슬라이스로 보임
// doFrame 안에 얼마나 오래 있는지 확인 가능
```

```kotlin
// 더 세밀한 카운터 추가
class MyViewModel : ViewModel() {
    private var bindCount = 0
    
    fun onBind() {
        bindCount++
        Trace.setCounter("bind_count", bindCount.toLong())
        // Perfetto에서 숫자 카운터 트랙으로 보임
    }
}
```

---

## 💻 실험으로 확인하기

### 시나리오: RecyclerView 스크롤 jank 분석

```bash
# 1. 앱을 열고 RecyclerView 화면으로 이동

# 2. 트레이스 시작
adb shell perfetto \
  -o /data/misc/perfetto-traces/scroll_trace \
  -t 8s \
  sched freq idle gfx view am wm binder_driver

# 3. 앱에서 RecyclerView를 빠르게 스크롤 (5초간)

# 4. 트레이스 종료 대기 후 pull
adb pull /data/misc/perfetto-traces/scroll_trace ./scroll_trace.perfetto

# 5. ui.perfetto.dev에서 분석:
#    - 앱 메인 스레드에서 doFrame > 16ms인 것 찾기
#    - doFrame 안에서 무엇이 긴지 펼쳐보기
#    - "binder transaction" 슬라이스가 doFrame의 몇 %인지 확인
```

### 시나리오: 콜드 스타트 분석

```bash
# 1. 앱 강제 종료
adb shell am force-stop com.example.myapp

# 2. 트레이스 시작
adb shell perfetto \
  -o /data/misc/perfetto-traces/cold_start \
  -t 8s \
  sched freq idle am wm gfx view

# 3. 즉시 앱 실행
adb shell am start -n com.example.myapp/.MainActivity

# 4. 트레이스 pull 및 분석
adb pull /data/misc/perfetto-traces/cold_start ./cold_start.perfetto

# 5. system_server 트랙에서:
#    "activityStart" 슬라이스 시작 → 앱 메인 스레드의 "draw" 완료 시점
#    이 구간 = 콜드 스타트 시간 (TTID: Time To Initial Display)
```

---

## ⚡ 성능 임팩트

```
Perfetto 캡처 자체의 오버헤드:

  ftrace 이벤트 기록:  < 1% CPU 오버헤드 (커널 레벨 최적화)
  atrace (사용자 공간): ~0.5% CPU 오버헤드
  버퍼 크기 32MB일 때: 약 30초 분량 기록 가능 (이벤트 빈도에 따라 다름)

  Trace.beginSection/endSection 비용:
    네이티브 코드 경로 ~100ns
    Java에서 호출 시 ~500ns
    → 16ms 예산에서 무시 가능한 수준

  측정 주의:
    Perfetto 실행 중인 기기가 조금 더 따뜻해질 수 있음 (thermal throttling)
    배터리 절약 모드에서는 CPU 주파수가 낮아 트레이스와 일반 상황이 다를 수 있음
    → 실제 사용 조건과 동일한 환경에서 캡처
```

---

## 🤔 트레이드오프

**Perfetto의 강점:**
- 커널 레벨에서 마이크로초 단위 기록 — 가장 정확한 시간 측정
- 여러 프로세스(system_server, 앱, SurfaceFlinger)를 하나의 타임라인에서 비교
- PerfettoSQL로 대용량 트레이스를 자동화 분석 가능
- systrace에 비해 훨씬 적은 오버헤드, 더 긴 기록 가능

**한계:**
- 트레이스 파일이 크다 (10초 캡처 = 수십 MB)
- 분석 러닝 커브 — 트랙 레이아웃과 슬라이스 계층 이해 필요
- 실시간 분석 불가 — 캡처 후 별도 분석 과정

**systrace vs Perfetto:**
- systrace는 Python 스크립트 기반의 구버전 도구
- Android 10+에서는 Perfetto가 공식 권장 도구
- systrace로 캡처한 HTML 파일도 ui.perfetto.dev에서 열 수 있음
- 새로운 프로젝트라면 처음부터 Perfetto 사용 권장

---

## 📌 핵심 정리

```
Perfetto 핵심 명령

# 기본 캡처
adb shell perfetto -o /data/misc/perfetto-traces/trace \
  -t 10s sched freq idle am wm gfx view input binder_driver

# Pull 및 열기
adb pull /data/misc/perfetto-traces/trace .
# → ui.perfetto.dev 에서 열기

주요 트랙
  system_server: activityStart, bindService, broadcastReceive
  앱 main: Choreographer#doFrame, performTraversals, draw
  RenderThread: DrawFrame, flush commands
  SurfaceFlinger: postComposition

슬라이스 계층 (doFrame 안)
  doFrame → input → animation → traversal
         → measure → layout → draw

jank 진단 SQL
  doFrame > 16ms인 것 → dur > 16000000 필터
  평균/최대 슬라이스 시간 → GROUP BY s.name

커스텀 이벤트 추가
  Trace.beginSection("이름") / Trace.endSection()
  → 자신의 코드 범위를 슬라이스로 확인
```

---

## 🤔 생각해볼 문제

**Q1.** Perfetto 트레이스에서 `doFrame` 슬라이스 기간이 14ms로 16ms 이내인데도 사용자가 jank를 느낀다고 한다. 어떤 다른 트랙을 확인해야 하며, 가능한 원인은?

> 💡 **해설**
> doFrame 자체가 16ms 이내여도 실제 화면에 픽셀이 나타나는 시간(Presentation Time)은 더 걸릴 수 있다. 첫 번째로 RenderThread 트랙을 확인한다. doFrame이 끝나면 DisplayList가 RenderThread로 넘어가고, RenderThread가 GPU에 드로우 콜을 전송한 뒤 SurfaceFlinger가 합성해야 화면에 나온다. RenderThread의 "DrawFrame" 슬라이스가 길거나, GPU가 바빠서 완료를 기다리는 시간이 길면 실제 픽셀 출력은 다음 VSync로 밀린다. 두 번째로 SurfaceFlinger 트랙에서 "onMessageReceived"와 "postComposition" 슬라이스를 본다. SurfaceFlinger가 여러 레이어를 합성하는 데 시간이 걸리거나, Thermal throttling으로 GPU 주파수가 낮아진 경우 합성 단계에서 지연이 생긴다. 세 번째로 "FrameTimeline" 트랙을 보면 "Expected" vs "Actual" 프레임 완료 시간의 차이가 시각적으로 나타난다. doFrame이 빨라도 합성 파이프라인 전체가 느리다면 사용자는 여전히 jank를 느낀다.

**Q2.** `Trace.beginSection()`을 production 빌드에도 남겨두는 게 적절한가? 빌드 타입에 따라 어떻게 처리하는 게 좋은가?

> 💡 **해설**
> `Trace.beginSection()`은 약 500ns 수준의 매우 낮은 오버헤드를 가진다. 하지만 Perfetto가 활성화되지 않은 상태에서는 드라이버 레벨에서 무시되므로 추가 비용이 거의 없다. 따라서 performance-critical한 경로가 아니라면 production에 남겨도 괜찮다. 다만 세밀한 제어를 원한다면 BuildConfig를 활용한다: `if (BuildConfig.DEBUG) Trace.beginSection("expensive_debug_trace")`. 또는 릴리즈 빌드에서 ProGuard/R8으로 Trace 호출을 제거할 수 있다. 중요한 성능 지표(콜드 스타트, 첫 프레임)는 production에 남겨서 실사용 환경에서도 측정 가능하게 하는 것이 좋다. Google도 AOSP의 production 코드에 `Trace.beginSection()`을 광범위하게 사용한다 — ActivityThread, Choreographer 등에서 볼 수 있다.

**Q3.** PerfettoSQL에서 특정 사용자 인터랙션(예: 버튼 탭)부터 화면 갱신 완료까지의 end-to-end 지연을 측정하려면 어떻게 접근하는가?

> 💡 **해설**
> end-to-end 측정은 두 지점 사이의 타임스탬프 차이를 구하는 방식으로 접근한다. 시작점은 `input` 데이터 소스의 터치 이벤트 슬라이스이고, 종료점은 앱 main 스레드의 마지막 `draw` 슬라이스 또는 RenderThread의 `DrawFrame` 완료 시점이다. SQL 패턴: `input` 테이블(또는 슬라이스 name이 "deliverInputEvent"인 것)에서 터치 이벤트 ts를 구하고, 그 직후 발생한 가장 가까운 `doFrame` 슬라이스의 종료 ts를 구해서 차이를 계산한다. 더 정확하게는 앱 코드에 `Trace.beginSection("user_action_start")`와 `Trace.endSection()`을 추가해서 PerfettoSQL에서 특정 이름의 슬라이스로 경계를 명확히 정의하는 방식이 권장된다. 터치 이벤트 ts와 앱의 커스텀 슬라이스 사이 간격이 "input dispatch 지연"이고, 앱 커스텀 슬라이스 안의 doFrame 종료까지가 "앱 처리 시간"이다. 이 둘을 합한 값이 사용자가 느끼는 실제 응답 지연(Interaction Latency)이다.

---

<div align="center">

**[⬅️ 이전: Binder 추적](./02-binder-tracing.md)** | **[다음: ANR 분석 ➡️](./04-anr-analysis.md)**

</div>
