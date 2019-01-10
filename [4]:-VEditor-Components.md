# Category
- [VEditorMediaNode](https://github.com/GeekTree0101/VEditorKit/wiki/%5B4%5D:-VEditor-Components#veditormedianode)
  - VEditorImageNode
  - VEditorVideoNode 
- [VEditorMediaPlaceholderNode](https://github.com/GeekTree0101/VEditorKit/wiki/%5B4%5D:-VEditor-Components#veditormediaplaceholdernode)
- [VEditorDeleteMediaNode](https://github.com/GeekTree0101/VEditorKit/wiki/%5B4%5D%3A-VEditor-Components/_edit#veditordeletemedianode)
- [VEditorOpenGraphNode](https://github.com/GeekTree0101/VEditorKit/wiki/%5B3%5D:-VEditorNode#example)
- [VEditorTypingControlNode](https://github.com/GeekTree0101/VEditorKit/wiki/%5B4%5D%3A-VEditor-Components/_edit#veditortypingcontrolnode)
- [VEditorTextCellNode](https://github.com/GeekTree0101/VEditorKit/wiki/%5B4%5D%3A-VEditor-Components/_edit#veditortextcellnode)
  - VEditorTextNode
    - VEditorTextStorage
  

# VEditorMediaNode
If you make VEditorMediaNode subclass <br/>
you will got advantage about delete & textInsertion automatically binding on VEditorNode
you don't care delete & text insertion indexPath calculate

<img src="https://github.com/GeekTree0101/VEditorKit/raw/master/screenshots/test3.gif" height=400px/>

# VEditorMediaPlaceholderNode
<img src="https://github.com/GeekTree0101/VEditorKit/blob/master/screenshots/resource1.jpg" height=300px/>

```swift

open class VEditorMediaPlaceholderNode: ASCellNode {
    
    public init(xmlTag: String) { ... }
 
    public func onSuccess(_ replaceContent: VEditorMediaContent) { ... }
    
    public func onFailed() { ... }
}
```

You just handle onSuccess or onFailed method after network call

#### For example

```swift
init(xmlTag: String, url: URL) {
        super.init(xmlTag: xmlTag)
        
        MockService
            .getOgObject(url)
            .subscribe(onNext: { [weak self] attributes in
                guard let `self` = self else {
                    fatalError()
                }
                let replaceContent = VOpenGraphContent(self.xmlTag,
                                                       attributes: attributes)
                self.onSuccess(replaceContent)
                }, onError: { [weak self] _ in
                    self?.onFailed()
            }).disposed(by: disposeBag)
    }
```

# VEditorDeleteMediaNode
<img src="https://github.com/GeekTree0101/VEditorKit/blob/master/screenshots/resource2.jpg" height=300px/>

```swift
open class VEditorDeleteMediaNode: ASControlNode {
    
    open lazy var deleteButtonNode: ASControlNode
    open lazy var closeIconNode: ASImageNode
    open let deleteColor: UIColor
    open let deleteIconImage: UIImage?
    
    public init(_ color: UIColor, deleteIconImage: UIImage?) { }
}
```


# VEditorOpenGraphNode
VEditorOpenGraphNode is basic open graph cell
[example usage](https://github.com/GeekTree0101/VEditorKit/wiki/%5B3%5D:-VEditorNode#example)

# VEditorTypingControlNode

<img src="https://github.com/GeekTree0101/VEditorKit/blob/master/screenshots/typingControl.gif" height=200px/>

```swift
open class VEditorTypingControlNode: ASButtonNode {
    
    public var typingStyle: VEditorStyle
    public let xmlTag: String
    public let rule: VEditorRule
    public let isBlockStyle: Bool
    public let isExternalHandler: Bool
    
    public init(_ xmlTag: String,
                rule: VEditorRule,
                isBlockStyle: Bool = false,
                isExternalHandler: Bool = false) {
```
- typingStyle: Typing Attribute Style Object
- xmlTag: Typing Identifier
- rule: [Editor Rule](https://github.com/GeekTree0101/VEditorKit/wiki/%5B2%5D:-Editor-Rule)
- isBlockStyle: Heading, Quote etc. In this case, selectedRange will convert to paragraphRange and use it
- isExternalHandler: [Regex Text Attribute Apply Delegate](https://github.com/GeekTree0101/VEditorKit/wiki/%5B5%5D.-VEditor-Regex-Text-Atttribute-Apply-Delegate)

# VEditorTextCellNode
```swift

open class VEditorTextCellNode: ASCellNode {

    public required init(isEdit: Bool,
                         placeholderText: NSAttributedString?,
                         attributedText: NSAttributedString,
                         rule: VEditorRule,
                         regexDelegate: VEditorRegexApplierDelegate? = nil,
                         automaticallyGenerateLinkPreview: Bool = false) {
```
- isEdit: Edit mode
- placeholderText: Text placeholder
- attributedText: Parsed attributed text
- rule: [Editor Rule](https://github.com/GeekTree0101/VEditorKit/wiki/%5B2%5D:-Editor-Rule)
- regexDelegate: [Regex Delegate Example](https://github.com/GeekTree0101/VEditorKit/wiki/%5B5%5D.-VEditor-Regex-Text-Atttribute-Apply-Delegate)
- automaticallyGenerateLinkPreview: If you set Yes, than will make link preview after typing link

<img src="https://github.com/GeekTree0101/VEditorKit/raw/master/screenshots/placeholder.gif" height=400px />