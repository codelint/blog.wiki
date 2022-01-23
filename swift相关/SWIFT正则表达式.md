## 使用例子:

```swift
let test = "1832321108"
let regex = "^1[0-9]{10}$"
let RE = try NSRegularExpression(pattern: regex, options: .caseInsensitive)
let matchs = RE.matches(in: test, options: .reportProgress, range: NSRange(location: 0, length: test.count))
print(matchs.count)
```

## 正则表达式字符匹配

```swift
// b出现2-5次
"ab{2,5}c"
// b至少出现2次: abbc, abbbc, abbbc
"ab{2,}c"
// b出现2次
"ab{2}c"
// ? 等价于 {0,1}
"ab?c" = "a{0,1}c"
// + 等价于 {1,}
"ab+c" = "ab{1,}c"
// * 等价于 {0,}
"ab*c" = "ab{0,}c"
// a,b,c 任意一个
"[abc]"
// 范围
"[a-bA-Z0-9]"
// 不是a,b,c的任意字符
"[^abc]"
// 贪婪匹配：它会尽可能多的匹配。你能给我6个，我就要5个。你能给我3个，我就3要个。反正只要在能力范围内，越多越好。
// 惰性匹配：就是尽可能少的匹配：
// 通过在量词后面加个问号就能实现惰性匹配，因此所有惰性匹配情形如下：
"{m,n}?" "{m,}?" "??" "+?" "*?"
// 匹配 ab 或 bc
"(ab|bc)"
// 匹配helloworld
"(helloworld)"
```

### 常见简写

| 正则表达式 | 匹配内容            |
| ---------- | ------------------- |
| \d         | [0-9]               |
| \D         | [^0-9]              |
| \w         | [0-9a-zA-Z_]        |
| \W         | [^0-9a-zA-Z_]       |
| \s         | [\t\v\n\r\f]        |
| \S         | [^\t\v\n\r\f]       |
| .          | [^\n\r\u2028\u2029] |

### 特殊字符

| 转义 | 解析                        |
| ---- | --------------------------- |
| \n   | 换行符                      |
| \f   | 换页符                      |
| \r   | 回车符                      |
| \s   | 空白符                      |
| \t   | 制表符                      |
| \v   | 垂直制表符                  |
| [\b] | 回退符(使用[] 避免与\b重复) |

## 正则表达式位置匹配

| 正则表达式 | VIM | 意义                                                         |
| ---------- | ----| ------------------------------------------------------------ |
| ^         | ^ | （脱字符）匹配开头，在多行匹配中匹配行开头                   |
| $         | $ | （美元符号）匹配结尾，在多行匹配中匹配行结尾。               |
| \b        | | 单词边界，具体就是\w和\W之间的位置，也包括\w和^之间的位置，也包括\w和$之间的位置 |
| \B        | | 与\b相反                                                     |
| `(?=p)`   | (p)\@= | 匹配表达式p的字串前面的位置                                  |
| `(?!p)`   | (p)\@! | 与`(?=p)`相反                                                |
| `(?<=p)`  | (p)\@<= | 匹配表达式p的字串后面的位置                                  |
| `(?<!p)`  | (p)\@<! | 与`(?<=p)`相反                                               |
| `(?i:p)` | (\cp) | 表达式p不区分大小写匹配 |
| `(?m:p)` | default | 表达式`p`中`^`, `$` 表示一行的开始与结束 |
| (?s:.)* | `\_.*` | "." 表达任意字符包括换行 |

## 参考 

* [Swift 正则表达式完整教程](https://juejin.cn/post/6844903894066151431)
* https://unicode-org.github.io/icu/userguide/strings/regexp.html
* vim正则表达式: [https://yianwillis.github.io/vimcdoc/doc/pattern.html](https://yianwillis.github.io/vimcdoc/doc/pattern.html)
* vim正则表达式文档(文档): https://www.cnblogs.com/PegasusWang/p/3153300.html
* vim中使用正则表达式: https://blog.csdn.net/zhengqijun_/article/details/81012932
* vim正则与perl正则区别：https://www.shuzhiduo.com/A/QV5Z61Z45y/
* vim魔法转义：http://vimregex.com/#metacharacters
* PHP正则表达式：https://www.runoob.com/regexp/regexp-tutorial.html

