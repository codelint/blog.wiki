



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
```



## 参考 

* [NSRegularExpression官方文档](https://developer.apple.com/documentation/foundation/nsregularexpression)
* https://sela521.github.io/2018/08/23/iOS-NSPredicate%E5%92%8CNSRegularExpression/
* 
