# 1 4 Protocol Oriented Programming

Protocol-oriented programming uses protocols and extensions to define shared behavior without requiring inheritance.

## Tiny Example

```swift
protocol Trackable { var id: String { get } }
struct Order: Trackable { let id: String }
```
