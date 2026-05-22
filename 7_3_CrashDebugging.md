# 7 3 Crash Debugging

Crash debugging uses logs, stack traces, and symbolication to find the code path that caused a failure.

## Tiny Example

```swift
assert(userID != nil, "Expected user id")
```
