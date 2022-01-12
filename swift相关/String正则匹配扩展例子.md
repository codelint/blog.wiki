



## 在swift中的String中使用的扩展例子

```swift
extension String {
  
  	func findByOne(pattern: String) -> NSTextCheckingResult? {
        return self.find(pattern: pattern, limit: 1).first
    }
    
    func find(pattern: String, limit: Int = 0) -> [NSTextCheckingResult] {
        do {
            if limit == 1 {
                let one = try NSRegularExpression(pattern: pattern).firstMatch(in: self, range: NSRange(self.startIndex..., in: self))
                return one == nil ? [] : [one!]
            }else{
                return try NSRegularExpression(pattern: pattern)
                    .matches(in: self, range: NSRange(self.startIndex..., in: self))
            }
            
        }catch(_){
            return []
        }
    }
  
    func matching(expression regex: @autoclosure () throws -> NSRegularExpression) rethrows -> [String] {
        let results = try regex().matches(in: self, range: NSRange(self.startIndex..., in: self))
        return results.map {
            String(self[Range($0.range, in: self)!])
        }
    }
    
    func matching(pattern regexPattern: String) throws -> [String] {
        return try self.matching(expression: NSRegularExpression(pattern: regexPattern))
    }
}
```

### 扩展的使用例子

```swift
let str = "http://example.com/i/love/d/g/r"
do {
  let matches: [String] = str.matches(#"(l\dve)"#)
} catch _ {
  
}
```

###  NSRegularExpression 的其他一些使用例子

```swift
//todo
let text = "hello world"
do {
  let pattern "h(<?group>e|b)llo"
	let results = try NSRegularExpression(pattern: pattern).matches(in: text, range: NSRange(text.startIndex..., in: text))  
  // results will get one
  results.forEach { result in 
		NSLog(String(text[Range(result.range, in: text)!])) // >> hello 
		NSLog(String(text[Range(result.range(withName: "group"), in: text)!])) // >> e
  }
  
} catch _ {
  // nothing
}

```

### 关于[NSRegularExpression.Options](https://developer.apple.com/documentation/foundation/nsregularexpression/options)

| 值                         | 解析                                                         |
| -------------------------- | ------------------------------------------------------------ |
| caseInsensitive            | Match letters in the pattern independent of case.            |
| allowCommentsAndWhitespace | Ignore whitespace and #-prefixed comments in the pattern.    |
| ignoreMetacharacters       | Treat the entire pattern as a literal string.                |
| dotMatchesLineSeparators   | Allow `.` to match any character, including line separators. |
| anchorsMatchLines          | Allow `^` and `$` to match the start and end of lines.       |
| useUnixLineSeparators      | Treat only \n as a line separator (otherwise, all standard line separators are used). |
| useUnicodeWordBoundaries   | Use Unicode TR#29 to specify word boundaries (otherwise, traditional regular expression word boundaries are used). |

```swift
try NSRegularExpression(pattern: pattern, options:  [.caseInsensitive,.useUnixLineSeparators])
	.matches(in: text, range: NSRange(text.startIndex..., in: text))
```


## 参考 

* [NSRegularExpression官方文档](https://developer.apple.com/documentation/foundation/nsregularexpression)
* https://unicode-org.github.io/icu/userguide/strings/regexp.html
* https://sela521.github.io/2018/08/23/iOS-NSPredicate%E5%92%8CNSRegularExpression/
* https://developer.apple.com/documentation/foundation/nsregularexpression/options
