# 2 4 Networking

Networking is how an app communicates with APIs using URLSession, requests, responses, decoding, and error handling.

## Tiny Example

```swift
let url = URL(string: "https://example.com")!
let (data, _) = try await URLSession.shared.data(from: url)
```
