# ANR 분석 — traces.txt에서 원인을 찾는 법

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `/data/anr/traces.txt`의 구조는 어떻게 되어 있고, 어디서부터 읽기 시작하는가?
- 메인 스레드 스택에서 lock contention, I/O 블로킹, 과도한 IPC를 어떻게 구별하는가?
- "held by" 패턴이란 무엇이며 데드락 진단에 어떻게 쓰이는가?
- Play Console의 ANR 리포트와 로컬 traces.txt의 차이는?

---

## 🔍 왜 이게 존재하는가

### ANR이 발생하는 순간

ANR(Application Not Responding)은 단순히 앱이 느린 게 아니다. 안드로이드 시스템이 *공식적으로* "이 앱은 응답하지 않는다"고 판정을 내리는 것이다.

```
ANR 발생 조건:
  입력 이벤트(터치/키보드): 메인 스레드가 5초 이상 처리 못 함
  브로드캐스트 리시버:      10초 이상 onReceive() 완료 못 함
  서비스:                   20초(포그라운드), 200초(백그라운드) 이상 시작 못 함

ANR 발생 시 AMS가 하는 일:
  1. /data/anr/traces.txt에 모든 프로세스의 스레드 스택 덤프
  2. "ANR in <package>" 다이얼로그 표시 (또는 자동 종료)
  3. 이벤트 로그에 am_anr 기록
  4. dropbox에 anr_<package>_<시간> 파일 생성
```

traces.txt는 ANR 발생 시점의 *스냅샷*이다. 메인 스레드가 어디서 멈췄는지, 어떤 락을 기다리는지, 다른 스레드가 무엇을 하는지가 모두 담겨 있다.

---

## 😱 흔한 오해

### Before: ANR 다이얼로그만 보고 포기

```
사용자 신고: "앱이 멈춰요"
개발자 반응: "재현이 안 돼서..."
              "특정 기기에서만 발생하는 것 같아서..."

놓친 것:
  traces.txt가 기기에 남아 있다
  Play Console ANR 리포트에 스택 트레이스가 있다
  → 재현 없이도 원인 특정 가능한 경우가 많다
```

### Before: 메인 스레드 스택을 맨 위만 본다

```java
// traces.txt에서 이것만 보고 판단하면 안 된다
"main" prio=5 tid=1 Blocked
  at java.lang.Object.wait(Native Method)

// 진짜 원인은 아래 "- waiting to lock" 와 "held by" 라인에 있다
```

---

## ✨ 올바른 접근

### traces.txt 수집

```bash
# 방법 1: adb로 직접 pull (root 또는 debug 기기)
adb shell cat /data/anr/traces.txt > traces.txt

# 방법 2: bugreport 안에 포함됨
adb bugreport bugreport.zip
# 압축 해제 후 FS/data/anr/ 에 traces.txt 존재

# 방법 3: Android Studio → Device File Explorer → /data/anr/

# 방법 4: 앱을 debug 빌드로 설치한 경우 /data/data/<package>/anr/

# ADB로 ANR 강제 유발 (테스트용)
# 앱을 포그라운드에 두고:
adb shell am hang
# 또는 앱 코드에서 의도적으로:
# Thread.sleep(10000) on main thread
```

---

## 🔬 내부 동작 원리

### traces.txt 전체 구조

```
----- pid 18742 at 2024-01-15 14:32:01.234567890+0900 -----
Cmd line: com.example.myapp
Build fingerprint: 'google/oriole/oriole:14/UQ1A.240105.004/11228894:user/release-keys'
ABI: 'arm64'
Build type: optimized
Zygote loaded classes=23914 post zygote classes=2134

DALVIK THREADS (21):
"main" prio=5 tid=1 Blocked
  | group="main" sCount=1 ucsCount=0 flags=1 obj=0x72f4b230 self=0x72cc3c0f20
  | sysTid=18742 nice=0 cgrp=default sched=0/0 handle=0x72dea72c58
  | state=S schedstat=( 8847293847 4782934876 4321 ) utm=842 stm=42 core=3 HZ=100
  | stack=0x7fc96f4000-0x7fc96f6000 stackSize=8188KB
  | held mutexes=
  at java.lang.Object.wait(Native Method)
  - waiting to lock <0x0bc4a234> (a java.lang.Object) held by thread 13
  at android.database.sqlite.SQLiteConnectionPool.waitForConnection(SQLiteConnectionPool.java:731)
  at android.database.sqlite.SQLiteConnectionPool.acquireConnection(SQLiteConnectionPool.java:408)
  at android.database.sqlite.SQLiteSession.acquireConnection(SQLiteSession.java:925)
  at android.database.sqlite.SQLiteSession.beginTransactionLocked(SQLiteSession.java:431)
  at android.database.sqlite.SQLiteSession.beginTransaction(SQLiteSession.java:405)
  at android.database.sqlite.SQLiteDatabase.beginTransaction(SQLiteDatabase.java:554)
  at com.example.myapp.data.UserRepository.loadUser(UserRepository.kt:42)
  at com.example.myapp.ui.MainActivity.onCreate(MainActivity.kt:28)
  at android.app.Activity.performCreate(Activity.java:8290)
  ...

"DB-Writer-Thread" prio=5 tid=13 TimedWaiting
  | ...
  at java.lang.Object.wait(Native Method)
  - waiting on <0x0bc4a234> (a java.lang.Object)
  at android.database.sqlite.SQLiteConnectionPool.waitForConnection(SQLiteConnectionPool.java:731)
  at com.example.myapp.data.UserRepository.writeUser(UserRepository.kt:65)
  ...

----- pid 745 at 2024-01-15 14:32:01.234567890+0900 -----
Cmd line: system_server
...
```

**파일 구조:**
- `-----pid <pid> at <시간>-----`로 각 프로세스 시작
- 가장 위에 ANR이 발생한 프로세스(앱)가 있다
- 그 다음에 system_server, 다른 앱들이 이어진다
- **항상 맨 첫 번째 프로세스(앱)의 "main" 스레드부터 읽는다**

---

### 패턴 1: DB 쿼리 블로킹

```
"main" prio=5 tid=1 Blocked
  at java.lang.Object.wait(Native Method)
  - waiting to lock <0x0bc4a234> held by thread 13
  at android.database.sqlite.SQLiteConnectionPool.waitForConnection(...)
  at android.database.sqlite.SQLiteSession.beginTransaction(...)
  at android.database.sqlite.SQLiteDatabase.beginTransaction(...)
  at com.example.myapp.data.UserRepository.loadUser(UserRepository.kt:42)
  at com.example.myapp.ui.MainActivity.onCreate(MainActivity.kt:28)   ← 여기서 문제
```

**읽는 법:**
- `Blocked` + `waiting to lock` = 다른 스레드가 가진 락을 기다리는 중
- `held by thread 13` = thread 13이 락을 쥐고 있음
- 아래쪽 스택에서 스레드 13을 찾아본다
- `UserRepository.loadUser`가 `onCreate`에서 직접 호출됨 = 메인 스레드 DB 쿼리

**수정 방향:**
```kotlin
// ❌ Before
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    val user = userRepository.loadUser()  // 메인 스레드 DB
    setupUi(user)
}

// ✅ After
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    lifecycleScope.launch {
        val user = withContext(Dispatchers.IO) {
            userRepository.loadUser()  // I/O 스레드
        }
        setupUi(user)
    }
}
```

---

### 패턴 2: 동기 Binder 블로킹

```
"main" prio=5 tid=1 Native
  | state=S schedstat=( ... ) ...
  at android.os.BinderProxy.transactNative(Native Method)  ← Binder 대기 중
  at android.os.BinderProxy.transact(Binder.java:1141)
  at android.content.pm.IPackageManager$Stub$Proxy.getApplicationInfo(...)
  at android.app.ApplicationPackageManager.getApplicationInfoAsUser(...)
  at com.example.myapp.ui.adapter.AppListAdapter.onBindViewHolder(AppListAdapter.kt:45)
  at androidx.recyclerview.widget.RecyclerView$Recycler.tryGetViewHolderForPositionByDeadline(...)
  at androidx.recyclerview.widget.RecyclerView.scrollStep(...)
  at com.example.myapp.ui.MainActivity.onResume(MainActivity.kt:67)
```

**읽는 법:**
- `Native` 상태 + `transactNative` = Binder 트랜잭션 응답 대기 중
- `getApplicationInfo` = PMS로 Binder IPC 발생 중
- `onBindViewHolder` → `scrollStep` = RecyclerView 스크롤 중 PMS 호출

**수정 방향:**
```kotlin
// ❌ Before: onBindViewHolder마다 PMS IPC
class AppAdapter : RecyclerView.Adapter<ViewHolder>() {
    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        val appInfo = packageManager.getApplicationInfo(items[position].pkg, 0)
    }
}

// ✅ After: 미리 캐싱
class AppAdapter : RecyclerView.Adapter<ViewHolder>() {
    private val cache = mutableMapOf<String, ApplicationInfo>()
    
    fun preload(packages: List<String>) {
        // I/O 스레드에서 미리 캐싱
        packages.forEach { pkg ->
            cache[pkg] = packageManager.getApplicationInfo(pkg, 0)
        }
    }
    
    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        holder.bind(cache[items[position].pkg])  // 캐시 조회 (IPC 없음)
    }
}
```

---

### 패턴 3: 잘못된 sleep / busy-wait

```
"main" prio=5 tid=1 TimedWaiting
  | state=S schedstat=( ... )
  at java.lang.Thread.sleep(Native Method)
  at com.example.myapp.network.SyncManager.waitForNetwork(SyncManager.kt:89)
  at com.example.myapp.ui.MainActivity.onStart(MainActivity.kt:45)

또는:

"main" prio=5 tid=1 Runnable
  | state=R schedstat=( ... )
  at com.example.myapp.util.NetworkChecker.isConnected(NetworkChecker.kt:23)
  (while (true) { if (isConnected()) break; Thread.sleep(100) })
```

**읽는 법:**
- `TimedWaiting` + `Thread.sleep` = 메인 스레드에서 sleep 호출
- `Runnable` 상태인데 스택이 루프처럼 보이면 busy-wait
- 두 경우 모두 메인 스레드를 점유한 채 아무 일도 못 함

**수정 방향:**
```kotlin
// ❌ Before
override fun onStart() {
    super.onStart()
    while (!networkChecker.isConnected()) {
        Thread.sleep(100)  // 메인 스레드 sleep
    }
    loadData()
}

// ✅ After: 콜백/Flow로 네트워크 상태 관찰
override fun onStart() {
    super.onStart()
    lifecycleScope.launch {
        connectivityManager.networkStateFlow
            .filter { it == NetworkState.CONNECTED }
            .first()  // suspend 함수 — 메인 스레드 블로킹 안 함
        loadData()
    }
}
```

---

### Held by 패턴 — 데드락 진단

여러 스레드가 서로의 락을 기다리는 경우:

```
"main" prio=5 tid=1 Blocked
  - waiting to lock <0x0aaa1111> held by thread 15

"background-1" tid=15 Blocked
  - waiting to lock <0x0bbb2222> held by thread 1  ← 메인 스레드가 가진 락을 기다림
  - locked <0x0aaa1111>                             ← 메인 스레드가 원하는 락을 보유

분석:
  메인 스레드(tid=1)가 0x0aaa1111를 원함 → tid=15가 가지고 있음
  tid=15가 0x0bbb2222를 원함 → 메인 스레드(tid=1)가 가지고 있음
  → 전형적인 데드락
```

**데드락 수정 패턴:**
```kotlin
// ❌ Before: 락 획득 순서가 스레드마다 다름
// 메인 스레드: lockA → lockB
// 백그라운드: lockB → lockA
// → 데드락 가능

// ✅ After: 모든 스레드에서 동일한 순서로 락 획득
class ResourceManager {
    private val lockA = Object()
    private val lockB = Object()
    
    fun doWork() {
        synchronized(lockA) {      // 항상 A 먼저
            synchronized(lockB) {  // 그 다음 B
                // 작업
            }
        }
    }
}
```

---

### Play Console ANR 리포트 읽기

Play Console → Android Vitals → ANR → 특정 ANR 클릭:

```
ANR 상세 화면:
  발생 횟수: 1,234회
  영향받은 세션: 0.12%
  기기 목록: Pixel 7 (Android 14), Galaxy S23 (Android 13), ...
  
  스택 트레이스:
    com.example.myapp (com.example.myapp.data.UserRepository)
    
    "main" tid=1
      at android.database.sqlite.SQLiteConnectionPool.waitForConnection
      at com.example.myapp.data.UserRepository.loadUser (UserRepository.kt:42)
      at com.example.myapp.ui.MainActivity.onCreate (MainActivity.kt:28)
```

**Play Console ANR의 특징:**
- 실사용자 기기에서 수집된 실제 데이터
- 집계된 스택 트레이스 (개인정보는 제외)
- 유사한 스택끼리 클러스터링됨
- 새 버전 배포 후 ANR율 변화 추적 가능

**로컬 traces.txt와의 차이:**
- Play Console: 익명화, 스택 일부 생략, 집계된 클러스터
- 로컬 traces.txt: 전체 스택, 모든 스레드, 시스템 서비스 포함, 더 상세

---

### dumpsys activity processes의 ANR 기록

```bash
adb shell dumpsys activity processes | grep -A 10 "ANR in\|Last ANR"
```

출력:

```
Last ANR state:
  ANR in com.example.myapp
  PID: 18742
  Reason: Input dispatching timed out (Waiting to send non-key event because the touched window has not finished processing certain input events that were delivered to it over 500.0ms ago.)
  Load: 0.72 / 0.75 / 0.76
  ----- Output from /proc/pressure/cpu -----
  some avg10=12.34 avg60=8.56 avg300=4.32 total=123456
  
  CPU usage from 2000ms to 2500ms ago (2024-01-15 14:32:01.234 to 14:32:01.734):
    94% 18742/com.example.myapp: 94% user + 0% kernel
     0% 745/system_server: 0.5% user + 0.1% kernel
     
  TOTAL: 94% user + 0.5% kernel
```

**읽는 법:**
- `Input dispatching timed out` = 터치 이벤트가 5초 이상 처리 안 됨
- CPU usage에서 앱이 94%를 쓰고 있다면 → CPU 집중 작업이 메인 스레드에서 돌아가는 것
- 앱 CPU 사용량이 낮은데 ANR이 났다면 → 락 대기나 I/O 블로킹 가능성

---

## 💻 실험으로 확인하기

### 시나리오: ANR 의도적으로 유발하고 분석

```kotlin
// 테스트용 ANR 유발 코드 (개발 기기에서만)
class TestActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // 방법 1: sleep
        // Thread.sleep(6000)  // 6초 sleep → 입력 ANR
        
        // 방법 2: 무한 루프
        // var n = 0L; while(true) n++  // CPU 점유 → Runnable 상태 ANR
        
        // 방법 3: DB 잠금 경쟁
        // 백그라운드에서 긴 트랜잭션 실행 후 메인에서 같은 DB 접근
    }
}
```

```bash
# ANR 발생 후 traces.txt 수집
adb shell cat /data/anr/traces.txt > local_traces.txt

# 메인 스레드만 추출
grep -A 30 '"main" prio=5 tid=1' local_traces.txt | head -50

# 락 정보만 추출
grep -E "waiting to lock|held by|locked <" local_traces.txt
```

---

## ⚡ 성능 임팩트

```
ANR 임계값:
  터치/키 입력 ANR:  5초
  브로드캐스트 ANR:  10초 (포그라운드), 60초 (백그라운드)
  서비스 ANR:        20초 (포그라운드 서비스), 200초 (백그라운드)

traces.txt 덤프 비용:
  덤프 자체 소요 시간: 200ms ~ 2초 (프로세스 수에 따라)
  덤프하는 동안 해당 프로세스는 SIGQUIT로 잠깐 중지
  → 이미 ANR이 났으므로 덤프 비용은 부차적

ANR 방지 기준:
  메인 스레드에서 > 100ms 걸리는 작업: 사용자 체감 느림
  메인 스레드에서 > 500ms 걸리는 작업: 명백한 jank
  메인 스레드에서 > 5000ms: ANR

  실용 기준:
    메인 스레드: 파일 I/O 금지, DB 금지, 네트워크 금지
    Binder 호출: < 5ms 예상되는 것만 메인에서
    무거운 파싱/계산: Dispatchers.Default (CPU-bound) 로
```

---

## 🤔 트레이드오프

**traces.txt 분석의 장단점:**
- 장점: ANR 발생 시점의 정확한 상태 스냅샷, 모든 스레드 스택 포함
- 단점: 스냅샷이라서 ANR 전 몇 초간 무슨 일이 있었는지 알 수 없음 (Perfetto 필요)

**Play Console ANR vs 로컬 traces.txt:**
- Play Console: 실사용 환경 데이터, 발생 빈도와 기기 분포 파악 가능
- 로컬: 전체 스택, system_server 스레드 포함, 더 정밀한 분석 가능

**언제 Perfetto를 함께 써야 하는가:**
- 특정 작업 직전에 ANR이 나는지 확인 (시간 흐름 필요)
- Binder 대기가 주원인인데 어떤 서비스가 느린지 알아야 할 때
- 락 경쟁 패턴이 반복되는 타이밍 분석

---

## 📌 핵심 정리

```
ANR 분석 순서

1. traces.txt 수집
   adb shell cat /data/anr/traces.txt > traces.txt

2. 맨 첫 번째 프로세스(앱)의 "main" 스레드 찾기
   grep -n '"main" prio=5 tid=1' traces.txt

3. 메인 스레드 상태 확인
   Blocked     → 락 대기 → "waiting to lock"과 "held by" 찾기
   TimedWaiting → sleep/wait → 어디서 호출했는지
   Native      → Binder 대기 → transactNative 위 스택 확인
   Runnable    → CPU 점유 → busy-wait 또는 긴 계산

4. "held by thread N" 이면 해당 스레드 찾아 락 보유 이유 확인

5. Play Console에서 발생 빈도와 기기 분포 확인

3가지 ANR 원인과 수정
  DB 쿼리:    onCreate/onResume에서 → withContext(Dispatchers.IO)
  IPC 호출:   onBindViewHolder에서 → 미리 캐싱
  sleep/wait: 메인 스레드에서 → Flow/콜백으로 대체
```

---

## 🤔 생각해볼 문제

**Q1.** traces.txt에서 메인 스레드가 `Runnable` 상태이고 스택에 `Thread.sleep` 이 없는데도 ANR이 발생했다. 어떤 원인을 의심하고 추가로 어떤 정보를 찾아봐야 하는가?

> 💡 **해설**
> `Runnable` 상태에 sleep도 없다는 건 메인 스레드가 실제로 CPU를 쓰면서 계속 실행 중이라는 뜻이다. 원인은 두 가지다. 첫째, CPU 집중 작업(이미지 처리, 대용량 JSON 파싱, 암호화 등)이 메인 스레드에서 5초 이상 돌아가고 있는 경우다. 스택 트레이스에서 앱 코드가 루프 안에 있는지 확인한다. `for (item in items)` 패턴이 10만 번 이상 반복된다면 이 케이스다. 둘째, busy-wait 패턴 — `while(!condition) {}` 같은 코드가 CPU를 100% 쓰면서 블로킹하는 경우다. 추가로 확인해야 할 정보: `dumpsys activity processes`의 CPU usage 섹션에서 앱이 100% 가까운 CPU를 쓰고 있으면 이 가설이 맞다. `traces.txt` 위의 CPU usage 테이블에서 앱의 user time이 매우 높으면 확실하다. Perfetto로 캡처하면 메인 스레드 트랙이 빨간색(Runnable, 실제 실행 중)으로 빽빽하게 채워진 모습을 볼 수 있다. 수정: 무거운 계산을 `Dispatchers.Default`로 옮기거나, 큰 데이터 처리를 청크로 나눠 `yield()`를 중간에 호출한다.

**Q2.** 브로드캐스트 리시버의 `onReceive()`에서 10초 ANR이 났는데, 코드를 보니 `onReceive` 자체는 즉시 반환하고 WorkManager를 예약하는 것만 한다. 그런데도 ANR이 나는 이유는?

> 💡 **해설**
> `onReceive()`가 빠르게 반환해도 ANR이 나는 경우는 브로드캐스트 큐의 병목 때문이다. AMS는 브로드캐스트를 순차적으로 처리한다. 만약 앱에 등록된 다른 브로드캐스트 리시버가 `onReceive()`에서 오래 걸리는 작업을 하면, 그 리시버가 완료되기 전까지 이 리시버는 실행될 수 없다. traces.txt에서 메인 스레드 스택을 보면 `BroadcastReceiver.onReceive` 위에 `ActivityThread.handleReceiver` → `MessageQueue.next()` 대기처럼 보일 수 있다. 또 다른 경우는 WorkManager 초기화 자체가 느린 경우다 — 첫 번째 Work 예약 시 Room DB 초기화나 WorkerFactory 설정이 오래 걸릴 수 있다. 확인 방법: `adb logcat -v time | grep "BroadcastQueue\|am_broadcast"` 로 브로드캐스트 처리 타임라인을 본다. Perfetto에서 system_server의 "broadcastReceive" 슬라이스를 보면 어떤 리시버가 얼마나 오래 걸리는지 알 수 있다.

**Q3.** ANR은 재현이 어렵기로 유명하다. 로컬 traces.txt 없이 Play Console 데이터만으로 ANR 원인을 특정하는 전략과 한계는?

> 💡 **해설**
> Play Console ANR 리포트에는 익명화된 스택 트레이스가 포함되어 있어, 어떤 메서드에서 블로킹됐는지는 파악 가능하다. 원인 특정 전략: 스택의 최상단 앱 코드 라인 번호와 소스를 매핑해서 어떤 작업이 메인 스레드에서 호출되는지 찾는다. 스택에 `SQLiteConnectionPool`, `BinderProxy.transactNative`, `Thread.sleep` 같은 패턴이 보이면 위에서 설명한 3가지 원인 중 하나다. 클러스터링을 활용해서 동일한 스택 패턴을 가진 ANR이 몇 건인지 보고, 특정 기기/OS 버전에 집중되어 있는지 확인한다. 특정 기기나 OS 버전에서만 발생하면 그 환경의 특성(권한 제한, 배터리 최적화, OEM 커스터마이징)이 원인일 수 있다. 한계: Play Console 스택은 system_server 스레드를 보여주지 않고, "held by" 정보도 생략될 수 있어 데드락 진단이 어렵다. 이럴 때는 비슷한 기기를 구해서 StrictMode를 활성화하고 테스트하거나, 의심 코드 경로에 타이밍 로그를 추가한 버전을 배포해서 데이터를 더 수집한다.

---

<div align="center">

**[⬅️ 이전: Perfetto와 systrace](./03-perfetto-systrace.md)** | **[다음: 메모리와 Context 누수 ➡️](./05-memory-and-context-leaks.md)**

</div>
