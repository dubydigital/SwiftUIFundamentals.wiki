# 2 1 App Lifecycle

App lifecycle explains how an iOS app launches, enters the background, resumes, and responds to system state changes.

## Tiny Example

```swift
@Environment(\.scenePhase) var scenePhase
// Watch active, inactive, background.
```
