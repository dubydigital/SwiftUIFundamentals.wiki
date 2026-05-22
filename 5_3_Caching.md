# 5 3 Caching

Caching stores reusable data temporarily to reduce network calls, improve speed, and support smoother experiences.

## Tiny Example

```swift
let cache = NSCache<NSString, UIImage>()
cache.setObject(image, forKey: "avatar")
```
