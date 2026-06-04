# Application 객체와 앱 생명 — '앱이 살아있다'의 정의

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `Application#onCreate`가 *프로세스당 한 번*만 호출되는 이유는 무엇인가?
- "앱이 살아있다"는 말은 정확히 무엇을 의미하는가 — 액티비티인가, 프로세스인가?
- `attachBaseContext`는 언제 호출되며 왜 MultiDex 초기화에 사용되는가?
- `ContentProvider.onCreate`가 `Application.onCreate`보다 먼저 호출된다는 게 사실인가?
- 멀티 프로세스 앱에서 Application 인스턴스는 몇 개인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 프로세스 전체에 걸친 초기화를 어디서 해야 하는가?

안드로이드 앱은 Activity, Service, BroadcastReceiver, ContentProvider 등 여러 컴포넌트로 이루어진다. 이 컴포넌트들은 각자 생명주기를 가지지만, 앱 전체가 공유하는 초기화(네트워크 클라이언트, 로깅 프레임워크, 의존성 주입 컨테이너 등)는 어디서 해야 하는가?

```
잘못된 선택지들:
  Activity.onCreate   → 여러 액티비티가 있으면 어느 것?
                        Task 재구성 시 재호출됨
  Service.onCreate    → 서비스가 없는 앱은?
  static 초기화 블록  → 클래스 로딩 시점이 불명확
                        Context가 없음

올바른 선택지:
  Application.onCreate → 프로세스 시작 시 단 한 번
                         모든 컴포넌트보다 먼저 (단, ContentProvider 제외)
                         Context에 접근 가능
```

Application 클래스는 이 문제를 위해 존재한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "앱이 살아있다 = 화면에 액티비티가 보인다"

```kotlin
// ❌ 잘못된 이해 기반의 코드
class MainActivity : AppCompatActivity() {
    override fun onDestroy() {
        super.onDestroy()
        // "앱이 종료됐으니 캐시를 비워야지"
        AppCache.clear()  // 위험! 백그라운드 서비스가 여전히 캐시 사용 중일 수 있음
    }
}

// ✅ 올바른 이해:
// onDestroy() 호출 = 액티비티 인스턴스 소멸
// 하지만 프로세스(= 앱)는 여전히 살아있을 수 있음
// 백그라운드 서비스, BroadcastReceiver가 동작 중이면 프로세스 유지됨
```

### Before: "Application.onCreate는 앱 런처 아이콘을 탭할 때만 호출된다"

```kotlin
// ❌ 잘못된 이해
// 사용자가 아이콘을 탭해야만 Application.onCreate가 불린다고 생각

// ✅ 실제:
// 프로세스가 새로 생성될 때마다 호출됨
// 예: 앱이 죽어있을 때 푸시 알림 수신 → BroadcastReceiver 실행
//     → 새 프로세스 생성 → Application.onCreate 호출
//     → BroadcastReceiver.onReceive 호출
// 이 경우 액티비티는 없지만 Application은 살아있음
```

---

## ✨ 올바른 이해와 사용

```
"앱이 살아있다" = 프로세스가 존재한다

프로세스가 존재하면:
  ✅ Application 인스턴스 존재
  ✅ 정적(static) 변수, 싱글톤 유지
  ✅ 백그라운드 스레드 실행 가능
  ❌ 반드시 액티비티가 보여야 한다는 조건 없음

Application 생명 = 프로세스 생명
  프로세스 시작 → Application.attachBaseContext
                → Application.onCreate
                → [컴포넌트들 실행]
  프로세스 종료 → Application 인스턴스 소멸
                   (onTerminate는 에뮬레이터에서만 호출됨)
```

---

## 🔬 내부 동작 원리

### 1. Application 초기화 순서 — ActivityThread.handleBindApplication

Zygote fork 후 자식 프로세스는 `ActivityThread.main()`으로 진입한다. AMS로부터 `bindApplication` IPC를 받으면 `handleBindApplication`이 Application 객체를 생성하고 초기화한다.

```java
// frameworks/base/core/java/android/app/ActivityThread.java

private void handleBindApplication(AppBindData data) {
    // 1. Application 클래스 로드
    Application app;
    try {
        app = data.info.makeApplication(data.restrictedBackupMode, null);
        // makeApplication 내부:
        //   classLoader.loadClass(appClass) → 인스턴스 생성
        //   app.attach(context)             → attachBaseContext 호출
    } catch (SecurityException e) { ... }

    // 2. ContentProvider 설치 (Application.onCreate보다 먼저!)
    if (!data.restrictedBackupMode) {
        if (!ArrayUtils.isEmpty(data.providers)) {
            installContentProviders(app, data.providers);
            // installContentProviders 내부에서 각 ContentProvider.onCreate 호출
        }
    }

    // 3. Application.onCreate 호출
    mInstrumentation.callApplicationOnCreate(app);
    // = app.onCreate()
}
```

```java
// frameworks/base/core/java/android/app/LoadedApk.java

public Application makeApplication(boolean forceDefaultAppClass,
        Instrumentation instrumentation) {
    if (mApplication != null) {
        return mApplication;  // 이미 만들어졌으면 재사용
    }

    Application app = null;
    String appClass = mApplicationInfo.className;
    if (forceDefaultAppClass || appClass == null) {
        appClass = "android.app.Application";  // 기본 Application 클래스
    }

    try {
        ClassLoader cl = getClassLoader();
        // Context 생성
        ContextImpl appContext = ContextImpl.createAppContext(mActivityThread, this);
        // Application 인스턴스 생성 + attachBaseContext 호출
        app = mActivityThread.mInstrumentation.newApplication(cl, appClass, appContext);
        appContext.setOuterContext(app);
    } catch (Exception e) { ... }

    mActivityThread.mAllApplications.add(app);
    mApplication = app;  // 싱글톤으로 저장
    return app;
}
```

### 2. attachBaseContext — 가장 이른 진입점

`attachBaseContext`는 `Application.onCreate`보다 먼저 호출된다. 이것이 MultiDex 초기화와 같은 초극 초기 작업에 쓰이는 이유다.

```java
// frameworks/base/core/java/android/app/Application.java

public class Application extends ContextWrapper implements ComponentCallbacks2 {

    // attachBaseContext는 ContextWrapper에서 상속
    // 호출 순서: makeApplication() → app.attach(context) → attachBaseContext(context)

    final void attach(Context context) {
        attachBaseContext(context);
        mLoadedApk = ContextImpl.getImpl(context).mPackageInfo;
    }
}

// ContextWrapper
public class ContextWrapper extends Context {
    Context mBase;

    protected void attachBaseContext(Context base) {
        if (mBase != null) {
            throw new IllegalStateException("Base context already set");
        }
        mBase = base;
    }
}
```

```kotlin
// 실제 사용 예: MultiDex 초기화
class MyApplication : Application() {

    override fun attachBaseContext(base: Context) {
        super.attachBaseContext(base)
        // MultiDex는 attachBaseContext에서 초기화해야 함
        // → onCreate보다 먼저, ClassLoader가 준비되기 전에 수행
        MultiDex.install(this)
    }

    override fun onCreate() {
        super.onCreate()
        // 여기서는 이미 MultiDex가 적용된 상태
        // 추가 클래스들을 안전하게 참조 가능
        Timber.plant(Timber.DebugTree())
        // ...
    }
}
```

MultiDex가 `attachBaseContext`에서 이뤄져야 하는 이유: 앱의 `classes2.dex`, `classes3.dex` 등 추가 DEX 파일의 클래스들은 기본 ClassLoader가 인식하지 못한다. MultiDex는 ClassLoader를 패치해 추가 DEX를 인식하게 만드는데, 이 패치는 `onCreate`에서 추가 DEX의 클래스를 참조하기 전에 반드시 적용되어야 한다.

### 3. ContentProvider.onCreate이 먼저 호출되는 함정

이것은 많은 개발자가 모르는 안드로이드의 숨겨진 동작이다. `installContentProviders`가 `Application.onCreate`보다 먼저 호출된다.

```java
// frameworks/base/core/java/android/app/ActivityThread.java

private void handleBindApplication(AppBindData data) {
    // ... Application 인스턴스 생성(attachBaseContext 포함) ...

    // ContentProvider 초기화 — Application.onCreate보다 먼저!
    if (!data.restrictedBackupMode) {
        if (!ArrayUtils.isEmpty(data.providers)) {
            installContentProviders(app, data.providers);
            // 내부에서 각 provider.attachInfo() → provider.onCreate() 호출
        }
    }

    // Application.onCreate — ContentProvider.onCreate 이후
    mInstrumentation.callApplicationOnCreate(app);
}
```

이것이 문제가 되는 이유:

```kotlin
// ❌ 위험한 코드 — ContentProvider가 Application.onCreate보다 먼저 실행됨
class MyContentProvider : ContentProvider() {
    override fun onCreate(): Boolean {
        // 여기서 MyApplication.someStaticField에 접근하면?
        // Application.onCreate가 아직 호출되지 않았음!
        val instance = MySingleton.getInstance()  // 초기화되지 않을 수 있음
        return true
    }
}

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        MySingleton.init(this)  // 이게 ContentProvider.onCreate보다 늦게 실행됨
    }
}
```

이를 역이용한 것이 바로 **App Startup 라이브러리**다. Firebase, WorkManager 등 많은 라이브러리가 별도 ContentProvider를 통해 `Application.onCreate` 없이도 자동 초기화를 구현한다.

```xml
<!-- AndroidManifest.xml (라이브러리 내부) -->
<provider
    android:name="com.google.firebase.provider.FirebaseInitProvider"
    android:authorities="${applicationId}.firebaseinitprovider"
    android:exported="false"
    android:initOrder="100" />
<!-- initOrder가 높을수록 먼저 초기화됨 -->
```

### 4. Application은 프로세스 싱글톤

`makeApplication` 내부에서 `mApplication != null`이면 기존 인스턴스를 반환한다. 즉, 하나의 프로세스에서는 Application 인스턴스가 하나뿐이다.

```java
// frameworks/base/core/java/android/app/LoadedApk.java
public Application makeApplication(...) {
    if (mApplication != null) {
        return mApplication;  // 기존 인스턴스 반환
    }
    // ...
    mApplication = app;
    return app;
}
```

하지만 **멀티 프로세스 앱**에서는 각 프로세스마다 독립적인 Application 인스턴스가 존재한다.

```kotlin
// MyApplication.kt
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        val processName = getProcessName()  // Android 9+ API
        Log.d("APP", "onCreate called in process: $processName")
        // 메인 프로세스: com.example.myapp
        // 별도 프로세스: com.example.myapp:push
        // → 두 번 출력됨!
    }
}
```

```xml
<!-- AndroidManifest.xml -->
<service
    android:name=".PushService"
    android:process=":push" />  <!-- 별도 프로세스에서 실행 -->
```

이 경우 `com.example.myapp`과 `com.example.myapp:push`는 별개 프로세스이며, 각각 Application.onCreate가 호출된다. 두 Application 인스턴스는 메모리를 전혀 공유하지 않는다.

### 5. 프로세스 종료와 Application

안드로이드는 `Application.onTerminate()`를 실제 기기에서 호출하지 않는다. 프로세스는 `SIGKILL`로 종료되며 어떤 콜백도 없다.

```java
// frameworks/base/core/java/android/app/Application.java

/**
 * This method is for use in emulated process environments.  It will
 * never be called on a production Android device, where processes are
 * removed by simply killing them; no user code (including this callback)
 * is executed when doing so.
 */
@CallSuper
public void onTerminate() {
    // 에뮬레이터에서만 호출됨. 실 기기에서는 절대 호출되지 않음.
}
```

```
프로세스 종료 방식:
  정상 종료: 없음. 안드로이드 앱은 '정상 종료'가 없음
  LMK(Low Memory Killer): SIGKILL → 즉시 종료, 콜백 없음
  사용자가 '강제 종료': SIGKILL → 즉시 종료, 콜백 없음
  앱 크래시: JVM이 uncaught exception 처리 후 종료

따라서 "앱 종료 시 정리 작업"은:
  → 상태 저장은 onSaveInstanceState에서
  → 리소스 해제는 onStop/onPause에서 (프로세스는 살아있을 수 있음)
  → ViewModel.onCleared에서 (UI와 분리된 정리)
  → WorkManager로 "종료 이후 처리" 예약
```

---

## 💻 실험으로 확인하기

```bash
# 1. 앱 프로세스 생존 여부 확인 (액티비티 없이도 살아있는지)
adb shell ps -A | grep com.example.myapp

# 2. Application이 몇 번 초기화됐는지 — 프로세스 수로 확인
adb shell ps -A | grep com.example.myapp | wc -l
# 멀티 프로세스 앱이면 여러 줄 출력

# 3. ContentProvider보다 Application.onCreate가 나중임을 logcat으로 확인
adb logcat -v time | grep -E 'ContentProvider|Application'
# → ContentProvider onCreate가 먼저 찍히는 것을 확인 가능

# 4. 현재 앱 프로세스의 상태 확인
adb shell dumpsys activity processes | grep -A 5 com.example.myapp

# 5. "앱이 살아있지만 액티비티 없는" 상태 시뮬레이션
# 백그라운드 서비스 있는 앱에서:
adb shell am force-stop com.example.myapp  # 프로세스 강제 종료
# → 이후 adb shell ps에서 사라짐 (진짜 종료)

# 앱 홈으로 보내기 (프로세스는 살아있음)
adb shell input keyevent KEYCODE_HOME
adb shell ps -A | grep com.example.myapp  # 여전히 존재

# 6. Application 인스턴스 정보
adb shell dumpsys activity | grep -i 'application\|process'
```

---

## ⚡ 성능 임팩트

```
Application.onCreate의 영향:
  콜드 스타트 시간에 직접 포함됨
  Firebase, 대형 SDK 여러 개를 onCreate에서 초기화하면
  → 스타트업 시간 수백 ms~수 초 증가

ContentProvider 기반 자동 초기화의 비용:
  앱 내 ContentProvider 하나당 약 1~5ms
  라이브러리들이 자동 초기화에 ContentProvider를 남발하면
  → 스타트업 지연 누적

측정 방법:
  adb shell am start-activity -W com.example.myapp/.MainActivity
  # → TotalTime, WaitTime 측정 가능
  # TotalTime = Zygote fork 후 첫 프레임까지

App Startup 라이브러리 효과:
  여러 ContentProvider → 하나의 ContentProvider로 통합
  각 초기화를 필요 시점까지 지연 가능
  → 스타트업 시간 20~50% 단축 사례 있음
```

---

## 🤔 트레이드오프

```
Application 클래스에서 모든 초기화를 수행하는 방식:
  ✅ 단순함: 한 곳에서 모든 초기화 관리
  ✅ 라이프사이클 명확: 프로세스 생존 기간과 동일
  ❌ 콜드 스타트 지연: 모든 초기화가 첫 실행에 집중됨
  ❌ 멀티 프로세스 함정: 별도 프로세스에서도 불필요한 초기화 수행 가능

지연 초기화 패턴:
  ✅ 필요 시점에만 초기화 → 스타트업 빠름
  ❌ 스레드 안전 처리 필요
  ❌ 첫 사용 시 레이턴시 발생

ContentProvider 자동 초기화:
  ✅ 앱 코드 수정 없이 라이브러리가 자동 초기화
  ❌ 개발자가 모르는 초기화가 실행될 수 있음
  ❌ App Startup을 쓰지 않으면 ContentProvider 비용 누적
```

---

## 📌 핵심 정리

```
Application 초기화 순서:
  1. Zygote fork → ActivityThread.main()
  2. AMS로부터 bindApplication IPC 수신
  3. Application 인스턴스 생성
  4. Application.attachBaseContext(context)  ← 가장 이른 진입점
  5. ContentProvider.onCreate (각 CP마다)   ← Application.onCreate보다 먼저!
  6. Application.onCreate                   ← 여기가 일반적 초기화 시점
  7. Activity/Service/BroadcastReceiver 시작

"앱이 살아있다" = 프로세스가 존재한다
  액티비티가 없어도, 화면이 꺼져있어도
  프로세스가 존재하면 Application 인스턴스는 살아있음

Application은 "프로세스 싱글톤":
  하나의 프로세스 = 하나의 Application
  멀티 프로세스 앱 = 각 프로세스마다 별도 Application 인스턴스

onTerminate는 실 기기에서 호출되지 않음:
  SIGKILL로 종료 → 어떤 콜백도 없음
  정리 작업은 onStop, onSaveInstanceState, ViewModel.onCleared에서
```

---

## 🤔 생각해볼 문제

**Q1.** 앱이 푸시 알림을 받아 백그라운드에서 BroadcastReceiver가 실행될 때, 이미 종료된 앱의 Application.onCreate는 다시 호출되는가? 이 경우 싱글톤들은 초기화된 상태인가?

> 💡 **해설**
> 앱 프로세스가 종료된 상태에서 BroadcastReceiver가 실행되면 새 프로세스가 생성되고, Application.onCreate가 다시 호출된다. 즉, 싱글톤들은 처음부터 다시 초기화된다. 이전 프로세스에서 메모리에 있던 모든 상태는 사라진다. 이 새 프로세스는 BroadcastReceiver.onReceive가 끝나면 곧 종료될 수 있다(캐시된 프로세스로 전환 후 LMK에 의해). 개발자들이 종종 실수하는 것은 BroadcastReceiver에서 Activity 시작을 기대하거나, BroadcastReceiver 실행 중에 오래 걸리는 작업을 하는 것이다. BroadcastReceiver는 onReceive가 반환되면 시스템이 프로세스를 언제든 종료할 수 있다고 간주하므로, 비동기 작업은 JobScheduler나 goAsync()를 써야 한다.

**Q2.** Firebase SDK는 별도 ContentProvider(`FirebaseInitProvider`)를 통해 자동으로 초기화된다. 만약 개발자가 `Application.onCreate`에서 Firebase를 한 번 더 초기화하려 한다면 어떤 일이 발생하는가?

> 💡 **해설**
> Firebase는 내부적으로 이중 초기화를 방지하는 가드가 있어 두 번 초기화해도 예외가 발생하지는 않는다. 하지만 불필요한 중복 작업이 발생하며, 특히 `FirebaseApp.initializeApp(this)`를 명시적으로 호출하면 이미 자동 초기화된 `[DEFAULT]` 앱과 충돌해 `IllegalStateException`이 발생할 수 있다. 올바른 접근은 `google-services.json`을 추가하면 ContentProvider가 자동으로 초기화해주므로 `Application.onCreate`에서 별도 초기화를 하지 않는 것이다. 초기화 타이밍을 제어하려면 매니페스트에서 `FirebaseInitProvider`를 비활성화하고 원하는 시점에 직접 `FirebaseApp.initializeApp`을 호출하면 된다.

**Q3.** `Application.attachBaseContext`에서 Context 없이 의존성을 사용하려고 했더니 NullPointerException이 발생했다. 이 시점에 Context는 완전히 준비되지 않은 상태인가?

> 💡 **해설**
> `attachBaseContext`가 호출될 때 `base` 파라미터로 전달된 Context(ContextImpl)는 이미 완전히 초기화된 상태다. PackageManager, 파일 시스템 경로, SharedPreferences 등은 사용 가능하다. 그러나 주의할 점이 있다. `attachBaseContext` 내에서 `this`를 Context로 사용하려 하면 문제가 생긴다. `super.attachBaseContext(base)`를 호출하기 전에는 `mBase`가 null이므로 `this`(ContextWrapper)를 통한 Context 접근이 실패한다. 반드시 `super.attachBaseContext(base)` 이후에, 또는 `base` 파라미터를 직접 써야 한다. MultiDex.install(this)가 동작하는 이유는 super 호출 이후이거나, MultiDex 내부가 파라미터로 받은 Context를 직접 쓰기 때문이다.

---

<div align="center">

**[⬅️ 이전: 프로세스 생성](./02-fork-and-specialize.md)** | **[다음: 멀티 프로세스 앱 ➡️](./04-multi-process-app.md)**

</div>
