# 8 7 Widget Kit

WidgetKit creates lightweight home screen, lock screen, and StandBy widgets backed by timelines.

## Tiny Example

```swift
struct Provider: TimelineProvider {
    func placeholder(in context: Context) -> Entry { Entry() }
}
```
