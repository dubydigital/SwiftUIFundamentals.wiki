# 1 5 Generics

Generics let you write reusable code that works with many types while preserving type safety.

## Tiny Example

```swift
func echo<T>(_ value: T) -> T { value }
echo("Swift")
```
