# 5 2 Local Persistence

Local persistence stores app data on device so it can survive app restarts or work offline.

## Tiny Example

```swift
try data.write(to: fileURL)
let saved = try Data(contentsOf: fileURL)
```
