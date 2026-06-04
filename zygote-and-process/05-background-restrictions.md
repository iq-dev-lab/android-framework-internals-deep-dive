# 백그라운드 실행 제한 — Doze, App Standby, FGS

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- Doze 모드와 App Standby는 무엇이 다르며 각각 무엇을 제한하는가?
- Android 8에서 백그라운드 서비스가 왜 갑자기 종료되기 시작했는가?
- Foreground Service를 쓰려면 정확히 무엇이 필요한가?
- JobScheduler/WorkManager는 왜 이런 제한을 우회할 수 있는가?
- 배터리 최적화 화이트리스트(`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`)의 실제 위험은 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 백그라운드에서 몰래 동작하는 앱들

안드로이드 초기에는 앱이 백그라운드에서 원하는 모든 작업을 할 수 있었다. 이 자유는 배터리 소모와 성능 저하로 이어졌다.

```
초기 안드로이드의 현실 (Android 6 이전):
  1. 앱이 백그라운드에서 서비스를 무한히 실행
     → CPU 지속 사용 → 배터리 급격히 소모
  2. 사용하지 않는 앱도 네트워크 요청 지속
     → 데이터 낭비, 배터리 소모
  3. 알람 기반 주기적 작업이 기기를 자주 깨움
     → Deep sleep 불가 → 대기 중에도 배터리 소모

구글의 대응: 단계적 백그라운드 실행 제한
  Android 6 (M): Doze 모드 도입
  Android 7 (N): Doze on-the-go 추가, Job 제한 강화
  Android 8 (O): 백그라운드 서비스 제한
  Android 9 (P): App Standby Buckets 강화
  Android 12 (S): Foreground Service 제한
  Android 14 (U): FGS Type 강제
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "Service를 startService로 실행하면 백그라운드에서 계속 돈다"

```kotlin
// ❌ Android 8 이후 동작하지 않음
class MainActivity : AppCompatActivity() {
    fun startWork() {
        // Android 8+ 에서는 앱이 백그라운드 상태일 때
        // startService 호출 → IllegalStateException 발생!
        startService(Intent(this, MyWorkerService::class.java))
    }
}

// 올바른 대안:
fun startWork() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        // 포그라운드 서비스로 시작 (알림 필수)
        startForegroundService(Intent(this, MyWorkerService::class.java))
    } else {
        startService(Intent(this, MyWorkerService::class.java))
    }
}
// 또는 WorkManager를 사용 (훨씬 권장)
```

### Before: "Doze 모드에서는 아무것도 안 된다"

```
❌ 잘못된 이해: Doze = 완전한 동면, 모든 작업 불가

✅ 실제: Doze = 주기적으로 maintenance window를 열어줌
  이 window에서 네트워크·Job·알람 실행 가능
  FCM(Firebase Cloud Messaging)은 Doze를 깰 수 있는 고우선순위 메시지 지원
```

---

## ✨ 올바른 이해와 사용

```
백그라운드 제한의 3개 레이어:

레이어 1: Doze 모드 (기기 단위)
  트리거: 화면 꺼짐 + 정지 상태 + 배터리 방전 중
  제한: 네트워크, 잡, 알람, GPS 등
  예외: FCM 고우선순위 메시지, 알람 (setAndAllowWhileIdle)

레이어 2: App Standby (앱 단위)
  트리거: 앱을 최근에 사용하지 않은 경우
  버킷: Active > Working Set > Frequent > Rare > Restricted
  제한: Job 실행 빈도, 네트워크 요청 등

레이어 3: Background Service Limit (Android 8+)
  트리거: 앱이 백그라운드 상태
  제한: startService 불가
  예외: startForegroundService (알림 의무)

올바른 설계:
  지연 가능한 작업     → WorkManager (내부적으로 JobScheduler 사용)
  즉각적인 장시간 작업 → Foreground Service + 알림
  정확한 시간 알람     → AlarmManager.setExact()
  클라우드 트리거      → FCM 고우선순위 메시지
```

---

## 🔬 내부 동작 원리

### 1. Doze 모드 — 기기 전체 절전

Doze는 `DeviceIdleController`가 관리하는 상태 머신이다.

```
Doze 상태 전이:
  ACTIVE            (화면 켜짐, 사용 중)
    ↓ 화면 꺼짐 + 정지
  INACTIVE          (대기 시작)
    ↓ 30분 정지
  IDLE_PENDING      (Doze 진입 준비)
    ↓ 30분
  SENSING           (모션 센서 감지)
    ↓ 위치 고정 확인
  LOCATING          (위치 고정 확인)
    ↓
  IDLE              (완전한 Doze 상태) ◀ 여기서 제한 최대
    ↓ (주기적으로)
  IDLE_MAINTENANCE  (maintenance window) → 네트워크·Job 허용
    ↓ maintenance 종료
  IDLE              (다시 Doze)

maintenance window 간격:
  첫 번째: ~1분 후 window 개방
  이후: 점점 간격이 길어짐 (2분, 4분, 8분 ... 최대 수 시간)
```

```bash
# Doze 모드 상태 확인
adb shell dumpsys deviceidle

# 출력 예:
# mState=IDLE  ← 현재 Doze 상태
# mNextAlarmTime=...
# mJobsActive=false

# Doze 모드 강제 진입 (테스트용)
adb shell dumpsys deviceidle force-idle

# Doze 모드 해제
adb shell dumpsys deviceidle unforce

# maintenance window 강제 실행 (테스트용)
adb shell dumpsys deviceidle step

# Doze 화이트리스트 확인
adb shell dumpsys deviceidle whitelist
```

```java
// frameworks/base/services/core/java/com/android/server/DeviceIdleController.java

// Doze 상태에서 앱의 네트워크·job 접근 차단
void updateActiveConstraintsLocked() {
    // ...
    mNetworkPolicyManagerInternal.setDeviceIdleMode(mIdleMode);
    mJobSchedulerInternal.setDeviceIdleMode(mIdleMode);
    AlarmManagerInternal.setDeviceIdleMode(mIdleMode);
}
```

### 2. App Standby Buckets — 앱 단위 절전

Android 9에서 강화된 App Standby는 사용 빈도에 따라 앱을 버킷에 분류한다.

```
버킷 분류와 제한:

ACTIVE (활성)
  조건: 최근 수 분 내 사용
  제한: 없음 (Job, 알람 자유롭게 실행)

WORKING_SET (작업 집합)
  조건: 최근 수 시간~수 일 내 사용
  제한: Job 실행 딜레이 약간, 알람 약간 지연

FREQUENT (자주 사용)
  조건: 최근 며칠에 한 번 사용
  제한: Job 실행 빈도 제한, 알람 지연

RARE (드문 사용)
  조건: 최근 1~2주에 한 번 사용
  제한: Job·알람 강하게 제한, 네트워크 제한

RESTRICTED (Android 11+)
  조건: 수 주간 거의 사용 안 함 또는 시스템이 지정
  제한: 매우 강한 제한 — Job 하루 한 번, 알람 매우 제한적
  → 사용자 명시적 조치 없이는 거의 실행 불가
```

```bash
# 현재 앱의 버킷 상태 확인
adb shell dumpsys usagestats
# 또는
adb shell am get-standby-bucket com.example.myapp

# 출력 예:
# com.example.myapp: standby bucket=10 (ACTIVE)
# → 10=ACTIVE, 20=WORKING_SET, 30=FREQUENT, 40=RARE, 45=RESTRICTED

# 앱 버킷 강제 설정 (테스트용)
adb shell am set-standby-bucket com.example.myapp rare
adb shell am set-standby-bucket com.example.myapp active
```

### 3. 백그라운드 서비스 제한 (Android 8+)

Android 8부터 앱이 백그라운드 상태일 때 `startService`는 `IllegalStateException`을 던진다.

```java
// frameworks/base/services/core/java/com/android/server/am/ActiveServices.java

ComponentName startServiceLocked(IApplicationThread caller, Intent service,
        String resolvedType, int callingPid, int callingUid, ...) {
    // ...
    final boolean callerFg; // 호출자가 포그라운드 상태인가?

    if (!callerFg && !allowWhileInUsePermissionInFgs) {
        // 백그라운드에서 startService 시도
        if (r.appInfo.targetSdkVersion >= Build.VERSION_CODES.O) {
            // API 26 이상이면 예외
            throw new IllegalStateException("Not allowed to start service "
                    + service + ": " + r.toString()
                    + " app is in background uid " + uid);
        }
    }
}
```

```kotlin
// 올바른 대처: startForegroundService 사용

class MyWorkerService : Service() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // startForegroundService로 시작됐다면
        // 반드시 5초 이내에 startForeground를 호출해야 함
        // 안 하면 → ForegroundServiceDidNotStartInTimeException (Android 12+)

        val notification = createNotification()
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            startForeground(NOTIFICATION_ID, notification,
                ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC)
        } else {
            startForeground(NOTIFICATION_ID, notification)
        }

        // 이후 작업 수행
        doWork()

        return START_NOT_STICKY
    }

    private fun createNotification(): Notification {
        val channelId = createNotificationChannel()
        return NotificationCompat.Builder(this, channelId)
            .setContentTitle("작업 진행 중")
            .setSmallIcon(R.drawable.ic_sync)
            .build()
    }
}
```

### 4. Foreground Service 타입 (Android 14 강제)

Android 14부터 Foreground Service를 선언할 때 `foregroundServiceType`을 매니페스트에 반드시 지정해야 한다.

```xml
<!-- AndroidManifest.xml (Android 14+) -->
<service
    android:name=".MyDataSyncService"
    android:foregroundServiceType="dataSync"  <!-- 필수! -->
    android:exported="false" />

<service
    android:name=".MyLocationService"
    android:foregroundServiceType="location"
    android:exported="false" />

<service
    android:name=".MyMediaService"
    android:foregroundServiceType="mediaPlayback"
    android:exported="false" />
```

```
FGS 타입 목록 (Android 14):
  camera          → 카메라 접근
  connectedDevice → 블루투스·USB 기기 연결
  dataSync        → 데이터 동기화
  health          → 건강·피트니스
  location        → 위치 접근
  mediaPlayback   → 미디어 재생
  mediaProjection → 화면 캡처
  microphone      → 마이크 접근
  phoneCall       → 전화 통화
  remoteMessaging → 원격 메시지 수신
  shortService    → 단시간 작업 (3분 제한)
  specialUse      → 기타 (Play 정책 검토 필요)
  systemExempted  → 시스템 예외 (일반 앱 불가)
```

```java
// frameworks/base/services/core/java/com/android/server/am/ActiveServices.java
// Android 14: FGS 타입 없으면 시작 불가
void validateForegroundServiceType(ServiceRecord r, int foregroundServiceType) {
    if (foregroundServiceType == ServiceInfo.FOREGROUND_SERVICE_TYPE_NONE) {
        throw new InvalidForegroundServiceTypeException(
            "Starting FGS without a type is not allowed for targetSdk >= 34");
    }
}
```

### 5. WorkManager와 JobScheduler

제한을 우회하는 올바른 방법은 `JobScheduler`(또는 이를 감싼 `WorkManager`)를 사용하는 것이다.

```kotlin
// WorkManager: 가장 권장되는 백그라운드 작업 방식
class MyWorker(context: Context, params: WorkerParameters)
    : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        // 여기서 백그라운드 작업 수행
        // Doze, App Standby, 백그라운드 제한을 시스템이 관리해줌
        uploadData()
        return Result.success()
    }
}

// 작업 예약
val workRequest = OneTimeWorkRequestBuilder<MyWorker>()
    .setConstraints(Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .setRequiresBatteryNotLow(true)
        .build())
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 15, TimeUnit.MINUTES)
    .build()

WorkManager.getInstance(context).enqueue(workRequest)

// 주기적 작업
val periodicWork = PeriodicWorkRequestBuilder<MyWorker>(
    repeatInterval = 1,
    repeatIntervalTimeUnit = TimeUnit.HOURS,
    flexTimeInterval = 15,        // 마지막 15분 내에 실행
    flexTimeIntervalUnit = TimeUnit.MINUTES
).build()
WorkManager.getInstance(context).enqueueUniquePeriodicWork(
    "my_periodic_work",
    ExistingPeriodicWorkPolicy.KEEP,
    periodicWork
)
```

```
WorkManager가 Doze를 우회할 수 있는 이유:
  WorkManager는 내부적으로 JobScheduler(API 21+)를 사용
  JobScheduler는 시스템 서비스로서 Doze의 maintenance window에서 실행
  즉, "제한을 우회"가 아니라 "시스템이 적절한 시점에 실행"
  → 사용자 배터리를 아끼면서 작업도 실행하는 올바른 방법
```

### 6. 배터리 최적화 화이트리스트의 함정

`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` 권한으로 Doze/App Standby 제한을 면제받을 수 있지만, 이것은 Play 정책 위반의 지름길이다.

```xml
<!-- AndroidManifest.xml -->
<uses-permission
    android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />
```

```kotlin
// 현재 화이트리스트 여부 확인
val pm = getSystemService(Context.POWER_SERVICE) as PowerManager
val isIgnoringBatteryOptimizations = pm.isIgnoringBatteryOptimizations(packageName)

if (!isIgnoringBatteryOptimizations) {
    // 화이트리스트 추가 요청
    startActivity(Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS).apply {
        data = Uri.parse("package:$packageName")
    })
}
```

```bash
# 배터리 최적화 화이트리스트 확인
adb shell dumpsys deviceidle whitelist
# → 화이트리스트에 있는 앱 목록 출력

# 화이트리스트 추가 (adb)
adb shell dumpsys deviceidle whitelist +com.example.myapp
# 화이트리스트 제거
adb shell dumpsys deviceidle whitelist -com.example.myapp
```

```
화이트리스트의 실제 위험:
  ❌ Google Play 정책: 원칙적으로 VoIP, 의료 기기 등 극히 제한된 경우만 허용
     → 다른 목적으로 사용하면 앱 심사 거부 또는 제거
  ❌ 사용자 경험: 시스템 설정에서 눈에 띄어 사용자가 직접 제거하기도 함
  ❌ 배터리 영향: 화이트리스트 앱은 Doze 면제 → 배터리 소모 증가
                  사용자 불만 → 앱 삭제로 이어질 수 있음
  ❌ 보안 감사: 일부 보안 소프트웨어가 화이트리스트 앱을 표시

올바른 사용:
  VoIP 앱 (전화 수신 필요)
  의료 기기 연결 앱 (실시간 모니터링)
  업무용 MDM 앱 (기기 관리)
  → 이 범주 외에는 대부분 WorkManager로 대체 가능
```

---

## 💻 실험으로 확인하기

```bash
# 1. 앱의 현재 App Standby 버킷 확인
adb shell am get-standby-bucket com.example.myapp

# 2. Doze 모드 시뮬레이션
adb shell dumpsys deviceidle force-idle
# → 이후 앱의 네트워크 요청이 차단되는지 확인
# → maintenance window에서만 통신 허용

# 3. Doze 상태에서 단계별 이동
adb shell dumpsys deviceidle step  # maintenance window로 이동
adb shell dumpsys deviceidle step  # 다시 idle로

# 4. 백그라운드 서비스 제한 확인
# 앱을 홈으로 보낸 뒤:
adb shell am start-service com.example.myapp/.MyService
# → API 26+ 앱이면 IllegalStateException 발생

# 5. WorkManager 작업 상태 확인
adb shell dumpsys jobscheduler | grep com.example.myapp
# → 예약된 Job 목록, 다음 실행 시간 확인

# 6. Foreground Service 목록 확인
adb shell dumpsys activity services | grep -i foreground

# 7. 배터리 최적화 설정 상태
adb shell dumpsys battery | grep -i optimization
adb shell dumpsys deviceidle whitelist
```

---

## ⚡ 성능 임팩트

```
Doze의 배터리 절약 효과:
  구글 발표: Doze로 Standby 배터리 수명 2배 이상 향상
  실제 측정: 기기마다 다르지만 야간 대기 배터리 소모 30~60% 감소

App Standby의 영향:
  RARE 버킷 앱: 네트워크 작업 최대 하루 1회만 허용
  → 백그라운드 데이터 동기화가 지연됨
  → 사용자가 앱을 열 때까지 최신 데이터 없을 수 있음

Foreground Service의 비용:
  지속적인 알림 표시 → UX 부담
  앱을 ACTIVE 상태로 유지 → 높은 oom_adj → LMK 킬 가능성 낮음
  하지만 배터리 소모 증가 → 사용자가 앱 종료 가능성

WorkManager의 지연:
  RARE 버킷: Job 실행 지연 최대 수 시간
  Doze 중: maintenance window 기다려야 함
  → 실시간성이 필요한 작업에는 부적합
  → 실시간성 필요 → FCM 고우선순위 메시지 사용
```

---

## 🤔 트레이드오프

```
Foreground Service:
  ✅ 백그라운드에서 즉각적인 장시간 작업 가능
  ✅ LMK 킬 가능성 낮음 (높은 oom_adj)
  ❌ 알림 표시 의무 → UX 부담
  ❌ 남용 시 Play 정책 위반 가능
  ❌ Android 14+ FGS 타입 강제 → 신규 앱 배포 시 주의

WorkManager:
  ✅ 시스템과 조화롭게 백그라운드 작업
  ✅ Doze·App Standby를 시스템이 관리
  ✅ 재시도, 제약 조건, 체인 실행 지원
  ❌ 즉각적 실행 보장 불가 (지연 가능)
  ❌ 실시간성 필요한 작업에는 부적합

배터리 최적화 화이트리스트:
  ✅ 모든 제한 면제
  ❌ Play 정책 위반 위험
  ❌ 사용자 배터리 소모 증가
  ❌ 사용자 불만 → 앱 삭제

FCM (권장):
  ✅ Doze를 깰 수 있는 공식 채널
  ✅ 배터리 효율적 (시스템이 FCM 연결 관리)
  ✅ Play 정책 준수
  ❌ Google 서버 의존
  ❌ 고우선순위 FCM 남용 시 Play 정책 경고
```

---

## 📌 핵심 정리

```
3개 레이어 제한 요약:

Doze 모드 (기기 단위):
  화면 꺼짐 + 정지 + 방전 → 점진적 절전
  maintenance window에서만 네트워크·Job 허용
  FCM 고우선순위 메시지로 깨울 수 있음

App Standby (앱 단위):
  사용 빈도로 버킷 분류: Active > Working Set > Frequent > Rare > Restricted
  버킷이 낮을수록 Job·알람·네트워크 제한
  adb shell am get-standby-bucket으로 확인 가능

Background Service Limit (Android 8+):
  백그라운드 앱에서 startService → IllegalStateException
  대안: startForegroundService + 알림 의무
  대안: WorkManager (권장)

Foreground Service 조건 (Android 14):
  매니페스트에 foregroundServiceType 필수
  5초 이내 startForeground 호출 필수
  알림 채우기 의무

권장 패턴:
  지연 가능 작업 → WorkManager
  즉각 장시간 작업 → Foreground Service + 알림
  서버 트리거 → FCM 고우선순위
  화이트리스트 → VoIP·의료 기기 등 극히 제한적으로만
```

---

## 🤔 생각해볼 문제

**Q1.** FCM 고우선순위 메시지가 Doze를 깰 수 있는 원리는 무엇인가? 일반 앱이 자체적으로 Doze를 깨는 것과 어떻게 다른가?

> 💡 **해설**
> FCM은 구글이 관리하는 시스템 수준 연결이다. 안드로이드 기기는 FCM과의 단일 지속 연결(TCP)을 유지하며, 이 연결은 시스템 프로세스(GMS)가 관리한다. Doze 모드에서 네트워크가 차단되더라도 GMS의 FCM 연결은 예외적으로 허용된다. 고우선순위 메시지가 도착하면 FCM 연결이 기기를 maintenance window 없이 즉시 깨울 수 있고, 앱은 약 10초간 네트워크·잠금 해제 등을 수행할 수 있다. 반면 일반 앱이 자체적으로 AlarmManager나 WakeLock으로 기기를 깨려 하면 Doze가 이를 차단한다. FCM이 특별한 이유는 구글이 시스템 이미지에 GMS를 포함시키고, GMS의 FCM 연결에 SELinux 예외와 네트워크 정책 예외를 설정해두었기 때문이다.

**Q2.** WorkManager를 사용한 주기적 작업이 Rare 버킷 앱에서 하루에 한 번만 실행된다면, 이 제한을 합법적으로 완화하는 방법은 무엇인가?

> 💡 **해설**
> 가장 합법적인 방법은 사용자가 앱을 자주 사용하도록 유도해 버킷을 올리는 것이다. 사용자가 앱을 포그라운드에서 실행하면 앱은 ACTIVE 버킷으로 이동한다. 기술적으로는 FCM 고우선순위 메시지를 통해 특정 시점에 WorkManager 작업을 즉시 트리거할 수 있다. 또한 Foreground Service를 사용하면 실행 중인 동안 앱이 ACTIVE 상태로 유지된다. 음악 재생처럼 정당한 이유가 있으면 `foregroundServiceType=mediaPlayback`으로 Foreground Service를 유지하면서 주기적 작업도 함께 수행할 수 있다. 단, 이런 우회를 "버킷 제한을 피하기 위한 목적"으로 사용하면 Play 정책 위반이므로, 실제로 사용자에게 가치 있는 기능을 제공하는 맥락에서만 사용해야 한다.

**Q3.** Android 14에서 `foregroundServiceType`을 지정하지 않으면 어떻게 되는가? 기존 앱(targetSdk < 34)은 영향을 받는가?

> 💡 **해설**
> Android 14에서 `targetSdkVersion=34`(API 34) 이상인 앱이 `foregroundServiceType`을 매니페스트에 선언하지 않고 Foreground Service를 시작하려 하면 `MissingForegroundServiceTypeException`(또는 유사한 예외)이 발생해 서비스 시작이 실패한다. `targetSdkVersion=33` 이하인 기존 앱은 이 강제 조건이 적용되지 않으며 이전과 동일하게 동작한다. 하지만 Play 스토어는 2024년부터 신규 앱은 targetSdk 34 이상을 요구하고 기존 앱도 점차 의무화하고 있으므로, 결국 모든 앱이 FGS 타입을 선언해야 한다. 실무에서는 `shortService` 타입을 임시 방편으로 쓰는 경우도 있는데, 이것은 3분 이내 완료되는 작업임을 선언하는 것이므로 장시간 작업에는 부적합하다.

---

<div align="center">

**[⬅️ 이전: 멀티 프로세스 앱](./04-multi-process-app.md)** | **[홈으로 🏠](../README.md)**

</div>
