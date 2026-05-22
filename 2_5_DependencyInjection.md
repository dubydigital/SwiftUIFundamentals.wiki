# 2 5 Dependency Injection

Dependency injection passes services into objects instead of hardcoding them, making code easier to test and swap.

## Tiny Example

```swift
struct ViewModel {
    let api: APIClient
}
```
