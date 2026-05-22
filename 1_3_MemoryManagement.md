# 1 3 Memory Management

Memory management is about how Swift uses ARC to keep objects alive only while they are still needed.

## Tiny Example

```swift
class Owner { weak var pet: Pet? }
class Pet {}
```
