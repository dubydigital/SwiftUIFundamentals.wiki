# 3 2 State Management

State management defines where data lives, who owns it, and how changes flow through SwiftUI views.

## Tiny Example

```swift
@State private var isOn = false
Toggle("Enabled", isOn: $isOn)
```
