# 9 System Design

System design for iOS covers how large apps handle data, modules, sync, scaling, and product complexity.

## Tiny Example

```swift
protocol SyncEngine {
    func sync() async throws
}
```
