# 3 1 Swift UIMental Model

The SwiftUI mental model is that state changes produce new view descriptions that SwiftUI diffs and renders.

## Tiny Example

```swift
@State private var count = 0
Text("Count: \(count)")
```
