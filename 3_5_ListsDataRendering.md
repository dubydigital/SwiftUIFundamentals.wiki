# 3 5 Lists Data Rendering

Lists and data rendering focus on displaying collections efficiently with identity, diffing, and lazy loading.

## Tiny Example

```swift
List(items, id: \.id) { item in
    Text(item.name)
}
```
