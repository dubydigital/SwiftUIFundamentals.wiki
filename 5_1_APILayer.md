# 5 1 API Layer

The API layer builds requests, sends them, decodes responses, and handles errors consistently.

## Tiny Example

```swift
let request = URLRequest(url: url)
let (data, _) = try await URLSession.shared.data(for: request)
```
