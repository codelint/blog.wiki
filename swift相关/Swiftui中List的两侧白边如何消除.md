### 代码如下
```swift
VStack(alignment: .leading){
  List{
    ForEach(0..<10){ idx in 
       Text("[\(idx)]hello world")]
    }
    .listRowBackground(Color.clear)// 白边的颜色不会被改变
    .listRowInsets(EdgeInsets(top: 0, leading: 0, bottom: 0, trailing: 0))//无效
  }
  .listStyle(.plain)// 可消除间隔白边，两侧白边仍然无效
  .border(.red)
}
.background(.red)// 白边颜色仍然不会改变
.padding(.top, -16)
.padding(.trailing, -20)
```

查了些资料感觉要解决很麻烦，但转念一想，其实把背景变透明，也能接受

于是选择了，把背景变透明就算了

```swift
#if os(macOS)
extension NSTableView {
  open override func viewDidMoveToWindow() {
    super.viewDidMoveToWindow()

    backgroundColor = NSColor.clear
    enclosingScrollView!.drawsBackground = false
  }
}
#endif
```



### 参考

* https://developer.apple.com/forums/thread/664519
* https://stackoverflow.com/questions/62054456/swift-ui-remove-extra-list-empty-cells-without-navigation-controller
* https://programmingwithswift.com/swiftui-list-remove-padding-left-and-right/
* https://developer.apple.com/documentation/swiftui/view/listrowinsets(_:)
* https://stackoverflow.com/questions/56517904/how-do-i-modify-the-background-color-of-a-list-in-swiftui
* https://stackoverflow.com/questions/60454752/swiftui-background-color-of-list-mac-os