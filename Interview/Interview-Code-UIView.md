## `hitTest`

### Code template

```swift
public extension UIView {

    func hitTest(_ point: CGPoint) -> UIView? {
        ...
    }

}
```

```objective-c
@implementation UIView

- (nullable UIView *)hitTest:(CGPoint)point {
    ...
}

@end
```

### ASCII art

```
// ┌─A───────────────┐   ┌─A───┐············
// │                 │   │     │           ⁚
// │                 │   └─────┘           ⁚
// │                 │   ⁚                 ⁚
// │  ┌─B───────┐    │   ⁚  ┌─B───────┐    ⁚
// │  │ ┌─D───┐ │    │   ⁚  │ ┌─D───┐ │    ⁚
// │  │ │     │ │    │   ⁚  │ │     │ │    ⁚
// │  │ └─────┘ │    │   ⁚  │ └─────┘ │    ⁚
// │  │         │    │   ⁚  │         │    ⁚
// │  │  ┌─C──────┐  │   ⁚  │  ┌─C──────┐  ⁚
// │  │  │        │  │   ⁚  │  │        │  ⁚
// │  └──│        │  │   ⁚  └──│        │  ⁚
// │     │        │  │   ⁚     │        │  ⁚
// │     └────────┘  │   ⁚     └────────┘  ⁚
// │                 │   ⁚                 ⁚
// └─────────────────┘   ···················
// 
//       A
//      / \
//     B   C
//    /
//   D
// 
```

## `enumerateSubviews`

### Code template

```swift
public extension UIView {

    // closure(view)
    // 
    func enumerateSubviews(using closure: ...) {
        ...
    }

}
```

```objective-c
@implementation UIView

// block(view)
// 
- (void)enumerateSubviewsUsingBlock:(...)block {
    ...
}

@end
```

### ASCII art

```
//         A
//      /     \
//     B       C
//    / \     / \
//   D   E   F   G
// 
```
