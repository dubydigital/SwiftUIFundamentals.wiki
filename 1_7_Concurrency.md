# 1 7 Concurrency

Concurrency allows Swift code to perform asynchronous work while keeping UI updates safe and responsive.

## Tiny Example

```swift
Task {
    await loadData()
}
```
