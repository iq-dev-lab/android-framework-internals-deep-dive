# Binder 아키텍처 — 드라이버·프록시·스텁의 4계 구조

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `/dev/binder` 커널 드라이버는 정확히 어떤 일을 하는가?
- 클라이언트 코드가 서비스를 호출할 때 실제 경로는 클라이언트 → 프록시 → 드라이버 → 스텁 → 서비스인가?
- `IBinder` 인터페이스가 왜 모든 것의 기반인가?
- 네이티브 레이어(`libbinder`)와 자바 레이어(`android.os.IBinder`)는 어떻게 연결되는가?
- `BpBinder`와 `BBinder`의 차이는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### Binder의 4계 구조

Binder는 단일 컴포넌트가 아니다. 네 개의 계층이 협력해서 "마치 로컬 객체를 호출하는 것처럼 보이는 원격 호출"을 만들어낸다.

```
클라이언트 프로세스              커널                서비스 프로세스
┌─────────────────────┐    ┌──────────┐    ┌─────────────────────────┐
│  앱 코드             │    │          │    │  서비스 구현체            │
│  (메서드 호출)        │    │  Binder  │    │  (실제 로직)             │
│        ↓             │    │  Driver  │    │        ↑                │
│  프록시(BpInterface)  │───▶│          │───▶│  스텁(BnInterface)       │
│  (가짜 구현체)        │    │/dev/binder│   │  (진짜 구현체 앞단)      │
└─────────────────────┘    └──────────┘    └─────────────────────────┘
      Layer 1 (Client)      Layer 2 (Kernel)    Layer 3 (Service)
```

계층 1은 클라이언트 코드다. 개발자가 직접 작성하는 앱 코드로, 서비스를 "로컬 객체"처럼 호출한다.

계층 2는 프록시다. 인터페이스를 구현하지만 실제 로직은 없다. 호출을 Parcel로 직렬화해서 Binder 드라이버에 전달하는 역할만 한다.

계층 3은 커널 드라이버(`/dev/binder`)다. 트랜잭션을 수신 프로세스로 라우팅하고, 신원 정보를 주입하고, 메모리 복사를 1회로 처리한다.

계층 4는 스텁과 서비스다. 스텁이 Parcel을 역직렬화해서 실제 서비스 구현 메서드를 호출한다.

---

## 😱 잘못된 이해

### Before: 프록시와 스텁이 단순히 "래퍼"라는 오해

```java
// ❌ 잘못된 이해
// 프록시는 그냥 코드를 서비스로 "전달"하는 얇은 래퍼

// ✅ 실제
// 프록시 = 완전한 인터페이스 구현체, 하지만 내부 로직 없음
// → 모든 메서드가 Parcel 직렬화 + ioctl 호출로 구현됨

// 스텁 = 역직렬화 + 디스패치 담당
// → Parcel을 받아 올바른 메서드를 올바른 인자로 호출
```

### Before: `IBinder`가 자바 인터페이스일 뿐이라는 오해

```
❌ 잘못된 이해
IBinder는 그냥 자바 마커 인터페이스

✅ 실제
IBinder는 Binder 객체 참조의 핵심 추상화
  - 로컬 Binder (같은 프로세스): IBinder → Binder(BBinder 서브클래스)
  - 원격 Binder (다른 프로세스): IBinder → BinderProxy(BpBinder 래퍼)
  - 두 경우 모두 transact() 메서드로 통신
  - 클라이언트는 로컬인지 원격인지 몰라도 됨
```

---

## ✨ 올바른 이해와 패턴

### IBinder 계층도 (네이티브)

```
// frameworks/native/include/binder/IBinder.h
class IBinder : public virtual RefBase {
public:
    virtual status_t    transact(uint32_t code,
                                  const Parcel& data,
                                  Parcel* reply,
                                  uint32_t flags = 0) = 0;
    // ...
};

// 두 가지 구현체:
// BBinder: 서비스 측 (같은 프로세스 내 실제 객체)
class BBinder : public IBinder {
    // onTransact()를 서브클래스에서 오버라이드
};

// BpBinder: 클라이언트 측 (원격 객체에 대한 로컬 핸들)
class BpBinder : public IBinder {
    // transact() → ioctl(BINDER_WRITE_READ) 호출
};
```

### IBinder 계층도 (자바)

```
// frameworks/base/core/java/android/os/IBinder.java
public interface IBinder {
    public boolean transact(int code, Parcel data, Parcel reply, int flags)
        throws RemoteException;
}

// 두 가지 구현체:
// Binder: 서비스 측 자바 객체 (BBinder 대응)
public class Binder implements IBinder {
    // onTransact()를 서브클래스에서 오버라이드
}

// BinderProxy: 원격 객체 핸들 (BpBinder를 감싼 자바 래퍼)
final class BinderProxy implements IBinder {
    // transact() → JNI → BpBinder.transact() → ioctl
}
```

---

## 🔬 내부 동작 원리

### 1. `/dev/binder` 커널 드라이버의 역할

```c
// drivers/android/binder.c (단순화)
// Binder 드라이버는 character device로 등록됨

static const struct file_operations binder_fops = {
    .owner = THIS_MODULE,
    .poll = binder_poll,
    .unlocked_ioctl = binder_ioctl,     // 핵심: ioctl 처리
    .compat_ioctl = compat_ptr_ioctl,
    .mmap = binder_mmap,                // 핵심: 수신 버퍼 매핑
    .open = binder_open,
    .flush = binder_flush,
    .release = binder_release,
};

// binder_ioctl이 처리하는 주요 명령:
// BINDER_WRITE_READ      → 트랜잭션 송/수신 (핵심 통신)
// BINDER_SET_MAX_THREADS → 서비스 스레드 풀 크기 설정
// BINDER_SET_CONTEXT_MGR → ServiceManager 등록
// BINDER_VERSION         → 드라이버 버전 확인
```

드라이버의 세 가지 핵심 책임:

**a) 트랜잭션 라우팅**: 클라이언트가 `ioctl(BINDER_WRITE_READ)`를 호출하면 드라이버가 타깃 프로세스(서비스)로 데이터를 라우팅한다.

**b) 신원 주입**: 트랜잭션 헤더에 `sender_pid`와 `sender_euid`를 기록한다. 서비스 측에서 `getCallingPid()`/`getCallingUid()`를 호출하면 이 값이 반환된다.

**c) 메모리 매핑**: `binder_mmap()`으로 서비스 프로세스에 커널 버퍼를 매핑해두어 1회 복사를 가능하게 한다.

### 2. BpInterface (클라이언트 프록시)와 BnInterface (서비스 스텁)

```cpp
// frameworks/native/include/binder/IInterface.h

// 프록시의 기반 (Bp = Binder Proxy)
template<typename INTERFACE>
class BpInterface : public INTERFACE, public BpRefBase {
public:
    explicit BpInterface(const sp<IBinder>& remote);
    // remote → BpBinder 인스턴스 (원격 서비스 핸들)
};

// 스텁의 기반 (Bn = Binder Native)
template<typename INTERFACE>
class BnInterface : public INTERFACE, public BBinder {
public:
    virtual sp<IInterface> queryLocalInterface(const String16& _descriptor);
    virtual const String16& getInterfaceDescriptor() const;
    // onTransact()를 자동 생성 코드가 오버라이드
};
```

IServiceManager를 예시로 보면:

```cpp
// frameworks/native/libs/binder/include/binder/IServiceManager.h
class IServiceManager : public IInterface {
public:
    DECLARE_META_INTERFACE(ServiceManager)
    virtual sp<IBinder> getService(const String16& name) const = 0;
    virtual sp<IBinder> checkService(const String16& name) const = 0;
    virtual status_t addService(const String16& name,
                                const sp<IBinder>& service, ...) = 0;
};

// 자동 생성된 프록시:
class BpServiceManager : public BpInterface<IServiceManager> {
    sp<IBinder> getService(const String16& name) const override {
        Parcel data, reply;
        data.writeInterfaceToken(IServiceManager::getInterfaceDescriptor());
        data.writeString16(name);
        remote()->transact(GET_SERVICE_TRANSACTION, data, &reply);
        // → BpBinder.transact() → ioctl(BINDER_WRITE_READ)
        return reply.readStrongBinder();
    }
};

// 자동 생성된 스텁:
class BnServiceManager : public BnInterface<IServiceManager> {
    status_t onTransact(uint32_t code, const Parcel& data,
                        Parcel* reply, uint32_t flags) override {
        switch (code) {
            case GET_SERVICE_TRANSACTION: {
                CHECK_INTERFACE(IServiceManager, data, reply);
                String16 name = data.readString16();
                sp<IBinder> b = getService(name); // 실제 구현 호출
                reply->writeStrongBinder(b);
                return NO_ERROR;
            }
            // ...
        }
    }
};
```

### 3. 자바 레이어와 네이티브 레이어의 매핑

자바 `Binder`는 JNI를 통해 네이티브 `BBinder`와 연결된다.

```java
// frameworks/base/core/java/android/os/Binder.java
public class Binder implements IBinder {
    private final long mObject;  // 네이티브 JavaBBinder* 포인터

    public Binder(@Nullable String descriptor) {
        mObject = getNativeBBinderHolder(); // JNI: 네이티브 객체 생성
    }

    protected boolean onTransact(int code, @NonNull Parcel data,
                                  @Nullable Parcel reply, int flags)
            throws RemoteException {
        // 서브클래스(AIDL 생성 Stub)가 오버라이드
        return false;
    }
}
```

```cpp
// frameworks/base/core/jni/android_util_Binder.cpp
// JavaBBinder: BBinder를 상속해서 자바 Binder.onTransact()를 호출
class JavaBBinder : public BBinder {
    status_t onTransact(uint32_t code, const Parcel& data,
                        Parcel* reply, uint32_t flags) override {
        JNIEnv* env = ...;
        // javaObject의 execTransact() → Binder.onTransact() 호출
        jboolean res = env->CallBooleanMethod(mObject, gBinderOffsets.mExecTransact,
                                              code, ...);
        return res ? NO_ERROR : UNKNOWN_TRANSACTION;
    }
};
```

자바 `BinderProxy`는 네이티브 `BpBinder`를 감싼다.

```java
// frameworks/base/core/java/android/os/BinderProxy.java
final class BinderProxy implements IBinder {
    private final long mNativeData;  // 네이티브 BpBinder* 포인터

    public boolean transact(int code, Parcel data, Parcel reply, int flags)
            throws RemoteException {
        // JNI: BpBinder.transact() 호출
        return transactNative(code, data, reply, flags);
    }
}
```

### 4. ServiceManager — Binder의 디렉토리 서비스

```
// 전체 구조에서 ServiceManager의 위치
앱 시작 시:
  ServiceManager.getService("activity")
      → BpServiceManager.getService()
      → ioctl(Binder 드라이버)  // handle 0번이 ServiceManager
      → ServiceManagerService.getService()
      → IActivityManager.Stub.asInterface(IBinder) 반환
      → BpActivityManager 생성 (원격 AMS 핸들)

이후 AMS 호출:
  am.startActivity(intent, ...)
      → BpActivityManager.startActivity()
      → ioctl(Binder 드라이버)
      → AMS.onTransact() → startActivity() 실제 실행
```

ServiceManager 자체가 특수한 Binder 노드다. 드라이버에서 핸들 번호 0으로 항상 예약돼 있어, 모든 프로세스가 ServiceManager에 등록된 서비스를 이름으로 찾을 수 있다.

---

## 💻 실험으로 확인하기

```bash
# ServiceManager에 등록된 서비스 목록
adb shell service list
# 출력 예:
# Found 96 services:
# 0 manager: [android.os.IServiceManager]
# 1 activity: [android.app.IActivityManager]
# 2 account: [android.accounts.IAccountManager]
# ...

# 특정 서비스의 IBinder 정보 확인
adb shell dumpsys activity | head -20

# Binder 프로세스별 노드(객체) 수 확인
adb shell cat /sys/kernel/debug/binder/proc/<system_server_pid>
# → 노드(BBinder), 참조(BpBinder 핸들), 스레드 정보 출력

# system_server PID 확인
adb shell pidof system_server

# Binder 전체 상태 덤프
adb shell cat /sys/kernel/debug/binder/state
```

```java
// 코드로 IBinder의 로컬/원격 여부 확인
IBinder binder = ServiceManager.getService("activity");
Log.d("Test", "isBinderAlive: " + binder.isBinderAlive());
// BinderProxy이면 BpBinder.isAlive() → 원격 서비스 생존 여부
// 로컬 Binder이면 항상 true
```

---

## ⚡ 성능 임팩트

```
레이어별 오버헤드 (아키텍처 이해용 참고치):

자바 → JNI 전환:           ~1~2 μs
Parcel 직렬화 (소형):       ~5~20 μs (데이터 크기 비례)
ioctl (Binder 드라이버):    ~10~50 μs (스케줄링 포함)
컨텍스트 스위치 (프로세스):  ~5~30 μs
역직렬화:                   ~5~20 μs

왕복 총합 (소형 트랜잭션):   ~30~120 μs

최적화 포인트:
  - 자바 ↔ 네이티브 경계 최소화: JNI 오버헤드 절감
  - Parcel 재사용: obtain()/recycle() 패턴
  - FLAG_ONEWAY: 응답 대기 없음 → 절반 이하로 줄어듦
  - 배치 처리: 여러 호출을 한 트랜잭션에 묶기 (단, 복잡도 증가)
```

---

## 🤔 트레이드오프

```
4계 레이어 구조의 장점:
  ✅ 클라이언트 코드가 IPC 세부를 모름 (투명성)
  ✅ 동일한 인터페이스로 로컬/원격 객체 통일 처리
  ✅ 언어 중립 (C++ BpBinder ↔ Java BinderProxy 호환)
  ✅ 스텁 생성 자동화 (AIDL)

4계 레이어 구조의 단점:
  ❌ 레이어마다 오버헤드 누적 (자바→JNI→네이티브→ioctl)
  ❌ 스택 트레이스 추적이 어려움 (레이어 경계에서 끊김)
  ❌ 서비스 추가 시 AIDL + Stub + Proxy + Registration 필요

자바와 네이티브 레이어 분리:
  장점: 자바 앱이 C++ 서비스와 통신 가능
  단점: JNI 경계가 디버깅 복잡도를 높임
  → Android Studio의 LLDB native debugger 연동 필요
```

---

## 📌 핵심 정리

```
4계 구조
  클라이언트 → 프록시(BpInterface) → /dev/binder 드라이버
            ← 스텁(BnInterface) ← 서비스 구현

핵심 타입
  IBinder       모든 Binder 객체의 기반 인터페이스 (transact 핵심)
  BBinder       서비스 측 구현 기반 (onTransact 오버라이드)
  BpBinder      클라이언트 측 원격 핸들 (transact → ioctl)
  BnInterface   C++ 스텁 기반 클래스
  BpInterface   C++ 프록시 기반 클래스
  Binder(Java)  자바 BBinder (JNI로 JavaBBinder에 연결)
  BinderProxy   자바 BpBinder 래퍼

/dev/binder 드라이버의 3대 책임
  1. 트랜잭션 라우팅 (클라이언트 → 서비스)
  2. 신원 주입 (sender_pid, sender_euid)
  3. mmap 기반 1회 복사

ServiceManager
  핸들 0번의 특수 노드
  모든 서비스의 이름 → Binder 핸들 디렉토리
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 프로세스 안에서 `Binder`(BBinder 서브클래스) 객체를 `IBinder`로 받아 `transact()`를 호출하면 드라이버를 거치는가, 아닌가? 어떻게 최적화되는가?

**Q2.** `ServiceManager`가 Binder 핸들 0번으로 예약된 이유는 무엇인가? 0번이 아니라면 클라이언트가 ServiceManager를 어떻게 찾을 수 있는가?

**Q3.** AIDL 없이 직접 `transact()`/`onTransact()`를 구현하는 경우는 언제인가? 그 경우의 위험은?

> 💡 **해설**
>
> **Q1.** 같은 프로세스 내에서 `IBinder`가 실제 `Binder`(로컬) 인스턴스를 가리키면 드라이버를 거치지 않는다. `BBinder.transact()`가 직접 `onTransact()`를 호출한다. `BpBinder`와 달리 ioctl이 없다. Binder 드라이버는 프로세스 간 경계에서만 개입한다. 이 덕분에 같은 프로세스 안에서 서비스를 사용하면 IPC 오버헤드가 없다. `queryLocalInterface()`가 이 최적화의 진입점이다. AIDL 생성 `Stub.asInterface()`는 먼저 `queryLocalInterface()`를 시도해 로컬 객체를 반환하고, 실패 시에만 프록시를 생성한다.
>
> **Q2.** 핸들 0번은 Binder 드라이버가 ServiceManager를 위해 특별히 예약한 번호다. `BINDER_SET_CONTEXT_MGR` ioctl을 호출하면 호출 프로세스가 핸들 0번 소유자로 등록된다. `servicemanager` 데몬이 부팅 직후 이것을 호출한다. 클라이언트는 어떤 드라이버 핸들이 ServiceManager인지 하드코딩된 0번으로 알 수 있다. 0번이 없다면 "ServiceManager의 주소"를 알려주는 또 다른 부트스트랩 메커니즘이 필요해지고, 닭-달걀 문제가 생긴다.
>
> **Q3.** AIDL 없이 직접 구현하는 경우는 주로 성능-크리티컬한 시스템 레벨 코드, 또는 AIDL이 지원하지 않는 특수 타입을 주고받을 때다. 위험은 두 가지다. 첫째, 트랜잭션 코드(code 인자) 충돌이 쉽게 발생한다. 스텁과 프록시의 코드 번호가 다르면 잘못된 메서드가 호출된다. 둘째, 버전 불일치 처리가 없다. AIDL은 인터페이스 버전 관리를 지원하지만 수동 구현은 버전 체크를 직접 해야 한다. 시스템 서비스가 앱보다 먼저 업데이트되면 ABI 불일치로 크래시가 발생할 수 있다.

---

<div align="center">

**[⬅️ 이전: Binder가 푸는 문제](./01-why-binder.md)** | **[다음: AIDL ➡️](./03-aidl.md)**

</div>
