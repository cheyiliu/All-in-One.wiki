* Swift 还增加了可选(Optional)类型,用于处理值缺失的情况。可选表示“那儿有一个值,并且它等于 x ”或 者“那儿没有值”。(不提供烦人的默认值)
* “类型转换”
 ```
let twoThousand: UInt16 = 2_000
let one: UInt8 = 1
let twoThousandAndOne = twoThousand + UInt16(one) //用现有的 UInt8 来创建一个新的 UInt16

let three = 3
let pointOneFourOneFiveNine = 0.14159
let pi = Double(three) + pointOneFourOneFiveNine //用three构造一个新的double，再计算
 ```
* 可选变量，参考http://blog.csdn.net/zhangao0086/article/details/38640209
 ```
//强制解析: 当你确定可选类型确实包含值之后，你可以在可选的名字后面加一个感叹号（!）来获取值。这个感叹号表示"我知道这个可选有值，请使用它。"这被称为可选值的强制解析（forced unwrapping）。
let possibleString: String? = "An optional string."
let forcedString: String = possibleString! // 需要惊叹号来获取值，强制解析


//自动解析: 你可以在声明可选变量时使用感叹号（!）替换问号（?）。这样可选变量在使用时就不需要再加一个感叹号（!）来获取值，它会自动解析。
let assumedString: String! = "An implicitly unwrapped optional string."
let implicitString: String = assumedString // 不需要感叹号，隐式可选类型


//可选绑定（optional binding）: 可以用来判断可选类型是否包含值，如果包含就把值赋给一个临时常量或者变量。可选绑定可以用在if和while语句中来对可选类型的值进行判断并把值赋给一个常量或者变量。
var str2: String?
if let x = str2 {
    print(x)
} else {
    print("nil")
}


//可选链（Optional Chaining）
class Person {
    var pet: Pet?
}

class Pet {
    var name: String
    
    var favoriteToy: Toy?
    
    init (name: String) {
        self.name = name
    }
}

class Toy {
    var name: String
    
    init (name: String) {
        self.name = name
    }
}

let jackon = Person()
jackon.pet = Pet(name: "Max")
jackon.pet?.favoriteToy = Toy(name: "Ball")

if let pet = jackon.pet {
    if let toy = pet.favoriteToy {
        toy.name
    }
}

//基本上，Optional Chaining就是总是返回一个Optional的值，只要这个Chaining中有一个值为nil，整条Chaining就为nil
if let toy = jackon.pet?.favoriteToy {
    toy.name
}
 ```
* 错误处理，参考https://www.zhihu.com/question/24261295
 ```
enum VendingMachineError: ErrorType {
    case InvalidSelection                    //选择无效
    case InsufficientFunds(coinsNeeded: Int) //金额不足
    case OutOfStock                          //缺货
}

func canThrowErrors(money:Int) throws -> String {
    defer{
        print("defer, canThrowErrors")
    }
    if money<101 {
        print("exception throws")
        throw VendingMachineError.InsufficientFunds(coinsNeeded: 101)
    }
    return "canThrowErrors run end"
}

func testExp() {
    defer{
        print("defer, test")
    }
    
    do{
        var result: String
        try result = canThrowErrors(1000)
        print(result)
        
        var result2: String?
        result2 = try? canThrowErrors(100)
        print(result2)
    } catch is VendingMachineError {
        print("some VendingMachineError catched")
    }catch{
        print("some other catched")
    }
}

testExp()
 ```
* 空合运算符(??)将对可选类型 进行空判断,如果 包含一个值就进行解封,否则就返回一个默认值 .这个运算符有两个条件:1 表达式 必须是Optional类型 2默认值 的类型必须要和 存储值的类型保持一致
* Swift 的 String 类型是值类型。 如果您创建了一个新的字符串,那么当其进行常量、变量赋值操作,或在函数/ 方法中传递时,会进行值拷贝
* 集合：数字 集合 字典
* guard 我们可以使用 guard 语句来要求条件必须为真 时,以执行 guard 语句后的代码。不同于 if 语句,一个 guard 语句总是有一个 else 分句,如果条件不为真则执 行 else 分句中的代码。
* 检测 API 可用性
 ```
if #available(iOS 8, *) {
        // iOS 8 及其以上系统运行
}

guard #available(iOS 8, *) else {
    return //iOS 8 以下系统就直接返回
}

 ```
* 函数类型，每个函数都有种特定的函数类型,由函数的参数类型和返回类型组成。
 ```
func changeInt(inout intParam: Int)  {
    intParam += 1
}
var methodv = changeInt
print(methodv is (inout Int) -> Void)

var intparam: Int = 100;
changeInt(&intparam)
print(intparam)
 ```
* 
