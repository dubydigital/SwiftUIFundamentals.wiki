# 3 7 Interoperability

Interoperability is how SwiftUI works with UIKit views and view controllers when native SwiftUI APIs are not enough.

## Tiny Example

```swift
struct WrappedView: UIViewRepresentable {
    func makeUIView(context: Context) -> UIView { UIView() }
    func updateUIView(_ view: UIView, context: Context) {}
}
```
