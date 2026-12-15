# Ulinkly iOS SDK

The official iOS SDK for [Ulinkly](https://ulink.ly), a deep linking platform and Firebase Dynamic Links replacement. It creates, manages and handles Universal Links and deferred deep links in iOS apps.

[iOS (Swift) deep linking guide](https://ulink.ly/framework/ios-swift) | [Docs](https://docs.ulink.ly/getting-started/ios) | [Migrating from Firebase Dynamic Links](https://ulink.ly/migrate/firebase-dynamic-links)

## ULink SDKs

ULink ships native SDKs for every major mobile platform:

- **iOS** — [`ULinkSDK`](https://docs.ulink.ly/getting-started/ios?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios) (CocoaPods + SPM)
- **Android** — [`ly.ulink:ulink-sdk`](https://docs.ulink.ly/getting-started/android?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios) (Maven Central)
- **Flutter** — [`flutter_ulink_sdk`](https://docs.ulink.ly/getting-started/flutter?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios) (pub.dev)
- **React Native / Expo** — [`@ulinkly/react-native`](https://docs.ulink.ly/getting-started/react-native?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios) (npm)

## Features

- **Dynamic Link Creation**: Create dynamic links with customizable parameters
- **Unified Link Creation**: Create unified links with platform-specific URLs
- **Deep Link Resolution**: Resolve and handle incoming deep links
- **Session Management**: Automatic session tracking with app lifecycle handling
- **Installation Tracking**: Track app installations and user analytics
- **Universal Link Support**: Handle both custom URL schemes and universal links
- **Persistence**: Optional persistence of last resolved link data
- **Combine Integration**: Reactive streams for link resolution events

## AI-Assisted Setup

Using Claude Code, Cursor, Codex, or another AI coding agent? Install the ULink onboarding skill in one command:

```bash
npx skills add https://ulink.ly
```

Then ask your assistant to **"setup ulink"** — it'll detect your Xcode project, configure your ULink dashboard, set up Associated Domains and URL schemes in `Info.plist`, and verify Universal Links. Works with 50+ AI agents via the [open agent-skills CLI](https://github.com/vercel-labs/skills). [Learn more →](https://docs.ulink.ly/getting-started/ai-setup?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios)

## Requirements

- iOS 13.0+
- Swift 5.0+
- Xcode 12.0+

## Installation

### CocoaPods

Add the following line to your `Podfile`:

```ruby
pod 'ULinkSDK', '~> 1.2.4'
```

Then run:

```bash
pod install
```

### Swift Package Manager

Add the following dependency to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/mohn93/ios_ulink_sdk.git", from: "1.2.4")
]
```

Or add it through Xcode:
1. File → Add Package Dependencies
2. Enter the repository URL: `https://github.com/mohn93/ios_ulink_sdk.git`
3. Select version `1.2.4` or later

> **Note:** Swift Package Manager support requires version `1.0.10` or later. Earlier versions do not include a root `Package.swift` or lack Xcode 26 compatibility and will fail to resolve.

## Quick Start

### 1. Initialize the SDK

In your `AppDelegate.swift`:

```swift
import Combine
import ULinkSDK

// In your AppDelegate class: keeps the stream subscriptions alive
private var cancellables = Set<AnyCancellable>()

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

    let config = ULinkConfig(
        apiKey: "your-api-key",
        debug: true,
        enableDeepLinkIntegration: true
    )

    Task {
        do {
            let ulink = try await ULink.initialize(config: config)

            // Handle link resolution
            ulink.dynamicLinkStream.sink { resolvedData in
                print("Resolved link: \(resolvedData.slug ?? "unknown")")
                // Handle the resolved link data
            }.store(in: &cancellables)
        } catch {
            print("Failed to initialize ULink: \(error)")
        }
    }

    return true
}
```

### 2. Handle Incoming URLs

Add URL handling in your `AppDelegate.swift`:

```swift
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
    return ULink.handleIncomingURL(url)
}

func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb,
          let url = userActivity.webpageURL else {
        return false
    }
    return ULink.handleIncomingURL(url)
}
```

### 3. Create Links

#### Dynamic Links

```swift
let parameters = ULinkParameters.dynamic(
    domain: "links.shared.ly",
    slug: "my-dynamic-link",
    iosFallbackUrl: "https://apps.apple.com/app/myapp",
    androidFallbackUrl: "https://play.google.com/store/apps/details?id=com.myapp",
    fallbackUrl: "https://myapp.com",
    parameters: ["userId": "12345", "campaign": "summer2024"],
    socialMediaTags: SocialMediaTags(
        ogTitle: "Check out this awesome app!",
        ogDescription: "Download our app for the best experience",
        ogImage: "https://myapp.com/share-image.png"
    )
)

Task {
    do {
        let response = try await ULink.shared.createLink(parameters: parameters)
        print("Created link: \(response.url ?? "No URL")")
    } catch {
        print("Error creating link: \(error.localizedDescription)")
    }
}
```

#### Unified Links

```swift
let parameters = ULinkParameters.unified(
    domain: "links.shared.ly",
    slug: "my-unified-link",
    iosUrl: "myapp://content/123",
    androidUrl: "myapp://content/123",
    fallbackUrl: "https://myapp.com/content/123"
)

Task {
    do {
        let response = try await ULink.shared.createLink(parameters: parameters)
        print("Created unified link: \(response.url ?? "No URL")")
    } catch {
        print("Error creating unified link: \(error.localizedDescription)")
    }
}
```

#### Idempotent Link Creation

Pass `externalId` to avoid creating duplicates when the same share button is tapped repeatedly. ULink scopes the key to your project — repeat calls return the existing link instead of creating a new one. See the [docs](https://docs.ulink.ly/create-links/idempotent-link-creation?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios) for full semantics.

```swift
let parameters = ULinkParameters.unified(
    domain: "links.shared.ly",
    iosUrl: "myapp://post/456",
    androidUrl: "myapp://post/456",
    fallbackUrl: "https://myapp.com/post/456",
    externalId: "share:user:123:post:456"
)

let response = try await ULink.shared.createLink(parameters: parameters)
// First call:        creates link, returns 201
// Subsequent calls:  returns the same link, 200
```

### 4. Handle Resolved Links

```swift
// Using Combine
ULink.shared.dynamicLinkStream.sink { resolvedData in
    // Handle dynamic links
    if let slug = resolvedData.slug {
        navigateToContent(slug: slug, parameters: resolvedData.parameters)
    }
}.store(in: &cancellables)

ULink.shared.unifiedLinkStream.sink { resolvedData in
    // Handle unified links
    if let iosUrl = resolvedData.iosUrl {
        handleDeepLink(url: iosUrl)
    }
}.store(in: &cancellables)

// Get last resolved link
if let lastLink = ULink.shared.getLastLinkData() {
    print("Last resolved link: \(lastLink.slug ?? "unknown")")
}
```

### Query Parameter Passthrough

When a link has **`allowQueryPassthrough`** enabled (set via the ULink dashboard, REST API, or MCP — not a field in `ULinkParameters`), any query params appended to the link URL at click time (e.g. `?orderId=123`) are merged into the link's `parameters` before delivery. Passthrough values override stored params with the same key and always arrive as strings. This works on both direct app open and after a deferred install — no SDK changes needed.

```swift
ulink.dynamicLinkStream.sink { data in
    let orderId = data.parameters?["orderId"] as? String // e.g. "123"
}.store(in: &cancellables)
```

> **Note:** Passthrough values always arrive as strings and override any stored param with the same key. Enable `allowQueryPassthrough` on the link via the dashboard or REST API.

## Configuration

The `ULinkConfig` class provides various configuration options:

```swift
let config = ULinkConfig(
    apiKey: "your-api-key",                    // Required: Your ULink API key
    debug: true,                               // Enable debug logging
    enableDeepLinkIntegration: true,           // Enable automatic deep link handling
    autoCheckDeferredLink: true,               // Automatically check for deferred links on first launch
    persistLastLinkData: true,                 // Persist last resolved link
    lastLinkTimeToLive: 3600,                  // TTL for persisted link (seconds)
    clearLastLinkOnRead: false,                // Clear link data after reading
    redactAllParametersInLastLink: false,      // Redact all parameters in persisted link
    redactedParameterKeysInLastLink: ["token"] // Specific keys to redact
)
```

## URL Scheme Configuration

Add URL schemes to your app's `Info.plist`:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>com.yourapp.deeplink</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>yourapp</string>
        </array>
    </dict>
</array>
```

## Universal Links

For universal links, add associated domains to your app's entitlements:

```xml
<key>com.apple.developer.associated-domains</key>
<array>
    <string>applinks:yourdomain.com</string>
</array>
```

To check that your domain serves a valid `apple-app-site-association` file and that Apple's CDN has the current copy, use the free [AASA validator](https://ulink.ly/tools/apple-app-site-association-validator?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios). To check a link end to end, use the [deep link tester](https://ulink.ly/tools/deep-link-tester?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios).

## Session Management

The SDK automatically manages sessions based on app lifecycle:

```swift
// Check current session
if ULink.shared.hasActiveSession() {
    print("Session ID: \(ULink.shared.getCurrentSessionId() ?? "none")")
}

// Get session state
let state = ULink.shared.getSessionState()
print("Session state: \(state)")
```

## Error Handling

The SDK provides specific error types:

```swift
do {
    let response = try await ULink.shared.createLink(parameters: parameters)
} catch ULinkError.notInitialized {
    print("SDK not initialized")
} catch ULinkError.invalidConfiguration {
    print("Invalid configuration")
} catch ULinkError.networkError {
    print("Network error")
} catch {
    print("Other error: \(error.localizedDescription)")
}
```

## Testing

The SDK includes a test app demonstrating all features. To run the test app:

1. Open the project in Xcode
2. Select the `ULinkSDKExample` target
3. Update the API key in `AppDelegate.swift`
4. Build and run

## API Reference

### ULink

Main SDK class providing all functionality.

#### Methods

- `initialize(config:)` - Initialize the SDK (async throws)
- `createLink(parameters:)` - Create a dynamic or unified link
- `resolveLink(url:)` - Resolve a ULink URL
- `handleIncomingURL(_:)` - Handle incoming URLs
- `getLastLinkData()` - Get last resolved link data
- `getInitialDeepLink()` - Get initial deep link that launched the app
- `getInstallationId()` - Get the installation ID
- `getInstallationInfo()` - Get installation info including reinstall detection
- `isReinstall()` - Check if current installation is a reinstall
- `hasActiveSession()` - Check if there's an active session
- `getCurrentSessionId()` - Get the current session ID
- `getSessionState()` - Get the current session state

#### Properties

- `dynamicLinkStream` - Publisher for dynamic link resolution events
- `unifiedLinkStream` - Publisher for unified link resolution events
- `onReinstallDetected` - Publisher that emits when a reinstall is detected
- `logStream` - Publisher for SDK log entries (debug mode only)

> **Note:** `onLink` and `onUnifiedLink` are deprecated aliases for `dynamicLinkStream` and `unifiedLinkStream` respectively. They are retained for backward compatibility but new code should use the newer names.

### ULinkConfig

Configuration class for SDK initialization.

### ULinkParameters

Parameters for link creation with factory methods:

- `dynamic(...)` - Create dynamic link parameters
- `unified(...)` - Create unified link parameters

### ULinkResolvedData

Data structure for resolved link information.

## License

MIT License. See LICENSE file for details.

## Support

For support, please contact support@ulink.ly or visit our documentation at [https://docs.ulink.ly](https://docs.ulink.ly/?utm_source=github&utm_medium=readme&utm_campaign=sdk-ios)