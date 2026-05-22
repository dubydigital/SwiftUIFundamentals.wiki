# 5 Data Layer

The data layer manages API calls, persistence, caching, models, and transformation between remote and local data.

## Tiny Example

```swift
struct Repository {
    let api: APIClient
    let cache: Cache
}
```
