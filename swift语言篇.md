# swift语言篇
## Swift 初见(A Swift Tour)
* 全局作用域中的代码会被自动当做程序的入口 点,所以你也不需要 main() 函数。你同样不需要在每个语句结尾写上分号。
### 简单值
* 使用 let 来声明常量,使用 var 来声明变量。一个常量的值,在编译的时候,并不需要有明确的值,但是你只能 为它赋值一次。也就是说你可以用常量来表示这样一个值:你只需要决定一次,但是需要使用很多次。
* 你不用明确地声明类型,声明的同时赋值的话,编译器 会自动推断类型。
* 值永远不会被隐式转换为其他类型。如果你需要把一个值转换成其他类型,请显式转换。let width = 94; let widthLabel = label + String(width)
* 有一种更简单的把值转换成字符串的方法:把值写到括号中,并且在括号之前写一个反斜杠。let apples = 3; let appleSummary = "I have \(apples) apples."
* 使用方括号 [] 来创建数组和字典,并使用下标或者键(key)来访问元素。最后一个元素后面允许有个逗号。
   ```
var shoppingList = ["catfish", "water", "tulips", "blue paint"]
shoppingList[1] = "bottle of water"
var occupations = [
    "Malcolm": "Captain",
    "Kaylee": "Mechanic",
]
occupations["Jayne"] = "Public Relations"
要创建一个空数组或者字典,使用初始化语法。
let emptyArray = [String]()
let emptyDictionary = [String: Float]()
如果类型信息可以被推断出来,你可以用 [] 和 [:] 来创建空数组和空字典——就像你声明变量或者给函数传参 数的时候一样。
shoppingList = []
occupations = [:]
   ```

### 控制流
* 

### 参考资料
* https://github.com/numbbbbb/the-swift-programming-language-in-chinese
* https://github.com/ipader/SwiftGuide
* https://www.zhihu.com/question/24004342