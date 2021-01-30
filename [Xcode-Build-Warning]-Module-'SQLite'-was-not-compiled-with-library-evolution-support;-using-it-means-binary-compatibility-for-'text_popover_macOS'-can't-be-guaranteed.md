Solution:

1. Open Carthage/Checkouts/SQLite.swift/SQLite.xcodeproj and [set `Build Libraries for Distribution` to `Yes`](https://stackoverflow.com/questions/60162207/module-was-not-compiled-with-library-evolution-support-using-it-means-binary-co).
2. In Terminal, run: `carthage build --platform macOS`, **as opposed to** `carthage update --platform macOS`, which would check out a new copy of the SQLite.swift dependency.
3. On your application targets’ General settings tab, in the Embedded Binaries section, re-drag and re-drop the (just newly built) SQLite.swift framework from the Carthage/Build folder.

Alternative:

Try [CocoaPods](https://stackoverflow.com/questions/20354045/xcode-versioning-build-settings-on-frameworks) rather than Carthage.
* [Disadvantages of CocoaPods](https://www.raywenderlich.com/7649117-carthage-tutorial-getting-started)