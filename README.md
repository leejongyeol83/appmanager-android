# AppManager SDK for Android

Links, Guard, Push, Table 4개 서비스를 하나의 SDK로 통합한 Android 플랫폼 패키지.
1회 초기화로 딥링크(Links), 보안 탐지(Guard), 푸시 알림(Push), 데이터 테이블(Table) 서비스를 모두 사용할 수 있다.

## 요구사항

- Android API 21+ (minSdk 21)
- Kotlin 1.9+
- Java 17+

## 설치 (GitHub Packages)

### 1. GitHub 인증 설정

`~/.gradle/gradle.properties`에 GitHub 인증 정보 추가:

```properties
gprUser=YOUR_GITHUB_USERNAME
gprKey=YOUR_GITHUB_TOKEN
```

> GitHub Token은 `read:packages` 권한이 필요합니다.

### 2. Repository 추가

**Kotlin DSL** (`settings.gradle.kts`):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.pkg.github.com/leejongyeol83/appmanager-android")
            credentials {
                username = providers.gradleProperty("gprUser").orNull
                password = providers.gradleProperty("gprKey").orNull
            }
        }
    }
}
```

**Groovy** (`settings.gradle`):

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.pkg.github.com/leejongyeol83/appmanager-android")
            credentials {
                username = gprUser
                password = gprKey
            }
        }
    }
}
```

### 3. 의존성 추가

**Kotlin DSL** (`build.gradle.kts`):

```kotlin
dependencies {
    // BOM으로 버전 통합 관리 — 버전은 여기서 한번만 지정
    implementation(platform("com.am:appmanager-bom:1.0.0"))

    // 필수
    implementation("com.am:appmanager-core")

    // 필요한 서비스만 선택
    implementation("com.am:appmanager-links")
    implementation("com.am:appmanager-guard")
    implementation("com.am:appmanager-push")
}
```

**Groovy** (`build.gradle`):

```groovy
dependencies {
    // BOM으로 버전 통합 관리 — 버전은 여기서 한번만 지정
    implementation platform('com.am:appmanager-bom:1.0.0')

    // 필수
    implementation 'com.am:appmanager-core'

    // 필요한 서비스만 선택
    implementation 'com.am:appmanager-links'
    implementation 'com.am:appmanager-guard'
    implementation 'com.am:appmanager-push'
}
```

### 4. 모듈 구성

| 모듈 | 설명 | 의존성 |
|------|------|--------|
| appmanager-core | Core (필수) — Config, Logger, HttpClient, Table | - |
| appmanager-links | 딥링크/스마트 링크 | core |
| appmanager-guard | 보안 탐지 (루팅, 에뮬레이터, 후킹 등) | core |
| appmanager-push | 푸시 알림 (FCM) | core |

> `appmanager-core`는 모든 서비스의 기반이므로 반드시 포함해야 한다.
> 서비스 모듈은 필요한 것만 선택하면 된다 (예: Links만, Guard + Push만 등).

## Quick Start

### 전체 서비스 사용

```kotlin
import com.am.core.AppManager
import com.am.core.AppManagerConfig
import com.am.core.GuardOptions
import com.am.core.LogLevel
import com.am.links.LinksManager
import com.am.guard.GuardManager
import com.am.push.PushManager

// Application.onCreate()에서 호출
AppManager.configure(
    context = this,
    config = AppManagerConfig(
        apiKey = "pk_your_api_key",
        serverUrl = "https://your-platform.com",
        logLevel = LogLevel.DEBUG,
        guard = GuardOptions(
            enableRootDetection = true,
            enableEmulatorDetection = true,
            detectionInterval = 60
        )
    )
)

// Links — 딥링크 핸들러 등록
AppManager.linksSDK.setDeepLinkHandler { result ->
    Log.d("Links", "딥링크 수신: ${result.url}, 디퍼드: ${result.isDeferred}")
}

// Guard — 보안 탐지 시작
AppManager.guardSDK.initialize(callback = this)
AppManager.guardSDK.startDetection()

// Push — 디바이스 등록
AppManager.pushSDK.register(userId = "user123")
AppManager.pushSDK.setPushHandler { message ->
    Log.d("Push", "푸시 탭: ${message.title}")
}
```

### Links만 사용

```kotlin
import com.am.core.AppManager
import com.am.core.AppManagerConfig

AppManager.configure(
    context = this,
    config = AppManagerConfig(
        apiKey = "pk_your_api_key",
        serverUrl = "https://your-platform.com"
    )
)

AppManager.linksSDK.setDeepLinkHandler { result ->
    Log.d("Links", "딥링크: ${result.url}")
}
```

### Guard만 사용

```kotlin
import com.am.core.AppManager
import com.am.core.AppManagerConfig
import com.am.core.GuardOptions

AppManager.configure(
    context = this,
    config = AppManagerConfig(
        apiKey = "pk_your_api_key",
        serverUrl = "https://your-platform.com",
        guard = GuardOptions(
            enableRootDetection = true,
            enableDebuggerDetection = true,
            enableHookingDetection = true
        )
    )
)

AppManager.guardSDK.initialize(callback = this)
AppManager.guardSDK.startDetection()
```

### Push만 사용

```kotlin
import com.am.core.AppManager
import com.am.core.AppManagerConfig

AppManager.configure(
    context = this,
    config = AppManagerConfig(
        apiKey = "pk_your_api_key",
        serverUrl = "https://your-platform.com"
    )
)

AppManager.pushSDK.register(userId = "user123")
AppManager.pushSDK.setPushHandler { message ->
    Log.d("Push", "푸시 탭: ${message.title}")
}
```

## API 요약

### AppManagerConfig

```kotlin
AppManagerConfig(
    apiKey: String,              // API 키 (pk_ 접두사)
    serverUrl: String,           // 서버 URL
    logLevel: LogLevel = NONE,   // 로그 레벨 (NONE, ERROR, WARN, INFO, DEBUG)
    guard: GuardOptions = GuardOptions()  // Guard 옵션
)
```

### Links API

| 메서드 | 설명 |
|--------|------|
| `setDeepLinkHandler(handler)` | 통합 딥링크 핸들러 등록 |
| `handleDeepLink(uri)` | 딥링크 처리 |
| `checkDeferredDeepLink()` | 디퍼드 딥링크 수동 체크 |

### Guard API

| 메서드 | 설명 |
|--------|------|
| `initialize(callback)` | Guard 초기화 (서버 정책 fetch) |
| `setCallback(callback)` | Guard 콜백 설정 |
| `startDetection()` | 주기적 보안 탐지 시작 |
| `stopDetection()` | 주기적 탐지 중지 |
| `runDetection()` | 즉시 1회 탐지 실행 |
| `stop()` | Guard 완전 종료 및 리소스 해제 |

### Push API

| 메서드 | 설명 |
|--------|------|
| `register(userId)` | 디바이스 서버 등록 |
| `setPushHandler(handler)` | 푸시 알림 탭 핸들러 등록 |
| `handleNotification(data)` | 알림 탭 처리 |
| `setAllowPush(allow)` | 전체 푸시 수신 허용/거부 |
| `setDND(enabled, startTime, endTime)` | 방해금지 시간 설정 |
| `getInbox(page, size, callback)` | 메시지함 조회 |
| `getBadgeCount(callback)` | 미열람 메시지 수 조회 |
| `logout(disablePush)` | 로그아웃 |

### Table API

| 메서드 | 설명 |
|--------|------|
| `get(tableName, callback)` | 테이블 데이터 조회 |

```kotlin
// 사용 예시
AppManager.tableSDK.get("app_version") { result ->
    when (result) {
        is ApiResult.Success -> {
            val version = result.data.rows.first()["version"]  // "1.0.1"
        }
        is ApiResult.Error -> { /* 에러 처리 */ }
    }
}
```

> Table은 core에 내장되어 있어 `appmanager-core`만으로 사용 가능 (별도 모듈 불필요).
> SDK는 조회 전용이며, 데이터 등록/수정/삭제는 대시보드에서 수행한다.

## 서비스 접근 방법

각 서비스 매니저는 `AppManager`의 프로퍼티로 접근한다:

```kotlin
AppManager.linksSDK   // LinksManager
AppManager.guardSDK   // GuardManager
AppManager.pushSDK    // PushManager
AppManager.tableSDK   // TableManager (core 내장)
```

> `configure()` 호출 전에 접근하면 `IllegalStateException`이 발생한다.

## 라이선스

Copyright (c) 2026. All rights reserved.
