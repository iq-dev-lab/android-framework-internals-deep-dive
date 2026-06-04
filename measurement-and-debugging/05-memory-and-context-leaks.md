# 메모리와 Context 누수 — LeakCanary 실전

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `dumpsys meminfo`로 메모리 누수를 의심하는 기준은 무엇인가?
- `adb shell am dumpheap`으로 힙 덤프를 뜨고 Android Studio에서 어떻게 분석하는가?
- LeakCanary의 leak trace에서 "누수 경로"를 어떻게 읽는가?
- Activity Context 누수의 5가지 흔한 패턴과 각각의 해결법은?

---

## 🔍 왜 이게 존재하는가

### GC가 해결 못 하는 문제

안드로이드의 ART 런타임은 GC(가비지 컬렉터)를 가지고 있다. 하지만 GC는 "도달할 수 없는 객체(unreachable objects)"만 수거한다. 외부 참조가 한 개라도 살아 있으면 절대 수거하지 않는다.

`Activity`는 거대한 객체다 — 내부에 View 계층 전체, Drawable, Bitmap, 각종 리스너를 품고 있어 수 MB를 차지한다. 이 `Activity`를 오래 사는 객체(static, Singleton, 백그라운드 스레드)가 참조하면, 사용자가 화면을 떠났어도 GC가 수거하지 못한다. 화면을 20번 열고 닫으면 20개의 Activity 인스턴스가 쌓이고, 앱은 결국 `OutOfMemoryError`로 크래시한다.

```
Activity 누수 참조 체인 (단순화):
  GC Root (static 필드)
    → MySingleton.instance
      → MySingleton.listener (클로저가 Activity를 캡처)
        → MainActivity  ← 이미 finish()됐지만 GC 못 함
          → ViewGroup
            → ImageView
              → Bitmap (수 MB)
```

문제는 이 체인이 보이지 않는다는 것이다. 힙 덤프를 떠서 직접 참조 체인을 추적하거나, LeakCanary가 자동으로 찾아줘야 발견할 수 있다.

---

## 😱 흔한 오해

### Before: 메모리 사용량을 Logcat으로만 본다

```
Runtime.getRuntime().let {
    Log.d(TAG, "Used: ${(it.totalMemory() - it.freeMemory()) / 1024 / 1024} MB")
}

문제:
  이 수치는 JVM 힙 내부의 사용량만 보여줌
  Native Heap, Graphics buffer는 포함 안 됨
  누수가 있어도 GC 후에는 일시적으로 낮아 보일 수 있음
  → 증가 추세를 보지 않으면 누수 감지 불가
```

### Before: "메모리 정리" 를 수동으로 한다

```kotlin
// ❌ 이렇게 하면 안 된다
override fun onDestroy() {
    super.onDestroy()
    System.gc()  // 의미 없음 — GC는 힌트만 받을 뿐
}

// GC를 강제해도 도달 가능한 객체는 수거 안 됨
// 근본 원인(참조 해제)을 고쳐야 함
```

---

## ✨ 올바른 접근

### 단계별 메모리 진단

```
1단계: dumpsys meminfo로 추세 확인
   → PSS가 계속 오르는가? (기준선 대비 2배 이상)

2단계: dumpheap으로 힙 스냅샷
   → Activity 인스턴스가 몇 개 살아 있는가?

3단계: LeakCanary로 참조 체인 자동 분석
   → 어떤 객체가 Activity를 붙잡고 있는가?

4단계: 패턴에 따른 수정
   → static 제거, WeakReference, lifecycle 구독 해제
```

---

## 🔬 내부 동작 원리

### dumpsys meminfo 심층 분석

```bash
# 기본 메모리 분석
adb shell dumpsys meminfo com.example.myapp

# 더 상세한 분석 (-d 옵션)
adb shell dumpsys meminfo com.example.myapp -d
```

`-d` 옵션이 추가하는 정보:

```
** MEMINFO in pid 18742 [com.example.myapp] **

Objects
               Views:      142        ViewRootImpl:        2
         AppContexts:        4       Activities:        3   ← 3개! (1개가 정상인 화면이라면 누수)
              Assets:       11        AssetManagers:        3
       Local Binders:       29        Proxy Binders:       45
       Parcel memory:        9         Parcel count:       36
    Death Recipients:        2                   WebViews:        0
```

**`Activities: 3`이 누수 신호인 이유:**
- 현재 화면에 1개의 Activity만 있어야 하는데 3개가 살아 있음
- 화면 회전을 2번 했거나, 같은 화면을 2번 열고 닫은 경우 누적

**추세 모니터링:**

```bash
# 30초마다 자동 측정 (화면 10번 열고 닫기 전후 비교)
while true; do
  echo -n "$(date +%H:%M:%S) → "
  adb shell dumpsys meminfo com.example.myapp | grep -E "Activities:|TOTAL PSS"
  sleep 30
done
```

출력이 이렇게 나온다면 누수:

```
10:00:00 → Activities:        1    TOTAL PSS:  45,234
10:00:30 → Activities:        2    TOTAL PSS:  67,891
10:01:00 → Activities:        3    TOTAL PSS:  89,012
10:01:30 → Activities:        4    TOTAL PSS: 111,234
```

---

### am dumpheap으로 힙 덤프

```bash
# 실행 중인 앱의 힙 덤프 생성
adb shell am dumpheap com.example.myapp /sdcard/heap.hprof

# 기기에서 로컬로 pull
adb pull /sdcard/heap.hprof ./heap.hprof

# Android Studio에서 열기:
# Profiler → + (세션 없이 열기) → Load from file → heap.hprof 선택
```

또는 실행 중에 SIGUSR1로 덤프 (debug 빌드):

```bash
adb shell kill -10 $(adb shell pidof com.example.myapp)
# /data/data/<package>/hprof/ 에 파일 생성
```

**Android Studio Heap Dump 분석 방법:**

```
1. Class list에서 "MainActivity" 검색
2. Instances 열: 1이 나와야 정상. 2 이상이면 누수

3. 인스턴스 클릭 → Instance Details 패널
4. "References" 탭 → "Retain by" 섹션
   → 이 Activity를 붙잡고 있는 참조 체인이 나타남

5. GC Root까지 체인을 따라가면 누수 원인 발견

예시:
  MainActivity instance
    ← leaked by: MyListener.activity (Activity Context)
      ← leaked by: MySingleton.listener (static field)
        ← GC Root (static)
```

---

### LeakCanary 설정과 사용

```kotlin
// build.gradle.kts
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.14")
    // release 빌드에는 추가하지 않음 — 자동으로 no-op이 됨
}

// LeakCanary 2.x는 별도 초기화 코드 불필요
// ContentProvider를 통해 자동으로 초기화됨
```

**LeakCanary가 동작하는 방식:**

```
1. ActivityLifecycleCallbacks로 onDestroy() 감지
2. Activity를 WeakReference로 감싸서 ObjectWatcher에 등록
3. GC를 몇 번 유발한 뒤 WeakReference가 여전히 살아 있으면 누수로 판정
4. 힙 덤프를 떠서 Shark(LeakCanary의 힙 분석기)로 참조 체인 분석
5. 결과를 알림으로 표시
```

---

### LeakCanary leak trace 읽기

LeakCanary가 발견한 누수의 알림을 탭하거나 Logcat에서 볼 수 있다:

```
┬───
│ GC Root: Static field
│
├─ com.example.myapp.util.EventBus class
│    Leaking: NO (a class is never leaking)
│    ↓ static EventBus.instance
├─ com.example.myapp.util.EventBus instance
│    Leaking: NO (EventBus is never leaking)
│    ↓ EventBus.listeners
├─ java.util.ArrayList instance
│    Leaking: NO (ArrayList is never leaking)
│    ↓ ArrayList.array[0]
├─ com.example.myapp.ui.MainActivity$1 instance
│    Leaking: UNKNOWN
│    ↓ MainActivity$1.this$0
╰→ com.example.myapp.ui.MainActivity instance
     Leaking: YES (Activity#mDestroyed is true)
```

**읽는 법 (위에서 아래로):**

| 위치 | 의미 |
|------|------|
| `GC Root: Static field` | 누수 체인의 시작점. static 필드가 GC 루트 |
| `Leaking: NO` | 이 객체 자체는 정상. 하지만 문제 있는 참조를 보유 |
| `↓ 필드명` | 아래로 이어지는 참조. 이 필드를 통해 체인이 연결됨 |
| `Leaking: YES` | 이 객체가 누수됨. `mDestroyed is true` = Activity가 이미 파괴됐음을 확인 |

**이 예시의 진단:**
- `EventBus.instance`(static)가 `listeners` 리스트를 가짐
- 리스트 안에 `MainActivity$1`이라는 익명 inner class 인스턴스가 있음
- 이 익명 클래스가 `this$0`으로 `MainActivity`를 참조함 (inner class의 특성)
- `MainActivity`는 이미 `destroy`됐지만 EventBus가 리스너를 제거하지 않아서 살아있음

---

### Activity 누수의 5가지 흔한 패턴

**패턴 1: static 필드에 Activity 저장**

```kotlin
// ❌ 절대 하면 안 되는 패턴
companion object {
    var instance: MainActivity? = null  // static = GC 루트
}

override fun onCreate(...) {
    instance = this  // Activity를 static에 저장
}

// 수정: 필요한 것만 Application Context로
class MyApplication : Application() {
    fun doSomething() {
        // applicationContext 사용
    }
}
```

**패턴 2: 익명 inner class / 람다가 Activity 캡처**

```kotlin
// ❌ 익명 inner class는 외부 클래스(Activity)를 암묵적으로 참조
class MainActivity : AppCompatActivity() {
    
    fun registerWithSingleton() {
        MySingleton.addListener(object : EventListener {
            override fun onEvent(event: Event) {
                updateUi(event)  // MainActivity 메서드 호출 → 암묵적 참조 유발
            }
        })
        // onDestroy에서 removeListener 안 하면 누수
    }
}

// 수정: onDestroy에서 명시적 해제
class MainActivity : AppCompatActivity() {
    private val listener = object : EventListener {
        override fun onEvent(event: Event) { updateUi(event) }
    }
    
    override fun onStart() {
        super.onStart()
        MySingleton.addListener(listener)
    }
    
    override fun onStop() {
        super.onStop()
        MySingleton.removeListener(listener)  // 명시적 해제
    }
}
```

**패턴 3: Singleton에 Activity Context 저장**

```kotlin
// ❌ Singleton이 Activity Context를 가지면 Activity가 죽어도 Context가 살아있음
class DatabaseHelper private constructor(context: Context) {
    companion object {
        private var instance: DatabaseHelper? = null
        
        fun getInstance(context: Context): DatabaseHelper {
            return instance ?: DatabaseHelper(context).also { instance = it }
            // context가 Activity라면 → Activity 누수
        }
    }
}

// 수정: Application Context 사용
fun getInstance(context: Context): DatabaseHelper {
    return instance ?: DatabaseHelper(context.applicationContext).also { instance = it }
    //                                               ↑ applicationContext: Activity 수명과 무관
}
```

**패턴 4: Handler / Runnable이 Activity 캡처**

```kotlin
// ❌ 익명 Runnable이 Activity를 캡처, 딜레이 동안 Activity가 죽으면 누수
class MainActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    
    override fun onResume() {
        super.onResume()
        handler.postDelayed({
            doSomething()  // this(MainActivity)를 캡처
        }, 5000)
        // onPause에서 removeCallbacks 안 하면 5초 동안 누수
    }
}

// 수정: removeCallbacks 호출
class MainActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    private val doSomethingRunnable = Runnable { doSomething() }
    
    override fun onResume() {
        super.onResume()
        handler.postDelayed(doSomethingRunnable, 5000)
    }
    
    override fun onPause() {
        super.onPause()
        handler.removeCallbacks(doSomethingRunnable)  // 필수!
    }
}
```

**패턴 5: Listener/Callback 미해제**

```kotlin
// ❌ SensorManager, LocationManager 등 시스템 서비스 리스너 미해제
class MainActivity : AppCompatActivity(), SensorEventListener {
    override fun onResume() {
        super.onResume()
        sensorManager.registerListener(this, sensor, SENSOR_DELAY_UI)
        // onPause에서 unregisterListener 안 하면 Activity가 destroy돼도 리스너 살아있음
    }
    
    // onSensorChanged는 this(MainActivity)를 계속 참조
}

// 수정
override fun onPause() {
    super.onPause()
    sensorManager.unregisterListener(this)
}
```

---

### 올바른 Context 선택 기준

```kotlin
// Application Context: 앱 전체 생명 동안 사는 것들에 사용
// - 시스템 서비스 접근 (getSystemService)
// - 파일/데이터베이스
// - Singleton

// Activity Context: View 생성, 다이얼로그, Toast에 사용
// - View(context) — Activity Context 필요
// - AlertDialog.Builder(context) — Activity Context 필요 (Window 접근)
// - Toast.makeText(context, ...) — Application Context도 됨

// applicationContext 항상 쓰면 되지 않나?
// → 안 됨. View와 Dialog는 Activity의 Window에 붙어야 함
//   applicationContext로 Dialog 만들면 WindowManager 예외

// ViewModel에서 Context가 필요한 경우
class MyViewModel(application: Application) : AndroidViewModel(application) {
    // getApplication()으로 Application Context 접근
    // Activity Context는 절대 가지면 안 됨
}
```

---

## 💻 실험으로 확인하기

### 시나리오: Activity 누수 재현 및 LeakCanary로 확인

```kotlin
// 1. 의도적 누수 코드 작성 (테스트용)
object LeakyEventBus {
    private val listeners = mutableListOf<() -> Unit>()
    
    fun register(listener: () -> Unit) { listeners.add(listener) }
    // unregister 없음 → 누수 유발
}

class LeakyActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        LeakyEventBus.register { 
            updateTitle("Updated")  // Activity 메서드 캡처
        }
    }
    // onDestroy에서 해제 없음
}
```

```bash
# 2. 앱 실행 → LeakyActivity 열기 → 뒤로 가기 → 반복 5회

# 3. 메모리 추세 확인
watch -n 5 "adb shell dumpsys meminfo com.example.myapp | grep Activities:"

# 4. LeakCanary 알림 확인 (보통 2~3초 후 알림 뜸)

# 5. 힙 덤프로 이중 확인
adb shell am dumpheap com.example.myapp /sdcard/leak_check.hprof
adb pull /sdcard/leak_check.hprof .
# → Android Studio Profiler에서 LeakyActivity 인스턴스 수 확인
```

---

## ⚡ 성능 임팩트

```
Activity 누수의 메모리 비용 (일반 앱 기준):

  Activity 인스턴스 1개:   1~5MB (View 계층 + 리소스)
  RecyclerView 화면:       5~15MB (아이템 뷰 포함)
  복잡한 카메라 화면:      20~50MB (Buffer, Bitmap)

  Activity 10번 누수 시 메모리:
    일반 화면:   10~50MB 추가
    카메라 화면: 200~500MB 추가 → OOM 크래시 거의 확실

LeakCanary 자체 오버헤드:
  정상 상태:     무시할 수 있는 수준 (ObjectWatcher 등록만)
  누수 감지 시:  힙 덤프 + Shark 분석 → 5~10초, CPU 50%+
  → debug 빌드에서만 포함하는 이유
  → release에 포함 시 분석 과정이 사용자 경험 저해

힙 덤프(dumpheap) 비용:
  덤프 생성:  1~3초 (힙 크기에 따라)
  프로세스 일시 정지:  덤프하는 동안 앱이 멈춤
  → 프로덕션에서는 백그라운드에서 idle 상태일 때 실행 권장
```

---

## 🤔 트레이드오프

**WeakReference 사용의 트레이드오프:**
- 장점: Activity가 파괴되면 GC가 자동으로 수거
- 단점: 참조가 `null`이 될 수 있어 매번 `null` 체크 필요
- 콜백 패턴에서 적합: 콜백이 올 때 Activity가 살아 있으면 처리, 없으면 무시

**ApplicationContext vs ActivityContext:**
- Application Context를 Activity Context 대신 쓰면 누수는 없지만, View/Dialog 생성 시 예외 발생
- 따라서 오래 사는 객체에는 Application Context, 단기 UI 작업에는 Activity Context가 정답

**LeakCanary release 포함 여부:**
- 포함하면: 실사용 환경의 누수를 잡을 수 있지만 힙 덤프 시 앱이 잠깐 멈춤
- 포함 안 하면: 개발 중에 누수를 미리 잡는 게 최선
- 일반적 관행: debug에만 포함

---

## 📌 핵심 정리

```
메모리 누수 진단 순서

1. 추세 모니터링
   adb shell dumpsys meminfo <package> -d | grep Activities:
   화면 열고 닫기 반복 → Activities 수가 오르면 누수

2. 힙 덤프
   adb shell am dumpheap <package> /sdcard/heap.hprof
   adb pull /sdcard/heap.hprof .
   → Android Studio Profiler에서 Activity 인스턴스 수 확인

3. LeakCanary 자동 분석
   debugImplementation 추가 → 알림으로 leak trace 받기
   위에서 아래로 읽기: GC Root → 체인 → Leaking: YES

Activity 누수 5대 패턴과 수정
  static 필드          → applicationContext 사용
  익명 inner class     → onStop에서 removeListener
  Singleton + Context  → context.applicationContext
  Handler + 람다       → onPause에서 removeCallbacks
  시스템 서비스 리스너  → onPause에서 unregister

Context 선택 규칙
  오래 사는 객체:   applicationContext
  View/Dialog 생성: Activity Context (불가피)
  ViewModel:       AndroidViewModel.getApplication()
```

---

## 🤔 생각해볼 문제

**Q1.** `WeakReference`로 Activity를 참조하면 누수는 해결되지만, 콜백이 왔을 때 Activity가 `null`인 경우를 처리해야 한다. 이 패턴의 구체적인 구현과, Lifecycle-aware한 대안이 왜 더 나은가?

> 💡 **해설**
> WeakReference 패턴: `val activityRef = WeakReference(activity)` 로 저장하고 콜백에서 `activityRef.get()?.let { act -> act.runOnUiThread { act.updateUi(result) } }` 처럼 사용한다. `null` 체크는 필수이며, get() 결과가 null이면 Activity가 이미 파괴된 것이다. 이 패턴의 한계는 스레드 안전성이다 — `get()`이 null이 아닌 순간에도 바로 다음 라인에서 GC가 수거하면 NullPointerException이 날 수 있다 (TOCTOU 문제). Kotlin의 `let`은 람다 안에서 strong reference를 유지하므로 괜찮다. Lifecycle-aware한 대안: `lifecycleScope.launch` + `Lifecycle.State.STARTED` 체크, 또는 `repeatOnLifecycle(Lifecycle.State.RESUMED)`으로 Activity가 살아 있을 때만 Flow를 collect한다. 이 방식은 WeakReference와 null 체크 없이 자동으로 수명에 맞춰 구독/구독취소되므로 더 안전하고 코드도 간결하다. ViewModel + StateFlow 패턴이 이 모든 문제를 구조적으로 해결한다.

**Q2.** `dumpsys meminfo`에서 `Native Heap`이 지속적으로 증가하는 현상이 관찰됐다. Dalvik Heap은 안정적이다. 이 경우 어디를 의심하고 어떻게 진단하는가?

> 💡 **해설**
> Native Heap은 `malloc`으로 할당되는 C/C++ 메모리다. Dalvik Heap은 안정적이므로 Java/Kotlin 객체 누수는 아니다. 의심 대상: 첫째, NDK 코드의 `malloc`/`new` 후 `free`/`delete` 누락. 특히 JNI 레이어에서 Java 객체 생성 후 `DeleteLocalRef`/`DeleteGlobalRef`를 빠뜨리는 경우다. 둘째, 이미지 처리 라이브러리(Glide, Coil, Picasso)의 캐시 설정 문제 — 이들은 Native Heap에 비트맵을 직접 할당하는 경우가 있다(Android 8.0+에서 Bitmap은 Native Heap). 셋째, Media, Camera, OpenGL 관련 네이티브 리소스 미해제. 진단 방법: Android Studio Profiler의 "Native" 탭에서 할당/해제 추적 가능 (Android 10+). 또는 `adb shell dumpsys meminfo <package> -d`에서 `Other dev`, `Gfx dev` 항목을 추가 확인한다. AddressSanitizer(ASan)를 NDK 빌드에 활성화하면 malloc/free 오류를 정확히 찾을 수 있다.

**Q3.** LeakCanary가 특정 SDK 라이브러리에서 발생하는 누수를 보고한다. 이 누수는 내 코드가 아니라 서드파티 라이브러리 내부의 문제다. 어떻게 대응해야 하는가?

> 💡 **해설**
> 서드파티 SDK 누수는 흔하다 — 광고 SDK, 분석 SDK, 일부 구형 네이티브 라이브러리에서 자주 발생한다. 대응 전략: 첫째, 라이브러리 최신 버전을 확인한다. 해당 누수가 이미 알려진 이슈이고 새 버전에서 수정됐을 수 있다. GitHub Issues나 changelog를 확인한다. 둘째, 회피 가능한지 확인한다. 누수가 특정 사용 패턴에서만 발생한다면 그 패턴을 피하거나, applicationContext를 전달하는 방식으로 바꾸는 것만으로 해결되는 경우도 있다. 셋째, LeakCanary 2.x에서는 known leaks를 무시하도록 설정할 수 있다. `LeakCanary.config = LeakCanary.config.copy(knownLeaks = AndroidKnownLeaks.all)` 또는 커스텀 `LeakCanary.ignoredReferences` 설정으로 해당 SDK의 알려진 누수를 보고 목록에서 제외한다. 넷째, 실제 메모리 임팩트를 측정한다. `dumpsys meminfo`로 해당 SDK로 인한 실제 메모리 증가량을 확인해서, 임팩트가 작다면 라이브러리 교체 비용과 비교해서 판단한다.

---

<div align="center">

**[⬅️ 이전: ANR 분석](./04-anr-analysis.md)** | **[다음: 종합 — 탭에서 화면 전환까지 Perfetto로 해부 ➡️](./06-end-to-end-perfetto.md)**

</div>
