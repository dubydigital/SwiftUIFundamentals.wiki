# 3 8 Performance

SwiftUI performance focuses on reducing unnecessary work, controlling identity, and using lazy containers wisely.

## Tiny Example

```swift
LazyVStack {
    ForEach(items) { Text($0.name) }
}
```
