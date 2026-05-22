# 9 2 Sync Engines

Sync engines reconcile local and remote changes while handling conflicts, retries, and partial failures.

## Tiny Example

```swift
for change in pendingChanges {
    try await api.upload(change)
}
```
