# 8 1 Combine

Combine is Apple's reactive framework for handling asynchronous streams of values over time.

## Tiny Example

```swift
let cancellable = publisher.sink { value in
    print(value)
}
```
