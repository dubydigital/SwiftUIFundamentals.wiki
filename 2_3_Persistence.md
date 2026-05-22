# 2 3 Persistence

Persistence is how apps save data locally using tools like UserDefaults, files, Keychain, Core Data, or SwiftData.

## Tiny Example

```swift
UserDefaults.standard.set(true, forKey: "hasSeenOnboarding")
let seen = UserDefaults.standard.bool(forKey: "hasSeenOnboarding")
```
