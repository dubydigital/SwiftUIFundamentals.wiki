# 1 8 Swift Type System

The Swift type system helps model data safely using concrete types, protocols, opaque types, and existentials.

## Tiny Example

```swift
func makeTitle() -> some StringProtocol {
    "Home"
}
```
