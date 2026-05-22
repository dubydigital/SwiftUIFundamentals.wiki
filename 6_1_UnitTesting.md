# 6 1 Unit Testing

Unit testing checks small pieces of logic in isolation, usually with mocked dependencies.

## Tiny Example

```swift
func testTotal() {
    XCTAssertEqual(cart.total, 25)
}
```
