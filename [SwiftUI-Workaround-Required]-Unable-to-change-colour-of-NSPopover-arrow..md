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

_Edit: workaround in commit [`63be6e2`](https://github.com/liweiyap/text-popover-macOS/commit/63be6e250b3f0c6e24787923169abd80f44140b7) is to use only default colours for NSAppearance, e.g. .darkAqua and .aqua. Can check if we could customise our own NSAppearance?_

_Update (131120): Since macOS Big Sur (v 11.0.1), .darkAqua and .aqua seem to have lost their opaqueness?_