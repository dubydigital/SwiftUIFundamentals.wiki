# 9 1 Offlinefirst Apps

Offline-first apps prioritize local data first, then sync with the server when connectivity is available.

## Tiny Example

```swift
let localItems = try await store.fetchItems()
Task { try await syncEngine.sync() }
```
