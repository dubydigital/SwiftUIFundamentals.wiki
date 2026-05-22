# 2 6 Notifications Communication

Notifications and communication patterns let different parts of an app send events without being tightly coupled.

## Tiny Example

```swift
NotificationCenter.default.post(
    name: .init("UserDidLogin"),
    object: nil
)
```
