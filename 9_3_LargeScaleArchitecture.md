# 9 3 Large Scale Architecture

Large-scale architecture keeps big apps modular, testable, and manageable across teams and features.

## Tiny Example

```swift
protocol FeatureModule {
    associatedtype RootView: View
    func makeRootView() -> RootView
}
```
