# 구성 변경과 재생성 — ViewModel이 살아남는 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- 화면 회전 시 액티비티가 재생성되는 이유는 무엇인가?
- `android:configChanges` 선언이 실제로 하는 일은 정확히 무엇인가?
- `ViewModel`이 구성 변경에서 살아남는 내부 메커니즘은 무엇인가?
- `NonConfigurationInstances`와 `ViewModelStore`의 관계는 무엇인가?
- 구성 변경으로 인한 재생성과 일반 `finish()` 후 재시작의 차이는 무엇인가?

---

## 🔍 왜 이게 존재하는가

안드로이드는 "구성(Configuration)"이라는 개념으로 앱이 실행되는 환경을 표현한다. 화면 방향, 화면 크기, 언어, 다크모드, 글꼴 크기 등이 모두 구성이다. 구성이 변경되면 앱은 새 구성에 맞는 리소스를 로딩해야 한다.

문제는 리소스 로딩이 주로 `onCreate()` 시점에 일어나도록 설계됐다는 점이다. `LayoutInflater`가 XML을 파싱할 때, `Resources.getString()`이 현재 로케일을 반영할 때, 모두 현재 `Configuration`을 기준으로 한다. 구성이 바뀌면 이미 생성된 뷰와 리소스들이 구버전 구성 기준으로 만들어진 것들이라 **재생성이 가장 간단한 해결책**이었다.

하지만 재생성의 부작용은 뷰 상태뿐 아니라 네트워크 요청, 데이터 로딩 결과까지 날아간다는 것이었다. `ViewModel`은 이 문제를 해결하기 위한 공식 답변이다.

---

## 😱 흔한 오해

### Before: "android:configChanges로 문제를 해결한다"

```xml
<!-- ❌ 흔한 실수 -->
<activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize|keyboardHidden">
```

```kotlin
// ❌ configChanges를 선언하면 "회전해도 재시작 안 함"이라고 생각
// → 실제로는 "재생성 대신 onConfigurationChanged()를 호출하겠다"는 선언
// → 개발자가 직접 레이아웃 교체, 리소스 갱신을 해야 한다

override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    // 이 안에서 화면 방향에 따른 레이아웃 변경을 직접 처리해야 함
    // → 제대로 구현하기 매우 어렵고, 누락 시 UI 버그 발생
}
```

### Before: "ViewModel은 메모리에 캐싱되는 것이다"

```
❌ 잘못된 이해: ViewModel은 싱글턴처럼 전역 캐시에 저장된다

✅ 실제: ViewModel은 Activity의 NonConfigurationInstance에 묶여있다
   Activity 재생성 시 ActivityThread가 NonConfigurationInstance를
   새 Activity에 전달하는 메커니즘을 통해 살아남는다
   Activity가 완전히 종료(finish)되면 ViewModel도 함께 제거된다
```

---

## ✨ 올바른 이해

구성 변경 시 AMS가 취하는 행동은 두 가지다:

1. **configChanges 미선언**: AMS가 액티비티를 `onDestroy` → `onCreate`로 재생성. 단, `NonConfigurationInstances`는 보존해서 새 인스턴스에 전달.
2. **configChanges 선언**: AMS가 재생성 없이 `onConfigurationChanged()`만 호출. 개발자가 UI 갱신 책임.

---

## 🔬 내부 동작 원리

### 구성 변경 감지 — AMS가 변경을 어떻게 아는가

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
// WindowManager가 화면 회전 감지 → AMS에 구성 변경 보고
public boolean updateConfigurationLocked(Configuration values,
        ActivityRecord starting, boolean initLocale, ...) {
    // 새 Configuration과 현재 Configuration 비교
    final int changes = mTempConfig.diff(values);
    // changes: 변경된 항목의 비트마스크
    // (CONFIG_ORIENTATION, CONFIG_LOCALE, CONFIG_FONT_SCALE 등)
    
    if (changes != 0) {
        // 영향받는 액티비티들에 대해 재생성 또는 onConfigurationChanged 호출
        ensureActivityConfiguration(r, changes, ...);
    }
}
```

### configChanges 매니페스트 옵션의 정확한 의미

```xml
<!-- 각 값의 정확한 의미 -->
<activity android:configChanges="orientation">
    <!-- orientation만 선언: 화면 방향 변경 시 재생성 안 함
         하지만 screenSize도 함께 선언 안 하면 기기에 따라 재생성 발생 -->
</activity>

<activity android:configChanges="orientation|screenSize|screenLayout">
    <!-- API 13+: 이 셋을 묶어야 회전 시 재생성을 완전히 막을 수 있음 -->
</activity>

<activity android:configChanges="locale|layoutDirection">
    <!-- 언어/지역 변경 직접 처리. 문자열 리소스 재로딩 직접 구현 필요 -->
</activity>

<activity android:configChanges="uiMode">
    <!-- 다크모드/라이트모드 전환 직접 처리 -->
</activity>
```

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java
// 매니페스트의 configChanges와 실제 변경 비트마스크 비교
int diff = mActivityInfo.getRealConfigChanged() & changes;
if (diff == 0) {
    // 모든 변경이 configChanges에 선언됨 → 재생성 안 함, onConfigurationChanged만
    scheduleConfigurationChanged(config);
} else {
    // 선언되지 않은 변경 포함 → 재생성 필요
    relaunchActivityLocked(false /* preserveWindow */);
}
```

### 재생성 흐름 — RELAUNCH_ACTIVITY 메시지

```java
// frameworks/base/core/java/android/app/ActivityThread.java
// H 핸들러에서 처리
case RELAUNCH_ACTIVITY: {
    handleRelaunchActivityLocally((IBinder) msg.obj);
    break;
}

private void handleRelaunchActivityLocally(IBinder token) {
    final ActivityClientRecord r = mActivities.get(token);
    // ...
    handleRelaunchActivity(r, pendingResults, pendingNewIntents, configChanges, compat, result);
}

private void handleRelaunchActivity(ActivityClientRecord tmp, ...) {
    // 1. 기존 Activity를 onPause → onStop (이미 됐을 수 있음)
    // 2. NonConfigurationInstances 추출 (핵심!)
    // 3. handleDestroyActivity (onDestroy)
    // 4. handleLaunchActivity (onCreate — 새 인스턴스)
    // 5. 새 Activity에 NonConfigurationInstances 전달
}
```

### NonConfigurationInstances — ViewModel이 살아남는 메커니즘

```java
// frameworks/base/core/java/android/app/Activity.java
// onRetainNonConfigurationInstance: 개발자가 보존할 객체를 반환하는 메서드
// Activity가 재생성 전에 이 메서드를 호출해 객체를 보존
public Object onRetainNonConfigurationInstance() {
    return null; // 기본 구현은 null
}

// 내부 구현에서 ComponentActivity가 이를 오버라이드
// frameworks/base/core/java/android/app/Activity.java
NonConfigurationInstances retainNonConfigurationInstances() {
    Object activity = onRetainNonConfigurationInstance();
    // ...
    NonConfigurationInstances nci = new NonConfigurationInstances();
    nci.activity = activity;  // 개발자가 반환한 객체
    nci.fragments = fragments; // Fragment 보존 (deprecated)
    // ...
    return nci;
}
```

```kotlin
// androidx/activity/ComponentActivity.kt
// ComponentActivity (AppCompatActivity의 조상)가 이를 오버라이드
override fun onRetainNonConfigurationInstance(): Any? {
    // NonConfigurationInstances에 ViewModelStore를 담아 반환
    val custom = onRetainCustomNonConfigurationInstance()
    val viewModelStore = if (mViewModelStore == null && custom == null) {
        null
    } else {
        NonConfigurationInstances().also {
            it.custom = custom
            it.viewModelStore = mViewModelStore  // ← 핵심!
        }
    }
    return viewModelStore
}
```

### ViewModelStore가 새 Activity로 전달되는 경로

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    // ...
    activity.attach(appContext, this, getInstrumentation(), r.token, r.ident, app,
            r.intent, r.activityInfo, title, r.parent, r.embeddedID,
            r.lastNonConfigurationInstances,  // ← NonConfigurationInstances 전달!
            config, referrer, voiceInteractor, window, activityConfigCallback,
            assistToken, shareableActivityToken);
    // ...
}
```

```java
// frameworks/base/core/java/android/app/Activity.java
final void attach(..., NonConfigurationInstances lastNonConfigurationInstances, ...) {
    // ...
    mLastNonConfigurationInstances = lastNonConfigurationInstances;
    // → 이것이 getLastNonConfigurationInstance()로 접근 가능
}
```

```kotlin
// androidx/activity/ComponentActivity.kt
// 새 Activity 초기화 시 ViewModelStore 복원
override fun onCreate(savedInstanceState: Bundle?) {
    // ComponentActivity의 내부에서 NonConfigurationInstances에서 ViewModelStore 추출
    val nc = lastNonConfigurationInstance as? NonConfigurationInstances
    if (nc != null) {
        mViewModelStore = nc.viewModelStore  // ← 기존 ViewModelStore 그대로 사용!
    }
    super.onCreate(savedInstanceState)
}
```

이것이 `ViewModel`이 구성 변경에서 살아남는 완전한 체인이다:

```
구성 변경 감지
  ↓
Activity.onRetainNonConfigurationInstance()
  → ComponentActivity.onRetainNonConfigurationInstance()
  → NonConfigurationInstances { viewModelStore = mViewModelStore }
  ↓
ActivityThread가 NonConfigurationInstances를 임시 보관
  (r.lastNonConfigurationInstances에 저장)
  ↓
Activity.onDestroy() 호출
  ↓
새 Activity 생성 (performLaunchActivity)
  → Activity.attach(..., lastNonConfigurationInstances, ...)
  ↓
ComponentActivity.onCreate()에서 복원
  → mViewModelStore = nc.viewModelStore ✅
```

### isChangingConfigurations — 일반 종료와 구성 변경 구분

```kotlin
// 일반 finish()와 구성 변경으로 인한 재생성을 구분하는 방법
override fun onDestroy() {
    super.onDestroy()
    if (isChangingConfigurations) {
        // 구성 변경으로 인한 재생성 → ViewModel은 살아남음
        Log.d(TAG, "재생성 중 - ViewModel 유지됨")
    } else {
        // 진짜 종료 → ViewModel.onCleared() 호출됨
        Log.d(TAG, "완전 종료 - ViewModel 제거됨")
    }
}
```

```java
// frameworks/base/core/java/android/app/Activity.java
public boolean isChangingConfigurations() {
    return mChangingConfigurations;
}
// mChangingConfigurations는 handleRelaunchActivity에서 true로 설정됨
```

---

## 💻 실험으로 확인하기

### 화면 회전으로 재생성 관찰

```bash
# 화면 회전 시 액티비티 재생성 이벤트 확인
adb logcat -b events | grep -E "am_on_create|am_on_destroy|configuration"

# 강제로 화면 방향 변경
adb shell settings put system accelerometer_rotation 0
adb shell settings put system user_rotation 1  # 90도 회전
adb shell settings put system user_rotation 0  # 원래대로
```

### "Don't keep activities" 활성화로 ViewModel 동작 확인

```bash
# 개발자 옵션에서 활동 유지 안 함 활성화 (프로세스 사망이 아닌 Activity 재생성)
adb shell settings put global always_finish_activities 1

# 홈 버튼 눌렀다가 앱 복귀 시: savedInstanceState는 있으나 ViewModel은 살아있음
# (configChange가 아니라 Activity stop 후 재생성이므로)

# 원복
adb shell settings put global always_finish_activities 0
```

### NonConfigurationInstances 타이밍 확인

```bash
# Perfetto로 RELAUNCH_ACTIVITY 메시지 처리 시점 확인
adb shell perfetto -o /data/misc/perfetto-traces/config_change.trace -t 5s \
  sched freq am wm gfx

# 화면 회전 후 트레이스 분석
adb pull /data/misc/perfetto-traces/config_change.trace
# ui.perfetto.dev에서 activityDestroy → activityCreate 슬라이스 간격 확인
```

---

## ⚡ 성능 임팩트

```
구성 변경 재생성 비용:
  onDestroy + onCreate 전체 싸이클: ~30~200ms
  레이아웃 인플레이션 재실행:       ~10~50ms
  ViewModel 복원 (NonConfigurationInstance):  ~0.1ms (참조만 전달)
  RecyclerView Adapter 재설정:       어댑터 복잡도에 따라

configChanges로 재생성 막았을 때:
  onConfigurationChanged 처리 (최소): ~1~5ms
  → 하지만 레이아웃 재구성 안 하면 UI 버그 가능

ViewModel 저장 비용:
  ViewModelStore 자체: 참조만 보관, 추가 직렬화 없음
  → 대용량 데이터를 ViewModel에 두는 것은 메모리 문제이지 속도 문제가 아님

주의: Fragment transaction이 있는 경우
  재생성 시 Fragment Manager도 상태 복원
  Fragment별 onCreateView 재호출 → 추가 시간
```

---

## 🤔 트레이드오프

```
재생성 방식 (기본):
  ✅ 새 구성에 맞는 리소스 자동 반영 (레이아웃, 문자열 등)
  ✅ 상태 관리 오류 가능성 낮음 (항상 새 객체)
  ❌ 재생성 비용 (레이아웃 인플레이션 등)
  ❌ 뷰 상태 복원 로직 필요 (savedInstanceState 또는 ViewModel)

configChanges 직접 처리:
  ✅ 재생성 비용 제거
  ✅ 전환 애니메이션 끊김 없음
  ❌ onConfigurationChanged에서 모든 리소스 갱신 직접 구현
  ❌ 구현 실수 시 UI가 구버전 리소스를 계속 사용
  ❌ 새 구성 항목이 추가될 때 목록 유지 필요

ViewModel + 재생성 (권장):
  ✅ 재생성의 자동 리소스 반영 이점
  ✅ 데이터 레이어는 ViewModel에 보존 (재로딩 불필요)
  ✅ UI 상태는 savedInstanceState로 가볍게 복원
  ❌ ViewModel/savedInstanceState 이중 구조 이해 필요
```

---

## 📌 핵심 정리

```
구성 변경 흐름:
  Configuration 변경 감지 (WindowManager/AMS)
  → configChanges 비교: 선언됨? onConfigurationChanged만
                        미선언?  relaunchActivityLocked()
  → RELAUNCH_ACTIVITY 메시지 → H 핸들러
  → onRetainNonConfigurationInstance() 호출 (객체 보존)
  → onDestroy() → 새 Activity onCreate()
  → attach()로 NonConfigurationInstances 전달
  → ComponentActivity에서 ViewModelStore 복원

ViewModel 생존 이유:
  ViewModelStore → NonConfigurationInstances → ActivityThread 임시 보관
  → 새 Activity.attach() → 복원
  구성 변경은 NonConfigurationInstances 보존, 일반 종료는 보존 안 함

isChangingConfigurations:
  true: 구성 변경으로 인한 재생성 (ViewModel 생존)
  false: 완전 종료 (ViewModel.onCleared() 호출)

configChanges 선언 시 주의사항:
  선언한 구성 변경은 개발자가 onConfigurationChanged에서 직접 처리
  미선언 구성이 발생하면 재생성 여전히 발생
  API 13+: orientation + screenSize 묶음 필요
```

---

## 🤔 생각해볼 문제

**Q1.** `ViewModel`이 구성 변경에서 살아남는다면, 왜 `ViewModel`에 `Context`(특히 Activity Context)를 저장하면 안 되는가?

> 💡 **해설**: `ViewModel`은 `NonConfigurationInstances`를 통해 구성 변경 후에도 보존된다. 이 말은 구형 `Activity` 인스턴스가 소멸된(`onDestroy()` 호출) 후에도 `ViewModel`은 여전히 살아있다는 뜻이다. 만약 `ViewModel`이 구형 `Activity` 참조를 들고 있다면, 그 `Activity`는 GC에 의해 회수되어야 함에도 `ViewModel` → `Activity` 참조 체인 때문에 살아남는다. 이 상태에서 새 `Activity`가 생성되어 두 인스턴스가 메모리에 동시에 존재하게 되고, 이는 Activity Context 누수다. Activity는 Window, View 트리, Drawable, Bitmap 등 상당한 메모리를 붙들고 있으므로 누수 하나가 큰 메모리 문제로 이어진다. `AndroidViewModel`이 `Application` Context만 전달받는 이유가 바로 이것이다.

**Q2.** `savedInstanceState`와 `ViewModel`은 어떤 상황에서 각각 사용해야 하는가?

> 💡 **해설**: 두 메커니즘은 다른 시나리오를 다룬다. `ViewModel`은 구성 변경(화면 회전 등)에서 데이터를 유지하지만, **프로세스가 LMK에 의해 죽으면 함께 소멸**된다. `savedInstanceState`는 반대로 프로세스가 죽은 후 앱을 다시 열었을 때(`Bundle`을 Parcel로 직렬화해 디스크에 보존)도 상태를 복원할 수 있다. 단, Bundle 크기 제한(약 1MB)이 있으므로 대용량 데이터는 불가능하다. 실무 패턴: UI 상태(스크롤 위치, 선택된 탭 인덱스 등 경량 상태)는 `savedInstanceState`, 비즈니스 데이터와 네트워크 결과는 `ViewModel`, 앱 재시작 후 유지되어야 하는 중요 데이터는 Room DB나 DataStore에 저장한다.

**Q3.** `android:configChanges="orientation|screenSize"`를 선언하고 `onConfigurationChanged()`를 비워두면 어떤 일이 벌어지는가?

> 💡 **해설**: 비워두면 `super.onConfigurationChanged(newConfig)`만 호출되고 끝난다. 직접적인 크래시는 발생하지 않는다. 하지만 현상은 다음과 같다. 첫째, 레이아웃 XML에 `layout-land/`나 `layout-sw600dp/` 같은 구성별 리소스가 있어도 새 것으로 교체되지 않아 가로 화면에서도 세로용 레이아웃이 그대로 표시된다. 둘째, `TextView`에 표시되는 문자열이 로케일에 따라 달라져야 한다면(예: 날짜 형식, RTL 언어) 언어를 바꿔도 갱신되지 않는다. 셋째, View의 크기나 위치가 새 화면 크기에 자동 조정되지 않아 UI가 잘리거나 공백이 생긴다. 결론적으로 "재생성을 막겠다"는 결정은 모든 구성 변경에 대한 UI 갱신 책임을 개발자가 떠안는다는 의미다. 이 코드를 유지보수하기 어렵기 때문에 일반적으로는 기본 재생성 방식 + `ViewModel`을 사용하는 것이 권장된다.

---

<div align="center">

**[⬅️ 이전: 생명주기 콜백의 출처](./03-lifecycle-callback-origin.md)** | **[다음: 프로세스 사망과 복원 ➡️](./05-process-death-restore.md)**

</div>
