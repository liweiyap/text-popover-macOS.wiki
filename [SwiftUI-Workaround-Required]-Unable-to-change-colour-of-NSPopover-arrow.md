I've tried the following methods:
1. [SwiftUI-centric](https://stackoverflow.com/questions/61895000/swiftui-change-popover-arrow-color)
```
.background(GeometryReader { geometry in
    Color
    .black.edgesIgnoringSafeArea(.all)
    .frame(width: geometry.size.width,
           height: geometry.size.height + 100)
    .frame(width: geometry.size.width,
           height: geometry.size.height,
           alignment: .bottom)
})
```
2. [Cocoa-centric](https://stackoverflow.com/questions/58864703/problem-combining-a-draggable-nsview-with-swiftui-components): wrapping `NSView` in `NSViewRepresentable` to interface with SwiftUI