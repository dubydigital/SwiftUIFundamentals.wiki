# 9 6 Feature Flagging

Feature flagging controls whether features are enabled, tested, or rolled out without shipping new code each time.

## Tiny Example

```swift
if flags.newCheckout {
    NewCheckoutView()
}
```
