# Links SDK 가이드 (Android)

딥링크(App Links + 커스텀 스키마) 수신, 디퍼드 딥링크 매칭, Install Referrer 연동을 지원합니다.

## AndroidManifest.xml 설정

딥링크를 수신할 Activity에 Intent Filter를 추가합니다.

```xml
<activity
    android:name=".MainActivity"
    android:launchMode="singleTask">

    <!-- App Links (HTTPS, 도메인 검증 필요) -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="your-platform.com" android:pathPrefix="/r/" />
    </intent-filter>

    <!-- 커스텀 스키마 -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="myapp" />
    </intent-filter>
</activity>
```

### launchMode="singleTask"

딥링크로 앱이 열릴 때 Activity가 중복 생성되는 것을 방지합니다. 이 설정이 없으면 동일한 Activity가 여러 개 생성될 수 있습니다. 반드시 `onNewIntent()`에서도 딥링크를 처리해야 합니다.

| launchMode | 동작 |
|------------|------|
| `singleTask` | 기존 인스턴스 재사용, `onNewIntent()`로 데이터 전달 (권장) |
| `singleTop` | 최상단에 있을 때만 재사용, 백스택에 있으면 새로 생성 |
| (미설정) | 항상 새 인스턴스 생성 -- 중복 문제 발생 |

## Quick Start

### 1. SDK 초기화 (Application.onCreate)

```kotlin
import com.am.core.AppManager
import com.am.core.AppManagerConfig
import com.am.core.LogLevel

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        AppManager.configure(this, AppManagerConfig(
            apiKey = "pk_your_api_key",
            serverUrl = "https://your-platform.com",
            logLevel = LogLevel.DEBUG
        ))
    }
}
```

### 2. 딥링크 핸들러 등록 + Intent 처리 (Activity)

```kotlin
import com.am.core.AppManager
import com.am.links.linksSDK

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 딥링크 핸들러 등록 (일반 딥링크 + 디퍼드 딥링크 모두 수신)
        AppManager.linksSDK.setDeepLinkHandler { result ->
            Log.d("Links", "딥링크 수신: ${result.url}")
            Log.d("Links", "디퍼드 여부: ${result.isDeferred}")

            // 딥링크 URL에 따라 화면 이동
            when {
                result.url.path == "/product" -> {
                    val productId = result.url.getQueryParameter("id")
                    // 상품 상세 화면으로 이동
                }
                result.url.path == "/event" -> {
                    // 이벤트 화면으로 이동
                }
            }
        }

        // Intent에서 딥링크 처리 (앱이 설치된 상태에서 링크 클릭 시)
        AppManager.linksSDK.handleIntent(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        // 앱이 이미 실행 중일 때 딥링크 수신
        AppManager.linksSDK.handleIntent(intent)
    }
}
```

## Intro/Splash 화면이 있는 경우

대부분의 앱은 런처 Activity가 `IntroActivity`(Splash)이고, 실제 딥링크 처리는 `MainActivity`에서 합니다. Intent Filter가 `IntroActivity`에 설정된 경우, Intent 데이터를 Main으로 전달해야 합니다.

```kotlin
// IntroActivity.kt
class IntroActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 초기화 로직 (스플래시 등) ...

        val mainIntent = Intent(this, MainActivity::class.java)
        // 딥링크로 진입한 경우 extras + URI 전달
        intent.extras?.let { mainIntent.putExtras(it) }
        intent.data?.let { mainIntent.data = it }
        startActivity(mainIntent)
        finish()
    }
}
```

> `intent.data`를 전달하지 않으면 `AppManager.linksSDK.handleIntent(intent)`에서 딥링크를 수신할 수 없습니다.

## Install Referrer 연동 (선택)

Play Store의 Install Referrer를 사용하면 디퍼드 딥링크 매칭 정확도를 높일 수 있습니다.

### 1. 의존성 추가

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.android.installreferrer:installreferrer:2.2")
}
```

### 2. Referrer 전달

```kotlin
import com.android.installreferrer.api.InstallReferrerClient
import com.android.installreferrer.api.InstallReferrerStateListener
import com.am.core.AppManager
import com.am.links.linksSDK

// Application.onCreate() 또는 MainActivity.onCreate()에서
val referrerClient = InstallReferrerClient.newBuilder(this).build()
referrerClient.startConnection(object : InstallReferrerStateListener {
    override fun onInstallReferrerSetupFinished(responseCode: Int) {
        if (responseCode == InstallReferrerClient.InstallReferrerResponse.OK) {
            val referrer = referrerClient.installReferrer.installReferrer
            AppManager.linksSDK.handleInstallReferrer(referrer)
            referrerClient.endConnection()
        }
    }
    override fun onInstallReferrerServiceDisconnected() {}
})
```

## 동작 흐름

### 앱이 설치된 경우

```
링크 클릭 → 중간 페이지 → Intent URL로 앱 열기 → handleIntent()
→ 딥링크 핸들러 호출 (isDeferred = false)
```

### 앱이 설치되지 않은 경우 (디퍼드)

```
링크 클릭 → 중간 페이지 → Play Store 이동 → 앱 설치 → 앱 실행
→ configure() 시 자동 디퍼드 매칭 → 딥링크 핸들러 호출 (isDeferred = true)
```

디퍼드 매칭은 디바이스 시그널(해상도, 언어, 타임존 등) 기반 확률적 매칭이며, 토큰 유효시간은 15분입니다.

## API

| 메서드 | 설명 |
|--------|------|
| `AppManager.linksSDK.setDeepLinkHandler(handler)` | 통합 딥링크 핸들러 등록 (일반 + 디퍼드) |
| `AppManager.linksSDK.handleIntent(intent)` | Intent에서 딥링크 처리 |
| `AppManager.linksSDK.checkDeferredDeepLink()` | 수동 디퍼드 체크 (configure 시 자동 호출됨) |
| `AppManager.linksSDK.handleInstallReferrer(referrer)` | Install Referrer 토큰 처리 |

## DeepLinkResult

| Property | Type | 설명 |
|----------|------|------|
| `url` | `Uri` | 딥링크 URL (예: `myapp://product/123`) |
| `isDeferred` | `Boolean` | 디퍼드 딥링크 여부 |
| `linkId` | `String?` | 서버 링크 ID (디퍼드 시) |
| `data` | `Map<String, Any>?` | 추가 데이터 (디퍼드 시) |
