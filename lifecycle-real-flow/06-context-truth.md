# Context의 실체 — Application vs Activity, 누수의 뿌리

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `Context`는 실제로 어떤 클래스로 구현되어 있는가?
- `Application Context`, `Activity Context`, `Service Context`의 차이는 무엇인가?
- `static` 필드가 `Activity` Context를 잡으면 왜 GC가 회수하지 못하는가?
- Activity Context 누수가 위험한 정도는 어느 수준인가?
- 안전하게 Context를 다루는 패턴은 무엇인가?

---

## 🔍 왜 이게 존재하는가

`Context`는 안드로이드에서 "앱의 현재 상태와 환경에 접근하는 통로"다. 리소스 접근, 시스템 서비스 획득, 파일 시스템, 권한 확인 등 거의 모든 안드로이드 기능이 `Context`를 통한다. 그만큼 자주 쓰이고, 그만큼 잘못 사용될 위험도 크다.

`Context`가 단순히 인터페이스가 아니라 **특정 생명주기를 가진 객체**라는 사실을 모르면 누수가 발생한다. Activity Context는 Activity가 살아있는 동안에만 유효하고, Activity가 종료되면 함께 무효화된다. 이 Context에 대한 참조를 오래 살아있는 객체(싱글턴, static 필드)가 들고 있으면 Activity가 종료돼도 GC가 회수하지 못한다.

---

## 😱 흔한 오해

### Before: "Context는 다 같은 Context다"

```kotlin
// ❌ 잘못된 코드 — 많은 개발자가 저지르는 누수
object ImageLoader {
    // 싱글턴이 Activity Context를 영구 보관
    private var context: Context? = null

    fun init(ctx: Context) {
        context = ctx  // Activity가 전달되면 누수 발생!
    }

    fun loadImage(url: String) {
        // context를 사용해 Bitmap 디코딩 등
    }
}

// 호출 측
ImageLoader.init(this)  // Activity 인스턴스가 싱글턴에 잡힘
```

### Before: "Application Context를 쓰면 항상 안전하다"

```kotlin
// ❌ Application Context가 항상 정답은 아님
// Dialog, Toast, WindowManager.addView는 Activity Context 필요
// Application Context로 Dialog를 띄우면 크래시

val dialog = AlertDialog.Builder(applicationContext)  // ❌ 실제로 실패
    .setTitle("확인")
    .create()
    .show()

// ✅ Dialog는 반드시 Activity Context 사용
val dialog = AlertDialog.Builder(this)  // Activity
    .setTitle("확인")
    .create()
    .show()
```

---

## ✨ 올바른 이해

### Context 계층 구조

```
Context (추상 클래스)
├── ContextWrapper (데코레이터 패턴)
│   ├── Application
│   ├── Activity       ← 가장 완전한 Context, Window 포함
│   └── Service
└── ContextImpl (실제 구현체 — 내부 클래스, @hide)
    모든 실질적인 기능이 여기에 구현됨
```

`Context`가 추상 클래스임에도 기능이 동작하는 이유: `ContextWrapper`가 `ContextImpl` 인스턴스에 모든 메서드를 위임(delegation)하기 때문이다.

---

## 🔬 내부 동작 원리

### ContextImpl과 ContextWrapper의 관계

```java
// frameworks/base/core/java/android/content/ContextWrapper.java
public class ContextWrapper extends Context {
    @UnsupportedAppUsage
    Context mBase;  // 실제 구현체 (ContextImpl)

    public ContextWrapper(Context base) {
        mBase = base;
    }

    // 모든 메서드가 mBase에 위임
    @Override
    public Resources getResources() {
        return mBase.getResources();
    }

    @Override
    public Object getSystemService(String name) {
        return mBase.getSystemService(name);
    }

    @Override
    public ContentResolver getContentResolver() {
        return mBase.getContentResolver();
    }
    // ...
}
```

```java
// frameworks/base/core/java/android/app/ContextImpl.java
// 모든 실제 기능이 구현된 클래스 (@hide, 앱에서 직접 접근 불가)
class ContextImpl extends Context {
    final ActivityThread mMainThread;
    final LoadedApk mPackageInfo;
    final Resources mResources;
    private final IBinder mActivityToken;  // Activity 식별 토큰 (Activity Context만)

    @Override
    public Object getSystemService(String name) {
        // SystemServiceRegistry에서 캐시된 서비스 반환
        return SystemServiceRegistry.getSystemService(this, name);
    }

    @Override
    public Resources getResources() {
        return mResources;
    }

    // ...
}
```

### Application, Activity, Service Context의 차이

```
Application Context:
  생명주기: 앱 프로세스와 동일 (가장 오래 살아남)
  Window: 없음
  테마: 앱 기본 테마
  사용 가능: 시스템 서비스 접근, 리소스 로딩, BroadcastReceiver 등록
  사용 불가: Dialog 표시, 테마 의존 inflate (테마 정보 부정확)
  ContextImpl의 mActivityToken: null

Activity Context:
  생명주기: Activity와 동일 (finish() 시 무효화)
  Window: PhoneWindow 포함
  테마: Activity 테마 (매니페스트에 설정된 테마)
  사용 가능: 모든 것 (Dialog, LayoutInflater, startActivity 등)
  ContextImpl의 mActivityToken: Activity Binder 토큰

Service Context:
  생명주기: Service와 동일
  Window: 없음
  테마: 앱 기본 테마
  사용 가능: 시스템 서비스, 리소스 접근
  사용 불가: Dialog (직접 Window 없음)
```

### static 필드가 Activity Context를 잡았을 때 GC 참조 체인

아래는 Activity Context 누수의 전형적인 참조 체인이다.

```
GC Root (Class 객체 = JVM이 항상 참조 유지)
  │
  └── MySingleton.instance (static 필드)
        │
        └── MySingleton.context  ← Activity 참조
              │
              └── Activity 인스턴스 (이미 onDestroy 호출됨)
                    │
                    ├── PhoneWindow
                    │     └── DecorView
                    │           └── ViewGroup → 수백 개 View
                    │                 └── Drawable, Bitmap ...
                    │
                    ├── ViewRootImpl
                    │
                    ├── LayoutInflater
                    │
                    └── Theme (리소스 캐시)

GC는 참조 체인이 끊겨야 회수한다.
Class 객체 → static 필드 → Context → Activity 체인이 살아있으면
Activity가 onDestroy됐어도 GC가 회수 불가.
```

```
누수된 Activity가 보유한 메모리:
  View 계층: 뷰 수에 따라 수십~수백 KB
  Bitmap/Drawable: 이미지 크기에 따라 수 MB
  테마 캐시: ~수백 KB
  ViewRootImpl, Window: ~수십 KB
  ─────────────────────────────────
  총합: 수 MB (복잡한 화면은 10MB+)

Activity 전환마다 누수 발생 시:
  10번 전환 = 수십 MB 누수 → GC 부담 증가
  → Heap 팽창 → GC 빈도 증가 → 프레임 드롭
  → OOM 발생 가능
```

### 실제 누수 사례 코드와 수정

```kotlin
// ❌ 누수 패턴 1: static Activity 참조
object AnalyticsManager {
    private var activity: Activity? = null  // static 보유

    fun setActivity(act: Activity) {
        activity = act
    }

    fun logScreen() {
        activity?.let {
            // Activity 사용
        }
    }
}

// ❌ 누수 패턴 2: 익명 클래스가 외부 Activity 참조
class MainActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 익명 Runnable이 MainActivity(this)를 암묵적으로 캡처
        handler.postDelayed({
            updateUI()  // MainActivity의 메서드 참조 = Activity 참조 유지
        }, 5000)
        // 5초 안에 Activity가 종료되도 handler가 Activity를 붙잡고 있음
    }
}

// ❌ 누수 패턴 3: 비정적 내부 클래스를 오래 사용
class MainActivity : AppCompatActivity() {
    inner class NetworkCallback : ConnectivityManager.NetworkCallback() {
        // inner class는 암묵적으로 MainActivity 참조 보유
        override fun onAvailable(network: Network) {
            // MainActivity의 뷰 접근
        }
    }

    private val callback = NetworkCallback()

    override fun onResume() {
        super.onResume()
        // callback 등록 (해제하지 않으면 콜백이 Activity를 붙잡음)
        connectivityManager.registerNetworkCallback(request, callback)
    }
    // onPause에서 해제 필요!
}
```

```kotlin
// ✅ 수정 패턴 1: applicationContext 사용
object AnalyticsManager {
    private lateinit var appContext: Context

    fun init(context: Context) {
        appContext = context.applicationContext  // Application Context만 보관
    }
}

// ✅ 수정 패턴 2: WeakReference 사용
class MainActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val weakActivity = WeakReference(this)
        handler.postDelayed({
            weakActivity.get()?.updateUI()  // Activity가 살아있을 때만 접근
        }, 5000)
    }
}

// ✅ 수정 패턴 3: lifecycle-aware 해제
class MainActivity : AppCompatActivity() {
    // object로 외부 클래스 (Activity 참조 없음)
    private val callback = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) {
            runOnUiThread { /* UI 업데이트 */ }
        }
    }

    override fun onResume() {
        super.onResume()
        connectivityManager.registerNetworkCallback(request, callback)
    }

    override fun onPause() {
        super.onPause()
        connectivityManager.unregisterNetworkCallback(callback)  // 반드시 해제!
    }
}

// ✅ 수정 패턴 4: ViewModel + LiveData/Flow (가장 현대적)
class MainViewModel : ViewModel() {
    // ViewModel은 Application Context만 받거나 context 없이 동작
    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state: StateFlow<UiState> = _state.asStateFlow()
}

class MainActivity : AppCompatActivity() {
    private val viewModel: MainViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // lifecycleScope는 Activity 종료 시 자동 취소
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.state.collect { state ->
                    updateUI(state)  // 자동으로 lifecycle에 맞게 수집/취소
                }
            }
        }
    }
}
```

---

## 💻 실험으로 확인하기

### LeakCanary로 Activity 누수 감지

```kotlin
// build.gradle
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.x")
}
// 추가 코드 없음 — 자동으로 Activity, Fragment, ViewModel 누수 추적

// 누수 발생 시 Logcat 출력 예시:
// ┬───
// │ GC Root: Global variable in com.example.MySingleton
// │
// ├─ com.example.MySingleton instance
// │    Leaking: NO (Object is not leaking)
// │    ↓ MySingleton#context
// ├─ com.example.MainActivity instance
// │    Leaking: YES (Activity#mDestroyed is true)
// │    ...
```

```bash
# 힙 덤프 수동 분석
adb shell am dumpheap com.example.app /data/local/tmp/heap.hprof
adb pull /data/local/tmp/heap.hprof ~/heap.hprof

# Android Studio → Profiler → Load Heap Dump
# → Class 탭에서 MainActivity 검색
# → Instances에서 여러 인스턴스가 보이면 누수
```

### Context 타입 런타임 확인

```kotlin
// Context의 실제 클래스 출력
Log.d("Context", "Activity context: ${this.javaClass.name}")
// → com.example.MainActivity

Log.d("Context", "Application context: ${applicationContext.javaClass.name}")
// → com.example.MyApplication (또는 android.app.Application)

Log.d("Context", "Base context: ${baseContext.javaClass.name}")
// → android.app.ContextImpl ← 실제 구현체 확인 가능
```

---

## ⚡ 성능 임팩트

```
Activity Context 누수의 영향:
  Activity 하나 누수 = 수 MB 메모리 회수 불가
  Activity 전환마다 누수 발생 시: 메모리 지속 증가
  → GC 빈도 증가 (Heap이 가득 찰 때마다)
  → GC pause: 수~수십ms (Full GC는 더 길 수 있음)
  → 프레임 드롭, 저메모리 앱 종료

getSystemService() 비용:
  Application Context vs Activity Context 차이 없음
  (ContextImpl 구현 공유, SystemServiceRegistry 캐시 활용)

Context.getResources() 비용:
  Activity Context: Activity 테마 반영 (약간 더 복잡)
  Application Context: 앱 기본 테마
  둘 다 캐시된 Resources 객체 반환, 성능 차이 미미

WeakReference 비용:
  참조 생성: ~10ns
  .get() 호출: ~5ns (null 체크 포함)
  → 성능 오버헤드 무시 가능
```

---

## 🤔 트레이드오프

```
Application Context 선호:
  ✅ 누수 위험 없음 (프로세스 생명주기와 동일)
  ✅ 싱글턴, 오래 사는 객체에 안전
  ❌ Window 없음 → Dialog, Toast (일부 기기), LayoutInflater 테마 부정확
  ❌ startActivity에 FLAG_ACTIVITY_NEW_TASK 필요

Activity Context:
  ✅ 완전한 기능 (Dialog, 테마, Window 접근)
  ❌ Activity 생명주기에 묶임
  ❌ 오래 사는 객체에 전달하면 누수

WeakReference<Activity>:
  ✅ GC 방해 없음
  ❌ 참조가 언제든 null이 될 수 있어 매번 null 체크 필요
  ❌ Activity가 파괴된 후 접근 시도하는 타이밍 문제 발생 가능

lifecycle-aware 구독 (Flow + repeatOnLifecycle):
  ✅ Activity 생명주기에 자동으로 구독/해제
  ✅ 코드가 명시적 해제 없이도 안전
  ❌ 코루틴 의존성 추가
  ❌ 학습 곡선
```

---

## 📌 핵심 정리

```
Context 구조:
  Context (추상) → ContextWrapper (데코레이터) → ContextImpl (실구현, @hide)
  Application, Activity, Service 모두 ContextWrapper 서브클래스
  실제 기능은 ContextImpl에, ContextWrapper는 위임만

Application vs Activity Context:
  Application: 프로세스 생명주기, Window 없음, 안전한 장기 보관
  Activity: Activity 생명주기, Window 있음, Dialog/테마 사용 가능

누수 발생 조건:
  오래 사는 객체(static, 싱글턴, ViewModel 외부) → Activity 참조
  → GC Root에서 참조 체인 연결
  → Activity onDestroy 후에도 회수 불가

누수의 규모:
  View 계층 + Bitmap + Drawable + Window + 테마 = 수~수십 MB
  전환마다 발생 시 OOM 위험

안전한 패턴 우선순위:
  1. applicationContext 사용 (장기 보관 시)
  2. lifecycle-aware 구독 (Flow + repeatOnLifecycle)
  3. onPause/onStop에서 명시적 해제 (콜백, 리스너)
  4. WeakReference (불가피한 경우 최후 수단)
  5. ViewModel + SavedStateHandle (데이터 관리)
```

---

## 🤔 생각해볼 문제

**Q1.** `getApplicationContext()`와 `getBaseContext()`의 차이는 무엇인가? 어떤 상황에서 `getBaseContext()`를 호출해야 하는가?

> 💡 **해설**: `getApplicationContext()`는 `Application` 인스턴스를 반환한다. 앱 전체에 걸친 싱글턴 Context로 프로세스 생명주기와 동일하다. `getBaseContext()`는 `ContextWrapper`의 `mBase` 필드를 반환하는데, Activity의 경우 `ContextImpl` 인스턴스가 된다. 일반 개발 코드에서 `getBaseContext()`를 직접 사용해야 하는 상황은 거의 없다. 사용하는 경우는 두 가지다. 첫째, 커스텀 `ContextWrapper`를 구현할 때 `mBase`에 직접 접근해야 하는 경우. 둘째, Context Chain을 역방향으로 탐색하거나 `ContextImpl`의 특정 기능(리플렉션 접근)이 필요할 때. 실제 앱 코드에서는 `this`(Activity), `applicationContext`, `requireContext()`(Fragment) 세 가지면 거의 모든 상황에 충분하다.

**Q2.** `Toast.makeText(context, ...)` 에서 Application Context와 Activity Context 중 무엇을 써야 하는가? Android 11(R) 이후 변경사항이 있는가?

> 💡 **해설**: 전통적으로 `Toast`는 Application Context를 써도 됐고, 이것이 권장 방식이었다 (싱글턴에서도 `Toast`를 띄울 수 있도록). Android 11(R, API 30) 이전까지는 어느 Context를 써도 큰 차이가 없었다. Android 11 이후 변경된 점은 `Toast` 외형이 시스템에 의해 표준화됐고, `Window`가 필요 없어진 방식으로 내부 구현이 바뀌었다. 현재(Android 14 기준)도 Application Context를 쓰는 것이 안전하고 권장된다. 반면 `Snackbar`는 반드시 View 또는 Activity Context가 필요하다. 결론: `Toast` → Application Context 가능, `Snackbar` → Activity Context 필요, `Dialog` → Activity Context 필수.

**Q3.** ViewModel 안에서 `Context`가 필요한 경우 `AndroidViewModel`을 쓰는 것이 정답인가? 더 나은 방법이 있는가?

> 💡 **해설**: `AndroidViewModel`은 생성자에서 `Application` Context를 받아 `getApplication()`으로 제공한다. Application Context이므로 누수 문제는 없다. 그러나 더 나은 방법들이 있다. 첫째, Context 의존을 아예 없애는 것이 가장 좋다. 예를 들어 리소스 문자열이 필요하다면 ViewModel에서 Resource ID만 반환하고 View 레이어에서 문자열로 변환한다. 둘째, 파일 접근이나 데이터베이스처럼 Context가 필요한 작업은 Repository 레이어에 위임하고, Repository는 `Application` Context를 의존성 주입(Hilt 등)으로 받는다. ViewModel이 `AndroidViewModel`을 상속하면 테스트 시 `Application` 인스턴스가 필요해 단위 테스트가 복잡해진다. 반면 Context 없이 설계된 ViewModel은 순수 JUnit으로 테스트할 수 있다. 결론: `AndroidViewModel`은 차선책이고, Context 의존을 ViewModel 바깥으로 밀어내는 것이 최선이다.

---

<div align="center">

**[⬅️ 이전: 프로세스 사망과 복원](./05-process-death-restore.md)** | **[홈으로 🏠](../README.md)**

</div>
