# 프로세스 사망과 복원 — savedInstanceState의 한계

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- 백그라운드 앱이 LMK에 의해 정확히 언제 죽는가?
- 프로세스가 죽은 뒤 사용자가 앱을 다시 열면 어떤 복원 흐름이 일어나는가?
- `onSaveInstanceState()`는 정확히 언제, 어느 생명주기 콜백 사이에 호출되는가?
- "Don't keep activities" 개발자 옵션으로 이 시나리오를 재현하는 방법은?
- `savedInstanceState`의 크기 제한과 Bundle의 제약은 무엇인가?

---

## 🔍 왜 이게 존재하는가

안드로이드는 **앱이 언제든 죽을 수 있는 환경**이다. 전화가 오거나, RAM이 부족하거나, 사용자가 수십 분 다른 앱을 쓰다 돌아오면 내 앱의 프로세스는 이미 사라져 있을 수 있다. 이건 버그가 아니라 설계다.

문제는 사용자 경험이다. 사용자가 쇼핑 앱에서 상품을 비교하다 잠깐 카카오톡을 확인하고 돌아왔더니 장바구니가 비어있다면? 사용자는 앱이 "고장났다"고 느낀다. `savedInstanceState`는 바로 이 시나리오를 위해 존재한다. 앱 프로세스가 죽어도, 시스템이 UI 상태를 대신 보관하고 복원할 수 있게 하는 메커니즘이다.

---

## 😱 흔한 오해

### Before: "백그라운드로 나가면 onDestroy가 호출된다"

```kotlin
// ❌ 잘못된 이해
override fun onDestroy() {
    super.onDestroy()
    // 여기서 모든 정리 작업을 한다
    // → 프로세스가 LMK로 죽으면 onDestroy는 호출되지 않는다
    // → 백그라운드 진입 시 onStop까지만 보장됨
}

// ✅ 올바른 이해
override fun onStop() {
    super.onStop()
    // 중요한 상태 저장은 여기서 (onDestroy보다 신뢰성 높음)
    // 하지만 onStop도 프로세스 강제 종료 시 호출 안 될 수 있음
}

override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    // UI 상태 저장 — 이게 가장 신뢰할 수 있는 저장 지점
    outState.putInt("scroll_position", recyclerView.computeVerticalScrollOffset())
}
```

### Before: "savedInstanceState로 모든 상태를 저장할 수 있다"

```kotlin
// ❌ 잘못된 사용
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    // 큰 데이터를 Bundle에 직렬화
    outState.putSerializable("large_list", ArrayList(items))  // 수백 개 항목
    outState.putByteArray("image_data", bitmap.toByteArray())  // 이미지 바이트
    // → TransactionTooLargeException 발생 가능
}
```

---

## ✨ 올바른 이해

### 세 가지 종료 시나리오

```
1. 구성 변경 재생성 (화면 회전 등)
   - onSaveInstanceState 호출: ✅
   - savedInstanceState 복원: ✅
   - ViewModel 보존: ✅
   - onDestroy 호출: ✅ (재생성 전)

2. 프로세스 사망 (LMK 또는 시스템 결정)
   - onSaveInstanceState 호출: ✅ (백그라운드 진입 시 이미 호출됨)
   - savedInstanceState 복원: ✅ (시스템이 보관)
   - ViewModel 보존: ❌ (프로세스와 함께 소멸)
   - onDestroy 호출: ❌ (호출 보장 없음)

3. 사용자 명시적 종료 (back 버튼, finish())
   - onSaveInstanceState 호출: ❌ (시스템이 불필요하다고 판단)
   - savedInstanceState 복원: ❌
   - ViewModel 보존: ❌
   - onDestroy 호출: ✅
```

---

## 🔬 내부 동작 원리

### LMK가 앱을 죽이는 시점 (Ch3-05 연결)

LMK(Low Memory Killer)는 커널의 메모리 압박 상황에서 `oom_adj` 값이 높은 프로세스부터 종료한다.

```
oom_adj 값과 프로세스 등급:
  -17: 시스템 프로세스 (절대 종료 불가)
    0: Foreground (실행 중인 앱, 화면에 보임)
  100: Visible (포그라운드는 아니지만 화면에 보임, 예: 다이얼로그 뒤)
  200: Service (서비스 실행 중)
  300: Home app
  400: Previous app (직전 앱, 빠른 전환 고려해 우선 보존)
  500: Cached (백그라운드, 언제든 종료 가능)
  900: Cached empty (컴포넌트 없는 빈 프로세스)

LMK 동작:
  메모리 부족 → oom_adj 높은 순서로 종료
  cached 앱들이 가장 먼저 희생됨
  onDestroy 호출 없이 SIGKILL로 즉시 종료
```

```bash
# 현재 앱의 oom_adj 확인
adb shell cat /proc/$(adb shell pidof com.example.app)/oom_adj
# 또는
adb shell dumpsys activity processes | grep "com.example.app" -A 3
```

### onSaveInstanceState 호출 시점의 변천사

이 부분은 Android 버전에 따라 **보장 범위가 달라졌다**. 정확히 아는 것이 중요하다.

```
Android 2.x ~ Android P (API 1~27):
  onSaveInstanceState 호출 시점: onPause() 이전
  → 이론적으로 매우 이르게 호출
  → 하지만 실제 onStop 이전에는 항상 호출됨

Android P (API 28):
  onSaveInstanceState 호출 시점: onStop() 이후로 변경
  → "stopped 상태 이후에 상태 저장"이라는 직관에 맞게 수정

Android Q+ (API 29+):
  onStop()과 onSaveInstanceState() 순서 보장:
  "onStop() 이후, 다음 onStart() 이전"이 정확한 표현
  실제로는 onStop() 직후 호출됨

현재 (Android 14 기준):
  정확한 순서: onCreate → onStart → onResume → onPause → onStop → onSaveInstanceState
  → onStop 직후 호출
  → onDestroy 이전
```

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private void handleStopActivity(ActivityClientRecord r, ...) {
    // onStop 호출
    performStopActivityInner(r, stopInfo, true /* saveState */, ...);
    // saveState=true이면 내부에서 callActivityOnSaveInstanceState 호출
}

// Activity.java
void performStop(boolean preserveWindow, String reason) {
    // ...
    mInstrumentation.callActivityOnStop(this);
    // onStop() 호출

    // P 이전: onSaveInstanceState가 onStop 이전 어딘가에서 호출됨
    // P 이후: 여기서 명시적으로 호출
}
```

### savedInstanceState 복원 흐름

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    // ...
    // r.state = 이전에 저장된 savedInstanceState Bundle
    mInstrumentation.callActivityOnCreate(activity, r.state);
    // → Activity.onCreate(savedInstanceState) 호출
    // savedInstanceState가 null이 아니면 복원 시나리오
}
```

```kotlin
// 개발자 코드
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    if (savedInstanceState != null) {
        // 복원 시나리오: 프로세스 사망 후 재시작 또는 구성 변경
        val scrollPos = savedInstanceState.getInt("scroll_position", 0)
        // 뷰 복원
    } else {
        // 최초 실행: 깨끗한 상태
    }
}
```

### savedInstanceState가 시스템에 저장되는 경로

```
Activity.onSaveInstanceState(outState)
  ↓ (개발자가 Bundle에 상태 저장)
ActivityThread.callActivityOnSaveInstanceState()
  ↓
outState (Bundle) → Parcel로 직렬화
  ↓
AMS에 Binder로 전달 또는 ActivityClientRecord.state에 저장
  ↓
프로세스가 죽어도 AMS(system_server)는 살아있으므로 Bundle 보존
  ↓
사용자가 앱을 다시 열면
AMS가 ActivityRecord에서 state Bundle 꺼냄
  → ActivityClientRecord.state에 담아 전달
  → performLaunchActivity에서 r.state로 활용
```

`system_server`는 앱 프로세스와 독립적으로 살아있다. 앱 프로세스가 죽어도 `system_server`의 `ActivityRecord`에 저장된 Bundle은 살아남는다. 이것이 복원이 가능한 근본 이유다.

### "Don't keep activities"로 시나리오 재현

```bash
# 개발자 옵션 "활동 유지 안 함" 활성화
adb shell settings put global always_finish_activities 1

# 이 옵션 활성화 시:
# 앱을 홈 버튼으로 나가면 → onPause → onSaveInstanceState → onStop → onDestroy 즉시 호출
# 앱으로 돌아오면 → 새 Activity 생성 (savedInstanceState 있음)
# ViewModel은 살아있음 (프로세스 사망이 아니라 Activity 재생성이므로)

# 원복
adb shell settings put global always_finish_activities 0

# 진짜 프로세스 사망 시뮬레이션
adb shell am kill com.example.app
# → 이후 앱 열면: 새 프로세스 + savedInstanceState 복원 + ViewModel 없음
```

### savedInstanceState의 크기 제한

```java
// Binder 트랜잭션 크기 제한: ~1MB
// Bundle → Parcel 직렬화 후 Binder로 전달되므로 이 제한 적용

// frameworks/base/core/java/android/os/Binder.java
// MAX_IPC_SIZE = 1MB (정확히는 1,048,576 바이트)
// 하지만 여러 Bundle이 같은 트랜잭션에 포함되므로
// 실제 안전한 savedInstanceState 크기: ~50KB~100KB 권장

// 초과 시 예외
// android.os.TransactionTooLargeException: data parcel size XXX bytes
```

```kotlin
// ❌ 위험한 패턴
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putParcelableArrayList("items", largeList)  // 수백~수천 개 항목
    // TransactionTooLargeException 위험
}

// ✅ 안전한 패턴
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    // 최소한의 상태만 저장: ID, 인덱스, 스크롤 위치 등
    outState.putString("selected_id", selectedItem?.id)
    outState.putInt("scroll_position", layoutManager.findFirstVisibleItemPosition())
    // 실제 데이터는 ViewModel + Room에서 복원
}
```

Bundle에 저장 가능한 타입:
- 원시 타입 및 배열 (int, long, float, boolean, String 등)
- `Parcelable` 구현 객체
- `Serializable` 구현 객체 (느림, 권장 안 함)
- Bundle 중첩

Bitmap, 대용량 ByteArray, 복잡한 객체 그래프는 Bundle에 직접 저장하면 안 된다.

---

## 💻 실험으로 확인하기

### 프로세스 사망 시뮬레이션 실험

```bash
# 1단계: 앱 실행 후 상태 입력 (텍스트 필드, 스크롤 등)
# 2단계: 홈 버튼으로 백그라운드 이동 (onSaveInstanceState 호출됨)
# 3단계: 프로세스 강제 종료
adb shell am kill com.example.app

# 4단계: 앱 아이콘으로 재시작 (Recents가 아닌 새 launch)
adb shell am start -n com.example.app/.MainActivity

# → savedInstanceState가 있으면 상태 복원됨
# → ViewModel은 없음 (프로세스 새로 시작)

# 5단계: Recents에서 앱 탭 vs 아이콘에서 앱 탭 차이 확인
# Recents: AMS가 태스크 스택 유지 → savedInstanceState 복원 경로
# 아이콘: 새 Intent → 새 태스크 가능성 (launchMode에 따라)
```

### onSaveInstanceState 호출 시점 로그 추가

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    Log.d("Lifecycle", "onSaveInstanceState: ${Thread.currentThread().name}")
    // main 스레드에서 호출됨 확인
}
```

```bash
# 로그 확인
adb logcat | grep "Lifecycle"
```

### Bundle 크기 측정

```kotlin
// 저장하기 전 Bundle 크기 측정
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putParcelableArrayList("data", myList)

    // Bundle을 Parcel로 변환해 크기 측정
    val parcel = Parcel.obtain()
    outState.writeToParcel(parcel, 0)
    val size = parcel.dataSize()
    parcel.recycle()
    Log.d("BundleSize", "savedInstanceState size: $size bytes")
}
```

---

## ⚡ 성능 임팩트

```
프로세스 사망 후 재시작 비용 (Cold start):
  Zygote fork:          ~10~30ms
  bindApplication:      ~50~200ms
  Activity onCreate:    ~10~50ms
  savedInstanceState 복원: ~1~5ms (Bundle 역직렬화)
  ViewModel 재생성 + 데이터 재로딩: 앱 로직에 따라 수백ms~수초

"Don't keep activities" 상태 (Activity 재생성):
  onSaveInstanceState → onStop → onDestroy: ~10~30ms
  재시작 시 복원: ~10~50ms
  ViewModel 보존이므로 데이터 재로딩 없음

savedInstanceState Bundle 직렬화 비용:
  소량 데이터 (< 10KB): ~0.1ms
  중량 데이터 (100KB): ~5~10ms
  초대량 (500KB+): TransactionTooLargeException 위험
  → 경량 유지 필수
```

---

## 🤔 트레이드오프

```
savedInstanceState:
  ✅ 프로세스 사망 후에도 복원 가능
  ✅ 시스템이 자동으로 관리
  ✅ 직렬화 가능한 모든 타입 지원
  ❌ ~1MB 크기 제한 (실질적으로 ~50KB 권장)
  ❌ 직렬화/역직렬화 CPU 비용
  ❌ 복잡한 객체 그래프 저장 불가

ViewModel + Room (SavedStateHandle):
  ✅ 대용량 데이터 처리 가능 (DB에 저장)
  ✅ 구성 변경 + 프로세스 사망 모두 대응
  ✅ ViewModel.SavedStateHandle로 Bundle 한계 내에서 자동 처리
  ❌ 데이터베이스 읽기 시간 필요 (백그라운드 처리 필수)
  ❌ 추가 레이어 (복잡성 증가)

DataStore / SharedPreferences:
  ✅ 앱 삭제 전까지 영구 저장
  ❌ 사용자가 명시적으로 지워야 함
  ❌ 임시 UI 상태 저장에는 과도한 방식
```

---

## 📌 핵심 정리

```
프로세스 사망 시나리오:
  백그라운드 → oom_adj 상승 → 메모리 부족 → LMK가 SIGKILL
  → onDestroy 호출 없음
  → onSaveInstanceState는 이미 onStop 시점에 호출됨

savedInstanceState 경로:
  onSaveInstanceState(outState) → Bundle → Parcel → AMS에 보관
  → 프로세스 재시작 → performLaunchActivity(r.state) → onCreate(bundle)

onSaveInstanceState 호출 시점:
  Android 28+: onStop() 직후
  Android 27 이전: onStop() 이전 어딘가 (보장 범위 다름)

"Don't keep activities" 옵션:
  always_finish_activities = 1
  홈 버튼 시 즉시 onDestroy → savedInstanceState 복원 테스트 가능
  진짜 프로세스 사망과 다름 (ViewModel 살아있음)

savedInstanceState 제약:
  크기: ~1MB Binder 트랜잭션 한계, 실질적으로 50KB 이하 권장
  타입: Parcelable, 원시 타입, String만 적합
  Bitmap / 대용량 객체: 절대 저장 금지
```

---

## 🤔 생각해볼 문제

**Q1.** 사용자가 앱을 Recents(최근 앱 목록)에서 완전히 스와이프해 닫으면 `onSaveInstanceState`가 호출되는가? 그 이유는 무엇인가?

> 💡 **해설**: 호출되지 않는다. Recents에서 스와이프해 닫는 것은 사용자가 "이 앱을 의도적으로 종료한다"는 명시적인 행동이다. AMS는 이를 사용자 의도로 해석해 태스크를 완전히 제거한다. `onSaveInstanceState`는 "예기치 않은 종료에서 상태를 보존하기 위한" 메커니즘이기 때문에, 사용자가 의도적으로 종료하는 경우에는 호출되지 않는다. `finish()`를 명시적으로 호출해도 마찬가지다. `onStop()`과 `onDestroy()`는 호출되지만 `onSaveInstanceState`는 시스템이 상태 보존이 필요 없다고 판단해 건너뛴다. 따라서 "이 앱을 닫았다가 다시 열면" 초기 상태(`savedInstanceState == null`)로 시작된다.

**Q2.** `onSaveInstanceState`에서 `EditText`의 텍스트를 저장하지 않아도 자동으로 복원되는 이유는 무엇인가? 항상 그런가?

> 💡 **해설**: `EditText`는 `View.onSaveInstanceState()`를 자체 구현하고 있다. 모든 뷰는 `id`가 있을 경우 `ActivityThread`가 내부적으로 `Activity.onSaveInstanceState()` 실행 시 뷰 계층 전체를 순회하며 각 뷰의 `onSaveInstanceState()`를 호출해 그 결과를 Bundle에 저장한다. 복원 시에도 반대로 뷰 계층을 순회하며 `onRestoreInstanceState()`를 호출한다. `super.onSaveInstanceState(outState)`를 호출해야 하는 이유가 바로 이것이다. 단, 조건이 있다: 뷰에 `android:id`가 반드시 설정되어야 한다. `id`가 없는 뷰는 시스템이 식별할 수 없어 상태 저장에서 제외된다. 또한 `android:saveEnabled="false"`를 설정하면 뷰 자체 저장을 비활성화할 수 있다.

**Q3.** `SavedStateHandle`은 `savedInstanceState`와 어떻게 연결되며, 기존 방식보다 어떤 점이 나은가?

> 💡 **해설**: `SavedStateHandle`은 Jetpack의 `ViewModel`에 `savedInstanceState`의 기능을 통합한 래퍼다. 내부적으로 `SavedStateRegistry`를 통해 `Activity`의 `onSaveInstanceState`/`onRestoreInstanceState` 사이클에 자동으로 참여한다. `ViewModel`이 `SavedStateHandle`을 가지면 해당 핸들의 데이터가 Activity의 Bundle에 포함돼 저장되고, 프로세스 재시작 후에도 ViewModel 생성 시 복원된다. 기존 방식 대비 장점: 첫째, `Activity.onSaveInstanceState()`를 오버라이드하지 않고 ViewModel 안에서 상태 저장 로직을 캡슐화할 수 있다. 둘째, `ViewModel`이 직접 자신의 상태를 관리해 `Activity`와의 결합도를 낮춘다. 단, Bundle 크기 제한은 동일하게 적용되므로 대용량 데이터는 여전히 Room이나 DataStore를 사용해야 한다.

---

<div align="center">

**[⬅️ 이전: 구성 변경과 재생성](./04-config-change-recreate.md)** | **[다음: Context의 실체 ➡️](./06-context-truth.md)**

</div>
