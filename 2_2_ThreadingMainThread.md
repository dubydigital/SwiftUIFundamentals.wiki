# 2 2 Threading Main Thread

Threading and the main thread are about keeping UI updates on the main thread while background work runs elsewhere.

## Tiny Example

```swift
await MainActor.run {
    title = "Updated"
}
```
