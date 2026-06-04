# 멀티 프로세스 앱 — android:process의 함정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `android:process` 속성은 정확히 어떻게 동작하는가?
- 별도 프로세스에서 Application 인스턴스가 새로 만들어진다는 것이 왜 문제인가?
- "같은 앱인데도 Binder를 거쳐야 한다"는 말이 무슨 의미인가?
- 멀티 프로세스로 메모리를 늘릴 수 있다는 것은 사실인가, 착각인가?
- 멀티 프로세스를 진짜로 써야 하는 상황은 어떤 경우인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 하나의 프로세스에 모든 것을 넣는 것의 한계

안드로이드 앱은 기본적으로 단일 프로세스에서 실행된다. 하지만 일부 상황에서 컴포넌트를 별도 프로세스에 격리할 필요가 있다.

```
멀티 프로세스가 필요한 상황들:
  1. 크래시 격리: WebView나 특정 라이브러리가 크래시를 일으켜도
                  메인 프로세스는 살아남아야 할 때
  2. 메모리 한도 우회: 앱 프로세스당 힙 한도(통상 256~512MB)를
                       여러 프로세스로 나눠 더 많은 메모리 사용 시
  3. 지속성: 백그라운드 서비스가 메인 앱이 종료돼도 계속 살아야 할 때
  4. 보안 격리: 특정 컴포넌트(암호화 처리 등)를 완전히 격리된 환경에서 실행

하지만 이 결정에는 심각한 함정들이 따라온다.
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "싱글톤으로 앱 전역 상태를 관리한다"

```kotlin
// ❌ 멀티 프로세스에서 깨지는 패턴
object UserRepository {
    private var currentUser: User? = null

    fun setUser(user: User) {
        currentUser = user
    }

    fun getUser(): User? = currentUser
}

// 메인 프로세스 (com.example.myapp):
// UserRepository.setUser(user) 호출 → currentUser에 값 설정

// 별도 프로세스 (com.example.myapp:service):
// UserRepository.getUser() 호출 → null! (다른 힙, 다른 인스턴스)
```

```xml
<!-- AndroidManifest.xml -->
<service
    android:name=".MyBackgroundService"
    android:process=":service" />
<!-- 이 서비스는 com.example.myapp:service 프로세스에서 실행됨 -->
<!-- 그 프로세스의 UserRepository.currentUser는 항상 null -->
```

### Before: "멀티 프로세스로 앱 메모리 한도를 늘릴 수 있다"

```
❌ 잘못된 기대:
  메인 프로세스: 512MB 힙 한도
  별도 프로세스: 512MB 힙 한도
  → 총 1024MB 사용 가능 (!)

✅ 실제:
  각 프로세스는 별도 힙을 가짐 → 맞음
  하지만 각 프로세스가 공유 메모리(Zygote CoW) + 자기 힙을 점유
  → 총 메모리 사용량이 오히려 증가
  → 기기 전체 RAM이 한정되어 있으므로 LMK가 더 적극적으로 킬
  → 앱이 전체적으로 더 빨리 죽음
```

---

## ✨ 올바른 이해와 사용

```
android:process 속성의 의미:

  android:process=":service"     (콜론으로 시작)
    → com.example.myapp:service 프로세스
    → 앱 전용 프로세스 (다른 앱과 공유 불가)

  android:process="com.example.shared"  (전체 이름)
    → com.example.shared 프로세스
    → 같은 UID를 가진 다른 앱과 공유 가능

각 프로세스는:
  - 완전히 독립된 JVM 힙
  - 별도 Application 인스턴스 (Application.onCreate 다시 호출)
  - 별도 static 변수, 싱글톤
  - 프로세스 간 통신은 반드시 IPC (Binder 등)

핵심 원칙:
  "같은 앱의 다른 프로세스 = 다른 앱과 통신하는 것과 동일"
```

---

## 🔬 내부 동작 원리

### 1. android:process 속성이 프로세스 생성에 미치는 영향

AMS는 컴포넌트를 시작할 때 해당 컴포넌트의 `android:process` 속성을 확인하고, 해당 프로세스가 없으면 Zygote에 fork를 요청한다.

```java
// frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

// 컴포넌트 시작 시 프로세스 확인
ProcessRecord app = getProcessRecordLocked(processName, info.uid);
if (app == null || app.thread == null) {
    // 해당 프로세스가 없거나 죽어있으면 새로 시작
    startProcessLocked(processName, info, ...);
    // → Zygote.forkAndSpecialize 요청
    // → 새 프로세스에서 Application.onCreate 호출
    // → 해당 컴포넌트 시작
}
```

```xml
<!-- 예시: 컴포넌트별 프로세스 지정 -->
<manifest package="com.example.myapp">

    <!-- 메인 프로세스: com.example.myapp -->
    <activity android:name=".MainActivity" />

    <!-- 별도 프로세스: com.example.myapp:push -->
    <service
        android:name=".PushService"
        android:process=":push" />

    <!-- 별도 프로세스: com.example.myapp:webview -->
    <activity
        android:name=".WebViewActivity"
        android:process=":webview" />

</manifest>
```

이 앱을 실행하면:
- 메인 앱 실행: `com.example.myapp` 프로세스 생성, Application.onCreate 호출
- PushService 시작: `com.example.myapp:push` 프로세스 생성, Application.onCreate 다시 호출
- WebViewActivity 실행: `com.example.myapp:webview` 프로세스 생성, Application.onCreate 세 번째 호출

### 2. 프로세스 간 통신 — Binder IPC

같은 앱이라도 서로 다른 프로세스에서 실행 중이면 반드시 IPC가 필요하다.

```kotlin
// 서비스 정의 (별도 프로세스)
// IMyService.aidl
interface IMyService {
    int getUserCount();
    String getUserName(int userId);
}

// MyService.kt (com.example.myapp:service 프로세스)
class MyService : Service() {
    private val binder = object : IMyService.Stub() {
        override fun getUserCount(): Int = userDatabase.count()
        override fun getUserName(userId: Int): String = userDatabase.getName(userId)
    }
    override fun onBind(intent: Intent): IBinder = binder
}

// MainActivity.kt (com.example.myapp 프로세스)
class MainActivity : AppCompatActivity() {
    private var myService: IMyService? = null

    private val connection = object : ServiceConnection {
        override fun onServiceConnected(name: ComponentName, service: IBinder) {
            // Binder IPC를 통해 프록시 객체 획득
            myService = IMyService.Stub.asInterface(service)
        }
        override fun onServiceDisconnected(name: ComponentName) {
            myService = null
        }
    }

    fun getCount() {
        // 이 호출은 Binder IPC를 통해 :service 프로세스로 전달됨
        // 메서드 호출처럼 보이지만 프로세스 경계를 넘는 IPC
        val count = myService?.getUserCount()  // ~0.1~1ms 소요
    }
}
```

### 3. 각 프로세스의 메모리 현황

멀티 프로세스가 총 메모리를 어떻게 증가시키는지 실제 수치로 확인할 수 있다.

```bash
# 멀티 프로세스 앱의 각 프로세스 메모리 확인
adb shell dumpsys meminfo com.example.myapp
adb shell dumpsys meminfo com.example.myapp:service
adb shell dumpsys meminfo com.example.myapp:push

# 각 프로세스마다:
# Private Dirty: ~30~60MB (앱 전용 물리 메모리)
# Shared Dirty:  ~20~40MB (Zygote CoW 공유, 하지만 기여분만큼 계산)
# PSS Total:     ~50~100MB per process

# 세 프로세스를 합산하면:
# 총 PSS ≈ 150~300MB
# 단일 프로세스였다면: ~80~150MB
# → 멀티 프로세스로 총 메모리 사용량 증가
```

```bash
# 전체 앱 관련 프로세스 목록
adb shell ps -A | grep com.example.myapp
# u0_a152  10234  581  ...  com.example.myapp
# u0_a152  10891  581  ...  com.example.myapp:service
# u0_a152  11023  581  ...  com.example.myapp:push
# 모두 Zygote(PID 581)의 자식
```

### 4. Application.onCreate에서 현재 프로세스 이름 확인

멀티 프로세스 앱에서 Application.onCreate는 각 프로세스마다 호출되므로, 현재 어느 프로세스인지에 따라 초기화를 달리해야 한다.

```kotlin
class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        val processName = getCurrentProcessName()

        when {
            processName == packageName -> {
                // 메인 프로세스에서만 수행할 초기화
                initAnalytics()
                initNetworkClient()
                initDatabase()
            }
            processName == "$packageName:push" -> {
                // 푸시 프로세스에서만 수행할 초기화
                initPushHandling()
                // analytics, DB 초기화 불필요 → 메모리 절약
            }
            processName == "$packageName:webview" -> {
                // WebView 프로세스에서만 수행할 초기화
                initWebViewSandbox()
                // 여기서 DB 초기화하면 낭비 + 위험
            }
        }
    }

    private fun getCurrentProcessName(): String? {
        // Android 9+ (API 28+)
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            return getProcessName()
        }
        // 하위 버전: /proc/self/cmdline 읽기
        return try {
            val cmdline = File("/proc/self/cmdline").readText().trim(' ')
            cmdline.ifEmpty { null }
        } catch (e: Exception) {
            null
        }
    }
}
```

### 5. 실제 사용 사례와 권장 패턴

```kotlin
// 사용 사례 1: WebView 크래시 격리
// WebView 프로세스가 크래시해도 메인 앱은 영향 없음
// Android 8.0+에서는 WebView 자체가 별도 프로세스 지원

// AndroidManifest.xml
// <activity android:name=".WebActivity" android:process=":webview" />

// 사용 사례 2: 장시간 실행 백그라운드 서비스
// 메인 앱이 종료돼도 서비스 프로세스는 별도 oom_adj로 관리됨
// 단, Android 8+ 이후 백그라운드 서비스 제한으로 효용 감소

// 사용 사례 3: 대용량 이미지/미디어 처리
// OOM이 발생해도 메인 프로세스 보호
// 하지만 현재는 이보다 WorkManager가 더 나은 대안

// ❌ 사용하면 안 되는 경우들:
// - "메모리를 늘리려고" (오히려 증가)
// - "스레드 경합을 줄이려고" (IPC 비용이 더 큼)
// - "격리가 멋있어 보여서" (복잡성만 증가)
```

---

## 💻 실험으로 확인하기

```bash
# 1. 멀티 프로세스 앱의 Application.onCreate 호출 횟수 확인
adb logcat -v time | grep "Application onCreate"
# 예상: 프로세스 수만큼 로그 출력

# 2. 프로세스 간 공유 메모리 현황
for pid in $(adb shell ps -A | grep com.example.myapp | awk '{print $2}'); do
    echo "=== PID $pid ==="
    adb shell cat /proc/$pid/status | grep -E 'Name|VmRSS|VmPSS'
done

# 3. Binder IPC 비용 측정 (프로세스 간 호출)
# /sys/kernel/debug/binder/stats에서 앱 관련 트랜잭션 확인
adb shell cat /sys/kernel/debug/binder/stats | grep -A 10 com.example.myapp

# 4. 각 프로세스의 oom_adj 확인
for pid in $(adb shell ps -A | grep com.example.myapp | awk '{print $2}'); do
    echo "PID $pid oom_adj: $(adb shell cat /proc/$pid/oom_adj)"
done
# 프로세스마다 다른 oom_adj 값을 가질 수 있음

# 5. 싱글톤이 프로세스별로 다름을 확인하는 테스트
# 메인 프로세스에서 SharedPreferences 쓰고
# 별도 프로세스에서 읽으면 → MODE_MULTI_PROCESS 필요하지만 이것도 deprecated
# → 대신 ContentProvider나 다른 IPC 메커니즘 사용해야 함
```

---

## ⚡ 성능 임팩트

```
Binder IPC 비용 (같은 기기 내 프로세스 간):
  단순 int 반환:           ~0.1~0.3ms
  작은 Parcelable 전달:    ~0.3~1ms
  대용량 데이터 (100KB):   ~5~20ms
  Bitmap 전달:             TransactionTooLargeException 위험

메서드 호출 비용 비교:
  동일 프로세스 내 메서드 호출: ~수십 ns
  Binder IPC (동일 기기):       ~수백 μs ~ 수 ms
  → IPC가 직접 호출보다 수천 배 느림

멀티 프로세스 오버헤드:
  프로세스당 추가 RAM:  ~30~60MB PSS
  프로세스당 추가 스레드: ~15~20개 (Binder 스레드 풀 등)
  콜드 스타트 지연:     각 프로세스 시작마다 ~100~300ms 추가

총평:
  프로세스 격리의 이점 > IPC 비용이 되는 경우에만 멀티 프로세스를 써야 함
  대부분의 경우 단일 프로세스 + 코루틴/스레드가 더 나음
```

---

## 🤔 트레이드오프

```
멀티 프로세스의 장점:
  ✅ 크래시 격리: 한 프로세스 크래시가 다른 프로세스에 영향 없음
  ✅ 메모리 격리: OOM이 한 프로세스에만 영향
  ✅ 보안 격리: SELinux 정책 분리 가능
  ✅ 독립적인 생명주기: 별도 oom_adj로 관리됨

멀티 프로세스의 단점:
  ❌ Application.onCreate 중복 호출 → 초기화 로직 복잡
  ❌ 싱글톤 패턴 무효 → 상태 공유 불가
  ❌ IPC 오버헤드 → 잦은 프로세스 간 통신 시 성능 저하
  ❌ 총 메모리 증가 → LMK가 더 적극적으로 킬
  ❌ 디버깅 복잡 → 여러 프로세스를 동시에 attach해야 함
  ❌ Android 8+ 제한으로 백그라운드 서비스 이점 줄어듦

권장 대안:
  크래시 격리    → ProcessPhoenix, uncaught exception handler
  백그라운드 작업 → WorkManager, JobScheduler
  메모리 최적화  → 힙 최적화, 이미지 캐싱, 메모리 프로파일링
  보안 격리      → Android의 앱 샌드박스 자체로 충분한 경우가 많음
```

---

## 📌 핵심 정리

```
android:process의 동작:
  ":이름"    → 앱 전용 별도 프로세스 (com.example.myapp:이름)
  "이름"     → 전체 프로세스 이름 (다른 앱과 공유 가능)
  지정 안 함 → 기본 메인 프로세스 (com.example.myapp)

멀티 프로세스의 핵심 함정:
  1. Application.onCreate가 프로세스마다 호출됨
  2. 싱글톤, static 변수가 프로세스마다 독립적으로 존재
  3. SharedPreferences 공유 불가 (MODE_MULTI_PROCESS deprecated)
  4. 같은 앱 내 통신도 Binder IPC 필요

메모리 현실:
  멀티 프로세스 = 각 프로세스의 RAM 사용량 합산
  Zygote CoW 이점이 있지만 프로세스마다 추가 힙 필요
  → 총 메모리는 대부분 증가

올바른 사용 시점:
  WebView 격리, 크래시 격리, 보안 민감 컴포넌트
  단순 메모리 절약·편의를 위한 목적은 부적절
```

---

## 🤔 생각해볼 문제

**Q1.** 메인 프로세스와 별도 프로세스가 동일한 파일 기반 SharedPreferences를 읽고 쓰면 어떤 문제가 발생하는가?

> 💡 **해설**
> SharedPreferences는 파일 기반 저장소(`/data/data/패키지명/shared_prefs/파일명.xml`)이며, 각 프로세스는 이 파일을 읽어 자체 메모리 캐시를 유지한다. 메인 프로세스에서 쓴 변경사항이 파일에 저장되더라도, 별도 프로세스의 메모리 캐시가 갱신되지 않아 읽기 결과가 오래된 값일 수 있다. `MODE_MULTI_PROCESS` 플래그가 있었지만 Android 6.0에서 deprecated됐으며 신뢰성도 낮다. 올바른 해결책은 ContentProvider를 IPC 레이어로 쓰거나, 멀티프로세스를 고려해 설계된 DataStore(Proto), 또는 Room과 같은 SQLite 기반 저장소를 사용하는 것이다. SQLite는 파일 레벨 잠금으로 멀티 프로세스 접근을 안전하게 처리한다.

**Q2.** Android Studio에서 멀티 프로세스 앱을 디버깅할 때 발생하는 특수한 어려움은 무엇이고, 어떻게 대응하는가?

> 💡 **해설**
> Android Studio의 디버거는 기본적으로 하나의 프로세스에만 attach된다. 멀티 프로세스 앱에서 별도 프로세스의 코드에 브레이크포인트를 걸면, 그 프로세스가 attach되지 않아 브레이크포인트가 걸리지 않는다. 대응 방법은 Run/Debug Configurations에서 "Attach Debugger to Android Process"를 사용해 원하는 프로세스에 수동으로 attach하는 것이다. Android Studio의 App Inspection, Profiler 등도 프로세스별로 독립적으로 사용해야 한다. 실무에서는 여러 logcat 필터를 프로세스별로 나눠 모니터링하거나, 각 프로세스를 별도 탭에서 추적하는 방식을 쓴다. 이런 복잡성 자체가 멀티 프로세스를 쉽게 선택해서는 안 되는 이유다.

**Q3.** 앱 내 여러 컴포넌트가 동일한 android:process를 지정하면 그 컴포넌트들은 항상 같은 프로세스에서 실행되는가?

> 💡 **해설**
> 동일한 프로세스 이름을 지정한 컴포넌트들은 같은 프로세스 이름의 인스턴스가 이미 실행 중이면 그 프로세스에서 실행된다. 하지만 그 프로세스가 죽어있다면 새 프로세스가 생성된다. 또한 같은 프로세스 이름이라도 UID가 다른 앱이 지정하면 실제로는 다른 프로세스다(프로세스 식별은 이름+UID 조합). 한 가지 중요한 엣지케이스는 `android:sharedUserId`를 사용하는 두 앱이 같은 프로세스 이름을 지정할 때인데, 이 경우 같은 UID를 공유하면 실제로 같은 프로세스에서 두 앱의 컴포넌트가 실행될 수 있다. 이 메커니즘은 시스템 앱에서 컴포넌트를 공유하는 데 쓰이지만, 일반 앱에서는 보안·유지보수 이유로 권장하지 않으며 `sharedUserId` 자체가 deprecated됐다.

---

<div align="center">

**[⬅️ 이전: Application 객체와 앱 생명](./03-application-and-app-life.md)** | **[다음: 백그라운드 실행 제한 ➡️](./05-background-restrictions.md)**

</div>
