# Category
- VEditorMediaNode
  - VEditorImageNode
  - VEditorVideoNode 
- VEditorMediaPlaceholderNode
- VEditorDeleteMediaNode
- VEditorOpenGraphNode
- VEditorTypingControlNode
- VEditorTextCellNode
  - VEditorTextNode
    - VEditorTextStorage
  

# VEditorMediaNode
Under construction…

# VEditorMediaPlaceholderNode
Under construction…

# VEditorDeleteMediaNode
Under construction…

# VEditorOpenGraphNode
VEditorOpenGraphNode is basic open graph cell
[example usage](https://github.com/GeekTree0101/VEditorKit/wiki/%5B3%5D:-VEditorNode#example)

# VEditorTypingControlNode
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
- isExternalHandler: [Just follow VEditor Regex Text Atttribute Apply Delegate](https://github.com/GeekTree0101/VEditorKit/wiki/%5B5%5D.-VEditor-Regex-Text-Atttribute-Apply-Delegate)

# VEditorTextCellNode
Under construction…


