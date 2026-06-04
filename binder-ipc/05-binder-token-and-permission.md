# Binder 토큰과 권한 — 객체 자체가 신원

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Binder 객체가 어떻게 "신원(identity)" 역할을 하는가?
- `getCallingUid()`와 `getCallingPid()`는 정확히 어디서 값을 가져오는가?
- `checkCallingPermission()`은 어떤 경로로 권한을 검증하는가?
- `Binder.clearCallingIdentity()`와 `restoreCallingIdentity()`의 목적과 함정은?
- WindowToken·ActivityToken 같은 토큰 패턴은 실제로 어떻게 사용되는가?

---

## 🔍 왜 이게 존재하는가

### 분산 시스템에서의 신원 문제

안드로이드는 한 기기 안의 작은 분산 시스템이다. 수십 개의 프로세스가 서로를 호출한다. 이 환경에서 "이 요청을 보낸 것이 정말 누구인가?"를 신뢰할 수 있게 확인하는 것이 보안의 핵심이다.

Binder의 토큰 모델은 capability 기반 보안이다. 어떤 자원이나 권한을 나타내는 Binder 객체를 가지고 있다는 것 자체가 그 권한을 증명한다. 토큰을 모르면 접근할 수 없다. 그리고 토큰은 위조할 수 없다.

---

## 😱 잘못된 이해

### Before: 권한 확인은 앱이 "주장"하는 정보로 한다

```java
// ❌ 잘못된 이해 (소켓 기반 프로토콜처럼 생각하는 경우)
// 클라이언트가 "나는 UID 1000이다"라고 메시지에 써서 보내면
// 서버가 그것을 믿는 구조

// ✅ 실제 Binder 방식
// 클라이언트는 아무것도 주장하지 않음
// 드라이버가 트랜잭션에 실제 UID/PID를 주입
// 서비스는 Binder.getCallingUid()로 그 값을 읽음
// → 위조 불가능 (커널이 보증)
```

### Before: `clearCallingIdentity()`는 보안을 강화한다

```java
// ❌ 잘못된 이해
// clearCallingIdentity()를 쓰면 호출자를 숨겨서 보안이 좋아진다

// ✅ 실제: 반대 방향의 사용
// clearCallingIdentity()는 서비스가 다른 서비스를 호출할 때
// 호출자의 신원(클라이언트 UID) 대신 자기 자신의 신원으로 호출하게 함
// 잘못 사용하면 권한 확인 우회로 보안 취약점이 됨
```

---

## ✨ 올바른 이해와 패턴

### Binder 토큰의 capability 모델

```
capability 기반 보안의 원리:
  "이 토큰을 갖고 있으면 접근 가능"
  "토큰은 서버가 생성해서 신뢰할 수 있는 클라이언트에게만 줌"
  "토큰 자체를 모르면 접근 불가 (추측 불가)"

안드로이드에서의 구현:
  Binder 객체 자체가 토큰
  → Java new Binder() → 유일한 객체 (포인터 값)
  → 다른 프로세스에 전달하면 그 프로세스만 해당 Binder를 참조 가능
  → 드라이버가 객체의 정체성을 보증 (위조 불가)
```

```java
// 토큰 패턴의 간단한 예
// 서버 측: 비밀 토큰을 생성해서 클라이언트에게 줌
public class MyService extends Service {
    // 각 세션마다 고유 토큰 발급
    public IBinder createSessionToken(int clientUid) {
        IBinder token = new Binder();  // 고유한 토큰 객체
        mSessionTokens.put(token, clientUid);  // 서버만이 매핑 알고 있음
        return token;
    }

    // 이후 요청에서 토큰 검증
    public void doAction(IBinder token, String action) {
        if (!mSessionTokens.containsKey(token)) {
            throw new SecurityException("Invalid token");
        }
        // 토큰을 갖고 있다 = 유효한 세션
    }
}
```

---

## 🔬 내부 동작 원리

### 1. getCallingUid() / getCallingPid() 구현

```java
// frameworks/base/core/java/android/os/Binder.java

// 네이티브 함수 선언
public static final native int getCallingPid();
public static final native int getCallingUid();
```

```cpp
// frameworks/base/core/jni/android_util_Binder.cpp
static jint android_os_Binder_getCallingPid(JNIEnv* env, jobject clazz)
{
    return IPCThreadState::self()->getCallingPid();
}

static jint android_os_Binder_getCallingUid(JNIEnv* env, jobject clazz)
{
    return IPCThreadState::self()->getCallingUid();
}
```

```cpp
// frameworks/native/libs/binder/IPCThreadState.cpp
pid_t IPCThreadState::getCallingPid() const
{
    return mCallingPid;  // 트랜잭션 수신 시 드라이버가 채운 값
}

uid_t IPCThreadState::getCallingUid() const
{
    return mCallingUid;  // 트랜잭션 수신 시 드라이버가 채운 값
}

// 드라이버에서 트랜잭션을 받을 때 설정:
status_t IPCThreadState::executeCommand(int32_t cmd)
{
    // ...
    case BR_TRANSACTION: {
        const binder_transaction_data& tr = *(binder_transaction_data*)mIn.readInplace(...);

        // 드라이버가 채운 sender_pid, sender_euid를 TLS에 저장
        mCallingPid = tr.sender_pid;
        mCallingUid = tr.sender_euid;  // ← 커널이 보증한 값

        // 서비스의 onTransact() 호출
        error = mServObj->transact(tr.code, buffer, &reply, tr.flags);

        // 반환 후 복원
        mCallingPid = origPid;
        mCallingUid = origUid;
        break;
    }
}
```

`mCallingPid`와 `mCallingUid`는 스레드 로컬 스토리지(TLS)에 저장된다. 드라이버가 `binder_transaction_data.sender_pid`와 `.sender_euid`에 기록한 값을 그대로 읽는다. 커널이 채운 값이므로 사용자 공간에서 수정할 수 없다.

### 2. checkCallingPermission() 동작 방식

```java
// frameworks/base/core/java/android/os/Binder.java
public static final boolean checkCallingPermission(String permission) {
    return checkPermission(permission, getCallingPid(), getCallingUid());
}

public static final boolean checkPermission(String permission,
        int pid, int uid) {
    if (uid == 0) {
        // root는 모든 권한 (시스템 프로세스)
        return true;
    }

    // ActivityManager의 checkUidPermission을 통해 PMS에 확인
    IActivityManager am = ActivityManager.getService();
    try {
        return am.checkPermission(permission, pid, uid)
                == PackageManager.PERMISSION_GRANTED;
    } catch (RemoteException e) {
        return false;
    }
}
```

```java
// 권한 확인의 전체 경로:
// 서비스.checkCallingPermission("android.permission.CAMERA")
//   → Binder.getCallingUid()  ← 드라이버 보증 UID
//   → AMS.checkPermission(permission, pid, uid)  ← Binder 호출
//   → PMS.checkUidPermission(permission, uid)    ← 패키지 권한 DB 조회
//   → PERMISSION_GRANTED or PERMISSION_DENIED

// 실제 서비스에서 사용 예:
// frameworks/base/services/core/java/com/android/server/camera/CameraServiceProxy.java
if (checkCallingOrSelfPermission(Manifest.permission.CAMERA)
        != PackageManager.PERMISSION_GRANTED) {
    throw new SecurityException("Caller does not have CAMERA permission");
}
```

### 3. clearCallingIdentity() / restoreCallingIdentity()

```java
// frameworks/base/core/java/android/os/Binder.java

// 호출자 신원을 지우고 자신의 신원으로 전환
// → 반환값: 이전 신원을 담은 토큰 (복원에 사용)
public static final native long clearCallingIdentity();

// 이전 신원으로 복원
public static final native void restoreCallingIdentity(long token);
```

```cpp
// frameworks/native/libs/binder/IPCThreadState.cpp
int64_t IPCThreadState::clearCallingIdentity()
{
    // 현재 calling UID/PID를 64비트 토큰으로 패킹
    int64_t token = ((int64_t)mCallingUid << 32) | mCallingPid;

    // 자기 자신의 UID/PID로 교체
    mCallingUid = getuid();
    mCallingPid = getpid();

    return token;
}

void IPCThreadState::restoreCallingIdentity(int64_t token)
{
    // 저장된 토큰으로 원래 신원 복원
    mCallingUid = (uid_t)(token >> 32);
    mCallingPid = (pid_t)(token & 0xFFFFFFFF);
}
```

```java
// 올바른 사용 패턴
// 시나리오: 서비스가 AMS를 대신 호출할 때 자기 신원을 써야 하는 경우
@Override
public void onTransact(int code, Parcel data, Parcel reply, int flags) {
    // 여기서 getCallingUid() = 클라이언트 UID

    final long identity = Binder.clearCallingIdentity();
    try {
        // 이 블록 안에서 getCallingUid() = 서비스 자신의 UID
        // 서비스가 다른 서비스를 호출할 때 자신의 권한으로 호출됨
        otherService.doSomethingRequiringSystemPermission();
    } finally {
        Binder.restoreCallingIdentity(identity);
        // 반드시 복원! 빠뜨리면 이후 권한 확인이 오염됨
    }

    // 다시 getCallingUid() = 클라이언트 UID
}
```

```java
// 잘못된 사용 패턴 (보안 취약점)
@Override
public void handleRequest(String sensitiveAction) {
    // ❌ 권한 확인 없이 clearCallingIdentity 사용
    long identity = Binder.clearCallingIdentity();
    try {
        // 클라이언트가 권한 없이도 이 코드가 서비스 권한으로 실행됨
        // 악성 앱이 clearCallingIdentity를 이용한 권한 우회 시도 가능
        doPrivilegedOperation(sensitiveAction);
    } finally {
        Binder.restoreCallingIdentity(identity);
    }
    // → 반드시 clearCallingIdentity 전에 권한 확인을 해야 함
}
```

### 4. WindowToken과 ActivityToken — 토큰 패턴의 실제 사용

```java
// frameworks/base/services/core/java/com/android/server/wm/WindowToken.java
// WindowToken: 각 윈도우 그룹(Activity의 윈도우 등)을 식별하는 토큰

class WindowToken extends WindowContainer<WindowState> {
    // token: IBinder (Binder 객체 = 고유 식별자)
    final IBinder token;

    WindowToken(WindowManagerService service, IBinder _token,
                int type, boolean persistOnEmpty, ...) {
        this.token = _token;
        // WMS가 이 토큰을 맵에 보관
        service.mTokenMap.put(token, this);
    }
}
```

```java
// ActivityRecord의 토큰 사용 (간략화)
// frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java
class ActivityRecord extends WindowToken {
    // appToken: AMS가 생성한 고유 Binder 객체
    // 이 토큰으로 AMS ↔ WMS가 동일한 Activity를 식별

    static ActivityRecord forToken(IBinder token) {
        return (ActivityRecord) ActivityTaskManagerService.sLocalActivityManager
                .mWindowOrganizerController.getActivityRecord(token);
    }
}
```

```java
// 앱 코드에서 보는 토큰 (Activity.getActivityToken())
// frameworks/base/core/java/android/app/Activity.java
public IBinder getActivityToken() {
    return mToken;  // AMS가 발급한 고유 Binder 토큰
    // 이 토큰이 있어야 WMS에서 이 Activity의 윈도우 조작 가능
}

// 실제 WindowManager.addView() 내부:
// → View의 LayoutParams에 token 설정
// → WMS.addWindow()에서 token 검증
// → mTokenMap에 있는 토큰인지 확인 → 없으면 BadTokenException
```

```java
// 토큰 패턴의 보안 의미:
// 1. AMS가 Activity 시작 시 고유 Binder 토큰 생성
// 2. 이 토큰을 앱 프로세스에 전달 (IApplicationThread를 통해)
// 3. 앱이 WMS.addView()를 호출할 때 이 토큰을 제시
// 4. WMS가 AMS에게 이 토큰이 유효한지 확인
// → 악성 앱이 임의 토큰을 만들어 다른 앱의 윈도우를 조작 불가
// → 토큰은 Binder 포인터 값 기반 → 추측/위조 불가
```

---

## 💻 실험으로 확인하기

```bash
# 앱의 Binder 토큰 확인 (WMS 관점)
adb shell dumpsys window tokens
# 출력 예:
# WindowToken{abc1234 type=2 android.os.BinderProxy@def5678}
#   → 각 윈도우 그룹의 토큰

# Activity 토큰 확인 (AMS 관점)
adb shell dumpsys activity activities
# Token: ActivityRecord{12345 u0 com.example/.MainActivity t42}
# → 각 Activity의 고유 토큰(ActivityRecord)

# 권한 확인 추적 (verbose 로그)
adb logcat -v time | grep -i "checkPermission\|SecurityException"

# UID로 앱 패키지 역추적
adb shell pm list packages --uid 10123
# uid:10123 packages:com.example.app
```

```java
// 코드로 Binder 토큰의 동일성 테스트
IBinder tokenA = new Binder();  // 프로세스 A에서 생성
// tokenA를 프로세스 B로 전달
// 프로세스 B가 받은 iBinder는 BinderProxy (다른 객체)
// 하지만 tokenA.equals(received_in_B)는 false (다른 인스턴스)
// → Binder 토큰은 참조 동등성이 아닌 드라이버 핸들로 비교됨
```

---

## ⚡ 성능 임팩트

```
getCallingUid() 비용:
  TLS에서 단순 읽기 → ~1 ns
  onTransact() 안에서 여러 번 호출해도 무시할 수 있는 비용

checkCallingPermission() 비용:
  내부에서 AMS로 Binder 호출 → ~30~100 μs
  매 트랜잭션마다 호출하면 오버헤드 누적
  → 캐싱 전략: 권한을 한 번 확인 후 결과를 메모리에 보관
  → checkSelfPermission()은 앱 내에서 캐시를 활용

clearCallingIdentity / restoreCallingIdentity:
  TLS 값 교환 + 패킹/언패킹 → ~10 ns
  비용 자체는 무시할 수준
  그러나 restoreCallingIdentity 누락 시 버그 비용은 무한대

WindowToken 조회:
  mTokenMap.get(token) → HashMap O(1)
  WMS 가 lock을 들고 있는 상황에서 조회 → contention 주의
```

---

## 🤔 트레이드오프

```
Binder 토큰(capability) 모델의 장점:
  ✅ 탈중앙화 권한 확인 (누가 토큰을 갖고 있는지가 권한)
  ✅ 네트워크 레이턴시 없음 (토큰 소지 자체가 증명)
  ✅ 위조 불가 (커널 드라이버가 Binder 객체 정체성 보증)
  ✅ 생명주기 연동 (Binder 객체가 GC되면 권한도 사라짐)

Binder 토큰(capability) 모델의 단점:
  ❌ 토큰 유출 시 권한 유출 (토큰을 악성 앱에 실수로 줌)
  ❌ 취소(revocation) 어려움 (토큰을 가진 쪽에서 반납 안 하면)
  ❌ 토큰 관리 복잡성 (누가 가졌는지 추적 필요)

clearCallingIdentity 사용 원칙:
  반드시 try-finally로 restoreCallingIdentity 보장
  clearCallingIdentity 전에 권한 확인 완료
  중첩 사용 금지 (복원 토큰이 뒤섞임)
  → AOSP 코드의 패턴을 그대로 따를 것
```

---

## 📌 핵심 정리

```
Binder 토큰 = capability
  Binder 객체 자체가 권한의 증거
  드라이버가 객체 정체성 보증 → 위조 불가
  토큰을 가진 자가 접근 가능

getCallingUid() / getCallingPid()
  드라이버가 트랜잭션 헤더에 기록한 sender_euid / sender_pid
  IPCThreadState TLS에서 읽음 → 1 ns 미만
  onTransact() 블록 안에서만 유효한 값

checkCallingPermission()
  getCallingUid() → AMS → PMS 권한 DB 조회
  ~30~100 μs → 남발 금지, 필요 시 캐싱

clearCallingIdentity / restoreCallingIdentity
  서비스가 다른 서비스를 자기 신원으로 호출할 때 사용
  반드시 try-finally 패턴으로 복원
  clearCallingIdentity 전에 권한 확인 완료할 것

토큰 패턴 실사용
  ActivityToken: AMS가 발급, WMS가 검증
  WindowToken: 윈도우 그룹 식별자
  → 악성 앱이 임의 토큰으로 시스템 조작 불가
```

---

## 🤔 생각해볼 문제

**Q1.** 서비스 A가 클라이언트 B를 위해 서비스 C를 호출할 때, C가 권한 확인을 하면 A의 권한과 B의 권한 중 어느 것이 확인되는가?

**Q2.** `IBinder` 객체를 `Bundle`에 넣어 `Intent`로 다른 앱에 전달하면 어떻게 되는가? 그 앱이 받은 IBinder로 무엇을 할 수 있는가?

**Q3.** Activity의 `getActivityToken()`으로 받은 IBinder를 WMS에 직접 전달해서 다른 Activity의 윈도우를 조작할 수 있는가?

> 💡 **해설**
>
> **Q1.** `clearCallingIdentity()`를 쓰지 않은 기본 상태에서, A가 C를 호출하면 A의 `getCallingUid()` 값은 A 자신의 UID다. 즉 C는 A의 권한을 확인한다. B의 권한은 확인되지 않는다. 이것이 서비스 체인에서 권한 누락이 발생하는 원인이다. A가 B에게 허락받지 않은 일을 C에게 해달라고 요청하는 "confused deputy" 취약점과 관련된다. 시스템 서비스들은 이 문제를 `checkCallingOrSelfPermission()` + 명시적 권한 확인으로 방어한다. `clearCallingIdentity()`를 써서 A의 신원으로 C를 호출하면, B가 A를 통해 C의 기능을 A의 권한으로 이용하는 셈이 되므로 남용에 주의해야 한다.
>
> **Q2.** `IBinder`를 `Bundle`에 넣어 인텐트로 보내면 Binder 토큰이 타깃 앱의 프로세스에 전달된다. 타깃 앱이 받은 `IBinder`는 원래 프로세스의 Binder 객체를 가리키는 `BinderProxy`다. 이것으로 `transact()`를 호출해 원래 Binder가 서비스인 경우 메서드를 원격 호출할 수 있다. 또는 단순 토큰으로 활용해 "이 토큰을 가진 앱만 접근 가능한 자원"을 식별하는 데 쓸 수 있다. 위험한 점은 토큰을 무분별하게 브로드캐스트 등으로 전달하면 원치 않는 프로세스가 토큰을 획득할 수 있다는 것이다.
>
> **Q3.** 불가능하다. WMS는 윈도우 조작 요청에 포함된 토큰을 `mTokenMap`에서 검색한다. 자신의 Activity 토큰은 자신의 Activity에 대한 항목만 있다. 다른 Activity의 토큰을 알고 있더라도, 그 토큰이 AMS가 생성한 유효한 ActivityRecord에 대응하는지 WMS가 AMS에 다시 검증을 요청한다. AMS는 토큰을 발급한 앱이 호출자와 동일한 UID를 가지는지, 같은 태스크인지 확인한다. 이 검증을 통과하지 못하면 `BadTokenException`이 발생한다. 따라서 다른 앱의 Activity 토큰을 입수했더라도 그것으로 WMS를 통해 다른 앱의 윈도우를 조작할 수 없다.

---

<div align="center">

**[⬅️ 이전: Binder 트랜잭션](./04-binder-transaction.md)** | **[다음: 한계와 함정 ➡️](./06-limits-and-pitfalls.md)**

</div>
