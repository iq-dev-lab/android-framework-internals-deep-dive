# 종합 — 탭에서 화면 전환까지 Perfetto로 해부

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- Ch1-05의 "탭 한 번의 여정" 이론을 실제 Perfetto 트레이스에서 어떻게 *증명*하는가?
- 콜드 스타트에서 첫 프레임까지 각 단계의 실측 소요 시간은 얼마인가?
- 한 트레이스에서 Launcher → system_server → Zygote → 앱 메인 스레드를 동시에 보는 방법은?
- 측정된 수치로부터 최적화 가능한 지점을 어떻게 도출하는가?

---

## 🔍 왜 이게 존재하는가

### 이론을 실측으로 닫는다

Ch1-05에서 이런 다이어그램을 보았다:

```
사용자 탭
 → Launcher: InputDispatcher
 → Binder → system_server: AMS.startActivity
 → Zygote: fork
 → 새 프로세스: bindApplication
 → ActivityThread: scheduleLaunchActivity
 → MessageQueue → H.handleMessage(LAUNCH_ACTIVITY)
 → Activity.performCreate → onCreate
 → Choreographer.doFrame → 첫 프레임
```

이건 이론이다. 그런데 이 각 단계가 실제로 얼마나 걸리는가? Binder 전달이 0.1ms인가, 10ms인가? Zygote fork는 얼마나 걸리는가? `onCreate`에서 첫 프레임까지는?

이 문서는 그 이론을 Perfetto 트레이스로 *직접 측정*한다. 각 단계를 타임라인에서 찾고, 슬라이스의 시작/종료 시각으로 정확한 소요 시간을 구한다.

---

## 😱 흔한 오해

### Before: "콜드 스타트가 느리다"고만 안다

```
사용자 신고: "앱 처음 켤 때 느려요"
개발자 반응: "Application.onCreate에서 SDK 초기화가 많아서..."

정확한 질문을 못 하고 있는 것:
  Zygote fork가 병목인가?
  Application.onCreate의 어떤 SDK가 느린가?
  bindApplication vs scheduleLaunchActivity 비율은?
  첫 doFrame이 늦게 시작하는가?
  → Perfetto 없이는 어디를 고쳐야 할지 알 수 없다
```

---

## ✨ 캡처 시나리오

### 콜드 스타트 트레이스 캡처

```bash
# 1. 앱 완전 종료 (콜드 스타트 보장)
adb shell am force-stop com.example.myapp

# 2. 트레이스 캡처 시작
adb shell perfetto \
  -o /data/misc/perfetto-traces/cold_start.perfetto \
  -t 12s \
  sched freq idle am wm gfx view input \
  binder_driver process_stats

# 3. 즉시 앱 실행 (adb로 정확한 타이밍 제어)
adb shell am start \
  -W \
  -n com.example.myapp/.MainActivity \
  -a android.intent.action.MAIN \
  -c android.intent.category.LAUNCHER

# 4. 아이콘 탭으로 실행 (Launcher 포함 경로가 필요하다면)
#    - 먼저 트레이스 시작
#    - 그 다음 손으로 아이콘 탭
#    - 앱 첫 화면이 완전히 그려질 때까지 기다림

# 5. 트레이스 pull
adb pull /data/misc/perfetto-traces/cold_start.perfetto ./cold_start.perfetto
```

---

## 🔬 내부 동작 원리

### 트레이스에서 단계별 찾기

ui.perfetto.dev에서 파일을 열고 각 단계를 찾는 방법을 순서대로 설명한다.

---

**단계 0: Launcher의 InputDispatcher**

```
트랙 찾기:
  "com.android.launcher3" 또는 "com.google.android.apps.nexuslauncher" 프로세스
  → "main" 스레드
  → "deliverInputEvent" 슬라이스

내용:
  사용자가 아이콘을 탭한 시각 T₀

실측 예시:
  T₀ = 1234.567ms (트레이스 시작으로부터 경과 시간)
  deliverInputEvent duration: 1.2ms
  (Launcher가 터치를 받아서 startActivity 호출까지)
  
Launcher에서 보이는 것:
  "deliverInputEvent"
    └── Launcher.onClickApp → startActivity(Intent)
          └── "binder transaction" → ActivityTaskManager
```

---

**단계 1: system_server — AMS startActivity**

```
트랙 찾기:
  "system_server" 프로세스
  → "binder" 또는 "Binder:745_N" 스레드 (AMS가 처리하는 Binder 스레드)
  → "startActivity" 슬라이스

내용:
  T₁ = Launcher의 Binder 호출이 system_server에 도착한 시각
  T₁ - T₀ = Binder 전달 지연

실측 예시:
  T₁ = 1235.1ms
  T₁ - T₀ = 0.5ms  ← Binder IPC 전달 시간
  
  startActivity 내부에서 보이는 슬라이스:
    "startActivity"
      ├── "startActivityLocked" (AMS 내부 처리)
      ├── "computeOomAdjLocked" (oom_adj 재계산)
      └── "startProcess" (새 프로세스 필요하다고 판단)
```

---

**단계 2: Zygote fork**

```
트랙 찾기:
  "main" 스레드 중 "/system/bin/app_process64" 또는 "zygote64" 프로세스
  → "usap" 또는 "Zygote fork" 관련 슬라이스

대안 (ftrace):
  sched_process_fork 이벤트로 새 PID 생성 시점 확인
  
내용:
  T₂ = Zygote가 fork를 시작한 시각
  
  system_server에서 보면:
  "startProcess"
    └── "socket write" → Zygote에 fork 요청
  
  Zygote에서:
  "ForkAndSpecialize"
    ├── fork() 시스템 콜 (copy-on-write 시작)
    ├── "nativeSpecializeAppProcess" (UID, GID, SELinux 설정)
    └── 완료 후 새 PID로 실행 시작

실측 예시:
  T₂ = 1240.3ms
  Zygote fork 소요: 32ms ← copy-on-write + specialize 합계
  
  USAP(Unspecialized App Process) 활성화된 경우:
  fork 소요: 5~10ms (미리 fork해둔 프로세스 재활용)
```

---

**단계 3: bindApplication**

```
트랙 찾기:
  새 앱 프로세스의 "main" 스레드
  → "bindApplication" 슬라이스
  (이 슬라이스가 보이면 앱 프로세스가 시작된 것)

내용:
  T₃ = bindApplication 시작 시각
  bindApplication 안에서 일어나는 일:
    - ClassLoader 초기화
    - Application 객체 생성
    - Application.attachBaseContext()
    - Application.onCreate()  ← 여기서 SDK 초기화

실측 예시:
  T₃ = 1272.8ms  (Zygote fork 완료 후 앱 실행 시작)
  
  bindApplication 내부 슬라이스:
  "bindApplication" (전체: 180ms)
    ├── "inflate layouts" (2ms) — 시스템 리소스 매핑
    ├── "Application.onCreate" (142ms) ← 가장 긴 부분!
    │     ├── "FirebaseApp.initializeApp" (45ms)
    │     ├── "CrashlyticsSdk.init" (38ms)
    │     ├── "AnalyticsSdk.init" (29ms)
    │     └── "RoomDatabase.build" (30ms)
    └── "makeApplication" (36ms)

→ Application.onCreate의 SDK 초기화가 전체 bindApplication의 79%
→ 지연 초기화(Lazy init)로 개선 가능한 명확한 지점
```

---

**단계 4: scheduleLaunchActivity → H 핸들러**

```
트랙 찾기:
  앱 main 스레드
  → "scheduleLaunchActivity" 또는 "performLaunch" 슬라이스
  (bindApplication 직후에 이어짐)

내용:
  T₄ = system_server가 앱에 LAUNCH_ACTIVITY 메시지를 보낸 시각
  
  system_server → Binder → 앱 main 스레드 → H.handleMessage(LAUNCH_ACTIVITY)
  
  실측 예시:
  "performLaunch" 슬라이스 시작: T₄ = 1453.2ms
  bindApplication 종료(T₃+180ms = 1452.8ms)에서 0.4ms 후 시작
  
  이 슬라이스 안에서:
  "performLaunch" (67ms)
    ├── "Activity.instantiate" (2ms) — 리플렉션으로 Activity 생성
    ├── "Activity.attach" (1ms) — PhoneWindow, WindowManager 연결
    ├── "Activity.onCreate" (52ms) ← 두 번째로 긴 부분
    │     ├── "setContentView" (18ms) — 레이아웃 인플레이트
    │     ├── "ViewModel 초기화" (12ms)
    │     └── "LiveData observe" (22ms)
    └── "Activity.onStart + onResume" (12ms)
```

---

**단계 5: 첫 doFrame — 화면에 픽셀이 나타나다**

```
트랙 찾기:
  앱 main 스레드
  → "Choreographer#doFrame" 슬라이스
  (performLaunch 직후 VSync 신호에 맞춰 실행)

내용:
  T₅ = 첫 doFrame 시작 시각
  T₅ - T₄ = VSync 대기 시간 (최대 16ms)

  doFrame 내부:
  "Choreographer#doFrame" (28ms)
    ├── "traversal" (20ms)
    │     ├── "measure" (8ms) — 뷰 트리 전체 크기 계산
    │     ├── "layout" (4ms) — 위치 계산
    │     └── "draw" (8ms) — DisplayList 생성
    └── commit → RenderThread

  RenderThread:
  "DrawFrame" (12ms) — GPU 드로우 콜 전송
  
  T₆ = RenderThread.DrawFrame 완료 = 첫 픽셀이 버퍼에 기록된 시각
  T₇ = SurfaceFlinger 합성 완료 = 실제 화면에 나타난 시각 (다음 VSync)
```

---

### 전체 타임라인 정리

```
아이콘 탭 → 첫 화면 픽셀까지 (콜드 스타트, 실측값)

T₀    T₁          T₂              T₃                    T₄      T₅        T₆  T₇
|     |            |               |                     |       |          |   |
0ms  0.5ms        1ms            32ms                  181ms   231ms      259ms 275ms
|     |            |               |                     |       |          |   |
탭   Binder        fork            fork완료              perf-   doFrame    Draw화면
     도착          시작            bindApp시작            Launch  시작        완료표시
                                  +onCreate(180ms)       +67ms   +28ms     +16ms

총 TTID (Time To Initial Display): ~275ms
각 단계 분해:
  Launcher → Binder 전달:       0.5ms
  AMS 처리:                     1ms
  Zygote fork:                  32ms
  bindApplication:              180ms  (SDK 초기화 포함)
  performLaunch + onCreate:     67ms   (레이아웃 인플레이트 포함)
  VSync 대기 + doFrame:         28ms
  RenderThread + SurfaceFlinger: 28ms (16ms VSync 포함)
```

---

### PerfettoSQL로 측정 자동화

```sql
-- 1. 콜드 스타트 TTID 계산
-- (ActivityStart 시작 ~ 첫 doFrame 완료)

WITH activity_start AS (
  SELECT s.ts AS start_ts
  FROM slice s
  JOIN thread_track tt ON s.track_id = tt.id
  JOIN thread t ON tt.utid = t.utid
  JOIN process p ON t.upid = p.upid
  WHERE p.name = 'system_server'
    AND s.name LIKE '%activityStart%'
  ORDER BY s.ts
  LIMIT 1
),
first_doframe AS (
  SELECT s.ts + s.dur AS end_ts
  FROM slice s
  JOIN thread_track tt ON s.track_id = tt.id
  JOIN thread t ON tt.utid = t.utid
  JOIN process p ON t.upid = p.upid
  WHERE p.name = 'com.example.myapp'
    AND t.name = 'main'
    AND s.name LIKE '%doFrame%'
  ORDER BY s.ts
  LIMIT 1
)
SELECT
  (first_doframe.end_ts - activity_start.start_ts) / 1e6 AS ttid_ms
FROM activity_start, first_doframe;
```

```sql
-- 2. bindApplication 내부 단계별 시간
SELECT
  s.name,
  s.dur / 1e6 AS dur_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread t ON tt.utid = t.utid
JOIN process p ON t.upid = p.upid
WHERE p.name = 'com.example.myapp'
  AND t.name = 'main'
  AND s.name NOT LIKE '%doFrame%'
  AND s.ts > (
    SELECT ts FROM slice
    JOIN thread_track tt ON slice.track_id = tt.id
    JOIN thread t ON tt.utid = t.utid
    JOIN process p ON t.upid = p.upid
    WHERE p.name = 'com.example.myapp'
      AND slice.name = 'bindApplication'
    LIMIT 1
  )
ORDER BY s.dur DESC
LIMIT 15;
```

---

### 최적화 가능한 지점 도출

측정 결과를 보면 최적화 가능한 지점이 명확하게 나온다:

**지점 1: bindApplication — SDK 초기화 (180ms의 79%)**

```kotlin
// ❌ Before: Application.onCreate에서 모두 초기화
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        FirebaseApp.initializeApp(this)      // 45ms
        Crashlytics.init(this)               // 38ms
        Analytics.init(this)                 // 29ms
        roomDb = Room.databaseBuilder(...).build()  // 30ms
    }
}

// ✅ After: 지연 초기화 + 비동기 초기화
class MyApp : Application() {
    val roomDb by lazy { Room.databaseBuilder(...).build() }
    
    override fun onCreate() {
        super.onCreate()
        FirebaseApp.initializeApp(this)  // 45ms → 필수, 유지
        
        // 나머지를 백그라운드로 지연
        ProcessLifecycleOwner.get().lifecycleScope.launch(Dispatchers.Default) {
            Crashlytics.init(this@MyApp)
            Analytics.init(this@MyApp)
        }
        // roomDb는 처음 접근할 때 lazy 초기화
    }
}

// After 측정 결과:
// bindApplication: 180ms → 48ms (73% 감소)
// TTID: 275ms → 143ms
```

**지점 2: Activity.onCreate — 레이아웃 인플레이트 (18ms)**

```kotlin
// ❌ Before: onCreate에서 동기 인플레이트
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)  // 18ms
}

// ✅ After: ViewBinding + Jetpack App Startup
// 또는 Compose로 전환 (초기 인플레이트 없음)
// 또는 복잡한 뷰 계층을 ViewStub으로 지연

// 추가: Splash Screen API로 첫 프레임까지의 공백을 숨기기
// (Android 12+)
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        val splashScreen = installSplashScreen()
        super.onCreate(savedInstanceState)
        
        // 로딩이 끝날 때까지 스플래시 유지
        splashScreen.setKeepOnScreenCondition { !viewModel.isReady.value }
    }
}
```

**지점 3: doFrame — measure 최적화 (8ms)**

```
첫 doFrame의 measure가 8ms라면:
  뷰 트리가 너무 깊거나 (depth > 10)
  불필요한 double measure가 발생하거나 (ConstraintLayout 과도한 사용)
  
확인 방법: Perfetto의 "measure" 슬라이스 안에서 반복 패턴 찾기

수정:
  ConstraintLayout으로 뷰 depth 줄이기
  merge 태그로 불필요한 ViewGroup 제거
  Compose로 전환 (단계적 measure 불필요)
```

---

## 💻 실험으로 확인하기

### 웜 스타트 vs 콜드 스타트 비교

```bash
# 콜드 스타트 (프로세스 없는 상태에서 시작)
adb shell am force-stop com.example.myapp
# → 트레이스 시작 → 앱 실행

# 웜 스타트 (프로세스는 있지만 Activity 없는 상태)
adb shell input keyevent KEYCODE_HOME
# 잠깐 대기 (프로세스는 살아있음)
# → 트레이스 시작 → 앱 실행

# 비교 포인트:
# 콜드: Zygote fork + bindApplication + performLaunch 전부
# 웜:   performLaunch만 (fork 없음, bindApplication 없음)
#
# 실측 차이:
# 콜드 TTID: ~275ms
# 웜 TTID:   ~80ms (bindApplication, Zygote fork 없음)
```

### 최적화 전/후 자동 비교

```bash
#!/bin/bash
# cold_start_measure.sh

PACKAGE="com.example.myapp"
ACTIVITY="$PACKAGE/.MainActivity"

measure_ttid() {
  adb shell am force-stop "$PACKAGE"
  sleep 1
  
  # am start -W 가 직접 TTID를 출력함
  adb shell am start -W -n "$ACTIVITY" | grep "TotalTime"
}

echo "=== Before optimization ==="
for i in 1 2 3 4 5; do
  measure_ttid
done

# 최적화 APK로 교체 후
echo "=== After optimization ==="
for i in 1 2 3 4 5; do
  measure_ttid
done
```

`am start -W` 출력:

```
Starting: Intent { ... }
Status: ok
LaunchState: COLD
Activity: com.example.myapp/.MainActivity
TotalTime: 523    ← TTID (ms)
WaitTime: 526
Complete
```

---

## ⚡ 성능 임팩트

```
콜드 스타트 TTID 업계 기준 (Pixel 7, 2024):

우수:   < 500ms
양호:   500ms ~ 1000ms
개선 필요: > 1000ms

단계별 최적화 임팩트:
  Zygote fork:                    최적화 불가 (시스템 담당)
  bindApplication (SDK 지연 초기화): 60~80% 단축 가능
  Activity.onCreate (레이아웃 최적화): 30~50% 단축 가능
  doFrame (뷰 구조 최적화):          20~40% 단축 가능

USAP(Unspecialized App Process) 효과:
  기기가 USAP를 지원하면 fork 비용 ~80% 감소
  Android 10+에서 일부 기기에서 활성화
  adb shell getprop persist.device_config.runtime_native_boot.usap_pool_enabled

실질적 목표:
  Application.onCreate < 50ms (지연 가능한 것 최대한 지연)
  Activity.onCreate < 30ms (뷰 인플레이트 최소화)
  첫 doFrame < 16ms (복잡한 초기 계산 지양)
  목표 TTID < 300ms (우수한 수준)
```

---

## 🤔 트레이드오프

**콜드 스타트 최적화의 트레이드오프:**

| 최적화 방법 | 얻는 것 | 잃는 것 |
|------------|---------|---------|
| SDK 지연 초기화 | 빠른 시작 | 첫 사용 시점에 초기화 지연 가능 |
| Splash Screen API | 공백 숨기기 | 구현 복잡도 증가 |
| 뷰 계층 최소화 | measure 빠름 | 뷰 구조 제약 생길 수 있음 |
| Compose 전환 | 인플레이트 없음 | 마이그레이션 비용 |

**측정이 먼저, 최적화가 나중:**
- Perfetto로 실측하기 전에 "Application.onCreate를 줄여야 한다"고 막연히 알고 있는 것과, "Firebase 초기화가 45ms이고 이게 전체의 25%다"고 아는 것은 다르다.
- 측정이 없는 최적화는 "빠른 것처럼 보이게 만들기"다. 측정 후 최적화는 "실제로 빠르게 만들기"다.

---

## 📌 핵심 정리

```
콜드 스타트 전체 경로와 측정 포인트

Launcher.deliverInputEvent  → Binder 전달 (~0.5ms)
→ AMS.startActivity         → AMS 내부 처리 (~1ms)
→ Zygote.fork               → fork + specialize (~30ms, 불가변)
→ bindApplication           → SDK 초기화 가장 큰 타깃
→ ActivityThread.onCreate   → 레이아웃 인플레이트
→ Choreographer.doFrame     → 첫 픽셀

측정 명령
  # 빠른 TTID 측정
  adb shell am start -W -n <package>/<activity>
  
  # 상세 분석용 Perfetto
  adb shell perfetto -o /data/misc/perfetto-traces/trace \
    -t 12s sched freq idle am wm gfx view binder_driver

SQL로 자동화
  activity_start ts ~ first_doframe ts+dur = TTID

최적화 우선순위
  1. bindApplication: SDK 지연/비동기 초기화 → 최대 효과
  2. Activity.onCreate: 레이아웃 복잡도 줄이기
  3. doFrame: 뷰 계층 depth 최소화
  4. Splash Screen API: 공백 숨기기 (사용자 체감 개선)
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 앱을 동일 기기에서 5회 연속 콜드 스타트 측정했을 때 TTID가 280ms, 310ms, 265ms, 290ms, 315ms로 나왔다. 이 분산의 원인은 무엇이며, 더 안정적인 측정을 위해 어떻게 해야 하는가?

> 💡 **해설**
> TTID 분산의 주요 원인: 첫째, CPU 주파수 변동 — Android의 thermal throttling이나 배터리 절약 정책으로 CPU 주파수가 측정마다 다를 수 있다. Perfetto의 `freq` 트랙에서 CPU 주파수가 최대치에 있는지 확인한다. 둘째, 페이지 캐시 — 첫 번째 콜드 스타트 후에는 APK, DEX, 리소스 파일이 OS 페이지 캐시에 남아 두 번째부터는 I/O 시간이 줄어든다. 진정한 콜드 스타트를 재현하려면 `adb shell echo 3 > /proc/sys/vm/drop_caches` (루트 필요)로 캐시를 비워야 한다. 셋째, 백그라운드 프로세스 경쟁 — 동시에 다른 프로세스가 CPU를 쓰면 스케줄링 지연이 생긴다. 더 안정적인 측정을 위한 전략: 5회 중 최솟값/최댓값을 제외한 3개 평균 사용, 매 측정 전 `am force-stop`과 3초 대기, 잠금 화면 해제 상태 유지, 화면 밝기와 배터리 절약 모드 일관성 유지, Perfetto로 CPU 주파수도 함께 기록해서 조건이 동일했는지 확인.

**Q2.** TTID를 300ms에서 150ms로 줄이는 데 성공했다. 그런데 사용자 리뷰에서 "앱이 여전히 느리게 느껴진다"는 의견이 있다. TTID 외에 사용자 체감 시작 속도에 영향을 미치는 다른 지표는?

> 💡 **해설**
> TTID(Time To Initial Display)는 첫 프레임이 그려지는 시간이다. 첫 프레임이 빨라도 사용자가 실제로 "앱이 쓸 수 있는 상태"라고 느끼는 시간은 다를 수 있다. 첫째, TTFD(Time To Full Display) — 첫 번째 의미 있는 콘텐츠(네트워크에서 로드된 이미지나 리스트 아이템)가 표시되기까지의 시간. 첫 프레임에 로딩 스피너만 보여도 TTID는 빠르지만 TTFD는 느릴 수 있다. Perfetto에서 `reportFullyDrawn()`을 호출해서 TTFD를 직접 마킹한다. 둘째, 스크롤/탭 응답성 — 앱이 열린 직후 RecyclerView를 스크롤할 때의 초반 jank. 시작 직후에도 백그라운드 초기화가 완료되지 않아 메인 스레드가 바쁜 경우 발생한다. 셋째, 트랜지션 애니메이션 부드러움 — Launcher에서 앱으로 넘어오는 window animation이 끊기는 경우. SurfaceFlinger의 transition 트랙을 확인한다. 넷째, 첫 화면의 콘텐츠 유효성 — 빈 화면이나 placeholder를 먼저 보여주는 Skeleton UI가 없으면 TTID가 빨라도 사용자는 느리게 느낀다.

**Q3.** 이 레포를 처음부터 읽어왔다면 이제 Android 앱이 "탭 한 번"에 어떻게 반응하는지 시스템 전체를 이해했다. 이 지식이 실제 앱 개발에서 어떻게 활용되는지 — "이론 → 실측 → 최적화" 사이클을 한 가지 시나리오로 완성해보자.

> 💡 **해설**
> 시나리오: "뒤로 가기 후 다시 앱에 들어오면 화면이 잠깐 하얗게 보인다"는 사용자 리포트. **이론 적용 (Ch5):** onStop까지 갔던 Activity가 다시 onStart → onResume되는 웜 스타트 경로다. onRestart → onStart → onResume → 첫 doFrame까지가 흰 화면 구간이다. **실측 (Ch7-03):** `adb shell perfetto -t 5s sched gfx view am`으로 백 → 재진입 캡처. 트레이스에서 "onResume" 슬라이스 이후 첫 doFrame까지 간격이 200ms라는 것을 발견. doFrame 직전에 80ms짜리 슬라이스 발견 — "roomQuery"라는 커스텀 트레이스 이름. **원인 특정 (Ch7-04):** onResume에서 Room DB 동기 쿼리를 호출하는 코드. Ch4(메인 스레드 루프)에서 배운 대로 메인 스레드를 80ms 블로킹하므로 그동안 doFrame이 실행되지 못하고 화면이 하얗다. **최적화 (Ch5, Ch7):** `lifecycleScope.launch { withContext(Dispatchers.IO) { db.query() } }` 로 변경. 재측정 시 onResume → 첫 doFrame 간격이 8ms로 감소. 흰 화면 소멸. 이것이 이론(왜)과 실측(얼마나)과 최적화(어떻게)가 하나로 연결되는 사이클이다. 이 사이클을 반복할 수 있다면, 어떤 Android 앱의 성능 문제도 체계적으로 접근할 수 있다.

---

## 책 전체를 닫으며

Ch1에서 "앱 코드와 시스템의 경계"를 보는 눈을 얻었고, Ch2에서 그 경계를 오가는 Binder의 실체를 알았으며, Ch3에서 AMS가 모든 컴포넌트를 중앙에서 통제하는 구조를 이해했다. Ch4에서 메인 스레드가 `epoll_wait`로 잠들었다가 깨어나는 메커니즘을, Ch5에서 `onCreate`를 호출하는 정확한 IPC 경로를, Ch6에서 Zygote가 비용을 낮추는 마법을 배웠다.

그리고 Ch7에서 그 모든 이론을 `dumpsys`, Binder 추적, Perfetto, ANR traces.txt, LeakCanary로 *실측으로 검증*하는 법을 익혔다.

이제 앱의 느린 부분을 마주했을 때 막연하게 짐작하지 않아도 된다. 트레이스를 캡처하고, 슬라이스를 읽고, SQL로 수치를 뽑고, 어디를 고쳐야 할지 데이터로 말할 수 있다. 이것이 프레임워크 내부를 아는 것과 모르는 것의 차이다.

---

<div align="center">

**[⬅️ 이전: 메모리와 Context 누수](./05-memory-and-context-leaks.md)** | **[홈으로 🏠](../README.md)**

</div>
