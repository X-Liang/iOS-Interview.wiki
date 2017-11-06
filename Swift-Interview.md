1. ##### class 与  struct 区别

   - 相同点：可以使用相同的语法为 `class`和 `struct` 定义`属性`，`方法`，`下标操作`，`构造器`；也可以通过 extension 和 protocol 来提供某种功能
   - class 独有功能
     - 继承，class 运行一个类继承另一个类特性
     - 类型转换运行在运行时检测和解释一个类实例的类型
     - 析构器允许一个类实例释放任何其所分配的资源
     - 引用计数
   - struct 是值类型，即通过被复制的方式在代码中传递，不使用引用计数
   - class 是引用类型，引用类型在被赋予到一个变量、常量或者被传递到一个函数时，其值不会被拷贝，传递的是引用的 copy


1. ##### Swift 中 extension 可以做什么

   - 添加计算型属性和计算型类型属性

     ```swift
     extends Double { 
       var km: Double { return self * 1_000.0 }
       var m: Double { return self }
     }
     let value = 42.km + 34.m
     ```

     > 注意：extension 可以为类添加计算属性，但不能添加存储属性，也不可以为已有属性添加属性观察

   - 提供新的构造器

     - 扩展可以为已有类型添加新的构造器
     - 扩展能为类添加新的便利构造器，但是它们`不能为类添加新的指定构造器或析构器`。`指定构造器和析构器必须总是由原始的类实现来提供`。

     ```swift
     struct Size {
         var width = 0.0, height = 0.0
     }

     struct Point {
         var x = 0.0 , y = 0.0
     }

     struct Rect {
         var origin = Point()
         var size = Size()
     }
     // 对于值类型结构体来说，原始实现中未定义任何定制的构造器且所有存储属性 提供了默认值，
     // 那么我们可以获得一个 默认构造器和一个逐一成员构造器这样两个指定构造器
     let size = Size()
     let sizeII = Size(width: 10, height: 10)
     let point = Point()
     let rect = Rect()
     let rectII = Rect(origin: point, size: size)

     extension Rect {
         init(center: Point, size: Size) {
             let originalX = center.x - (size.width) * 0.5
             let originalY = center.y - (size.height) * 0.5
             // 调用逐一成员构造器
             self.init(origin: Point(x: originalX, y: originalY), size: size)
         }
     }
     class Person {
         enum Sex {
             case male
             case female
         }
         var name: String?
         var sex:Sex = .male
     }
     // 不定义 extension 只有一个初始化方法 Person()
     extension Person {
         // class 类型的init extension 必须添加 convenience
         convenience init(name: String, sex: Person.Sex) {
             self.init()
             self.name = name
             self.sex = sex
         }
     }
     ```

     ​

   - 定义实例方法和类型方法

     - 扩展可以为已有类型添加新的实例方法和类方法。
     - 通过扩展添加的实例方法也可以修改该实例本身。结构体和枚举类型中修改 self 或其属性的方法必须将该实例
       方法标注为 mutating 

     ```swift
     extension Int {
         func repetitions(task: () -> Void) {
             for _ in 0..<self {
                 task()
     		}
         }
       	mutating func square() {
             self = self * self
         }
     }
     ```

   - 定义下标

     - 扩展可以为已有类型添加新下标

     ```swift
     extension Int {
         subscript(index: Int) -> Int {
             var base = 1
             for _ in 0 ..< index {
                 base *= 10
             }
             return (self / base) % 10
         }
     }
     746381295[0] // 5
     746381295[1] // 9
     ```

   - 定义和使用新的嵌套类型

     ```swift
     //: extension 方法
     extension Int {
         enum Kind {
             case negative, zero, postive
         }
         var kind: Kind {
             switch self {
             case 0:
                 return .zero
             case let value where value > 0:
                 return .postive
             default:
                 return .negative
             }
         }
     }
     ```

     ​

   - 使一个已有类型符合某个协议

     ```swift
     protocol Protocol {
         func doAction()
     }

     extension Int: Protocol {
         func doAction() {
             print("do action")
         }
     }
     ```

     ​

> extension 注意：
>
> 1. extension 可以为一个类添加新功能，但不能重新已有功能
> 2. 如果通过 extension 为一个类添加新功能，那么新功能对于类的所有实例都是可用的

1. ##### Protocols

   协议定义了一个蓝图，规定了用来实现某一特定任务或者功能的`方法、属性`，以及其他需要的东西。`类、结构体或枚举`都可以采纳协议，并为协议定义的这些要求提供具体实现。某个类型能够满足某个协议的要求，就可以说该类型“符合”这个协议。除了采纳协议的类型必须实现的要求外，还可以`对协议进行扩展`，通过`扩展来实现一部分要求或者实现一些附加功能`，这样采纳协议的类型就能够使用这些功能。

   - ##### Protocol - 属性

   - 协议不指定属性是计算属性还是存储属性，只指定属性时可读还是可读可写

   - 如果协议要求属性是可读可写的，那么该属性不能是常量属性或只读的计算型属性

   - 如果协议只要求属性是可读的，那么该属性不仅可以是可读的，如果代码需要的话，还可以是可写的。

   - 协议总是用 var 关键字来声明变量属性，在类型声明后加上 { set get } 来表示属性是可读可写的，可读属 性则用 { get } 来表示

   - 在协议中定义类型属性时，总是使用 static 关键字作为前缀。当类类型采纳协议时，除了 static 关键字，还可以使用 class 关键字来声明类型属性

   ```swift
   protocol Protocol {
       var mustSettable: Int { set get }
   //    let mustSettable: Int {set get}   常量属性不能是可读可写的
   //    let gettableProperty: Int { get } 常量属性不能是 get 计算属性
       
       var doesNotNeetToBeSettable: Int { get }
       // 没有 只set的属性
   //    var doesNotNeetToBeSettableI: Int { set }
   }

   class StarShip: Protocol {
       var mustSettable: Int
       var doesNotNeetToBeSettable: Int   // 只读属性协议，可以是可读可写的
       
       init(mustSettable: Int, doesNotNeetToBeSettable: Int) {
           self.mustSettable = mustSettable
           self.doesNotNeetToBeSettable = doesNotNeetToBeSettable
       }
   }

    protocol AnotherProtocol {
        static var someTypeProperty: Int { get set }
   }
   ```

   - ##### Protocol - Method

   - 在协议中声明方法，实现协议的类结构体需要提供方法的实现；我们协议方法中同样支持使用可变参数，但是不支持为参数设置默认值

   - 可以使用 static 定义类方法，当类类型遵循协议时，可以使用 class 声明类方法

   - 如果我们在 protocol 中定义一个 mutating方法，表示该方法可能改变方法所属的实例；此时类类型实现协议可以不写 mutating，值类型必须要写 mutating

   ```swift
   protocol MethodProtocol {
       func protocolFunction(vars: Int...)
       mutating func changeSelf()
   }
   class ClassI: MethodProtocol {
       func protocolFunction(vars: Int...) {}
       func changeSelf() {}
   }

   struct StructI: MethodProtocol {
       func protocolFunction(vars: Int...) {}
       mutating func changeSelf() {}
   }
   ```

   - ##### Protocol - Initial

   - 协议中可以指定一个构造函数，要求实现协议的类型实现指定的构造器

   ```swift
   protocol InitialProtocol {
       // 实现该协议的类型的初始化方法，必须添加 required 关键字，表示类型或者类型子类必须要有这个初始化方法
       init(someParams: Int)
   }
   class SomeClass: InitialProtocol {
       //
       required init(someParams: Int) {
       }
   }
   class SomeClassSub: SomeClass {
       override required init(someParams: Int) {
           super.init(someParams: someParams)
       }
   }

   class SomeClassI: InitialProtocol {
       convenience required init(someParams: Int) {
           self.init()
       }
   }
   // 因为 final 类不能有子类，所以协议中的初始化方法可以不用 required
   final class FinalClass: InitialProtocol {
       init(someParams: Int) {
           
       }
   }
   ```

   - ##### 协议作为类型

   - 协议可以作为`函数`，`方法`，`构造函数`中的参数类型或者`返回值类型`

   - 作为`常量`，`变量`，`属性`的类型

   - 作为`数组`，`字典`，或 `其他容器`元素类型

   - ##### 协议继承

   - 协议能继承一个或多个其他协议，在继承的协议基础上添加其他功能

   ```swift
   protocol SomeProtocol {}
   protocol AnotherProtocol {}
   protocol InheritingProtocol: SomeProtocol, AnotherProtocol { // 这里是协议的定义部分 
   }

   ```

   - ##### 类类型专属协议

   - 通过添加 class 关键字来限制协议只能被类类型采纳

   ```swift
   protocol ClassProtocol: class {	}
   ```

   - ##### 协议合成(&)

   ```swift
   protocol Named {
       var name: String { get }
   }
   protocol Aged {
       var age: Int { get }
   }
   struct Person: Named, Aged {
       var name: String
       var age: Int
   }
   // 协议合成协议合成并不会生成新的、永久的协议类型，而是将多个协议中的要求合成到一个只在局部作用域有效的临时协议中。
   func wishHappyBirthday(to celebrator: Named & Aged) {
       print("Happy birthday, \(celebrator.name), you're \(celebrator.age)!")
   }
   ```

   - ##### 检查协议一致性

   - 可以使用类型转换中的 is 和 as 操作符来检查协议一致性，即是否符合某协议，并可以转换到指定的协议类型

   -  **is 检查某个实例是否符合某个协议，如果符合返回 true，否则返回 false**

   -  **as? 返回一个可选值，当实例符合某个协议时，返回类型为协议类型的可选值，否则返回 nil**

   -  **as! 将实例强制向下转换为某个协议类型，如果转换失败则会引起运行时错误**

   ```swift
   protocol HasArea {
       var area: Double {get}
   }
   class Circle: HasArea {
       let pi = 3.1415926
       var radius: Double
       var area: Double { return pi * radius * radius }
       init(radius: Double) {
           self.radius = radius
       }
   }
   class Country: HasArea {
       var area: Double
       init(area: Double) { self.area = area }
   }
   let circle = Circle(radius: 2)
   print(circle is HasArea)    // true'

   class Animal {
       var legs: Int
       init(legs: Int) {
           self.legs = legs
       }
   }
   let animal = Animal(legs: 4)
   print(animal is HasArea) // false
   print()
   let objs: [AnyObject] = [
       circle,
       Country(area: 22),
       animal
   ]
   for obj in objs {
       if let objHasArea = obj as? HasArea {
           print("\(objHasArea.area)")
       } else {
           print("No")
       }
   }
   ```

   - ##### 可选协议

   ```swift
   @objc protocol CounterDataSource {
       @objc optional func incrementForCount(count: Int) -> Int
       @objc optional var fixedIncrement: Int { get }
   }

   class DataSource: CounterDataSource {
       var fixedIncrement: Int = 3
   }
   let dataSource = DataSource()
   let count = dataSource.fixedIncrement
   let datas: [CounterDataSource] = [dataSource]
   for data in datas {
       let cout = data.fixedIncrement      // 此处的 count 是 Int? 类型
       let value = data.incrementForCount?(count: count)   // 返回值为 Int?
   }


   class Counter {
       var count = 0
       var dataSource: CounterDataSource?
       func increment() {
           if let amount = dataSource?.incrementForCount?(count: count) {
               count += amount
           } else if let amount = dataSource?.fixedIncrement {
               count += amount
           }
       }
   }
   ```

   - ##### 协议拓展

   - 提供默认实现

   ```swift
   protocol PrettyTextRepresentable {
       var prettyTextualDescription: String { get }
   }

   extension PrettyTextRepresentable {
       var prettyTextualDescription: String {
           return ""
       }
   }
   ```

   - 使用 where 语句进行协议限制，只有实现协议的类型满足 where 执行的约束时，才会有指定的默认实现

   ```swift
   extension Collection where Iterator.Element: TextRepresentable {
       var textualDescription: String {
           let itemsAsText = self.map { $0.textualDescription }
           return "[" + itemsAsText.joined(separator: ", ") + "]"
       }
   }
   ```

   ​

2. ##### guard 使用场景

   ##### 只有在满足某些先决条件的情况下，方法才能够被继续执行

   ```swift
   var value: Int?
   func testGuard() {
     guard let value = value else { return}
     print(value)
   }
   ```

3. ##### defer 使用场景

   defer 语句用于在退出当前作用域之前执行代码.例如：
   手动管理资源时，比如 关闭文件描述符，或者即使抛出了错误也需要执行一些操作时，就可以使用 defer 语句。
   **如果多个 defer 语句出现在同一作用域内，那么它们执行的顺序与出现的顺序相反**

   ​

4. ##### 如何声明一个只能被类 conform 的 protocol

   ```swift
   protocol ClassProtocol: class {}
   ```

5. ##### 如何获取当前代码的函数名和行号

   ```swift
   获取函数名： #function
   获取行号：#line
   获取文件名： #file
   获取列：#column
   ```

6. ##### 什么是 copy on write

7. ##### map 与 flatmap 的区别

8. ##### map、filter、reduce 的作用

9. ##### 计算属性存储属性

10. ##### 属性观察

11. ##### Swift 中下标

12. ##### Swift 中自定义运算符

13. ##### AnyObject 与 Any

14. ##### inout 对值类型是怎么操作的？？ 

    对于值类型来说， inout 相当于在函数内部创建了⼀个新的值，然后在函数返回时将这 个值赋给 & 修饰的变量，这与引⽤类型的⾏为是不同的。

15. ##### 下面代码

```swift
@objc protocol CounterDataSource {
    @objc optional func incrementForCount(count: Int) -> Int
    @objc optional var fixedIncrement: Int { get }
}

class DataSource: CounterDataSource {
    var fixedIncrement: Int = 3
}
let dataSource = DataSource()
let count = dataSource.fixedIncrement
let datas: [CounterDataSource] = [dataSource]
for data in datas {
    let cout = data.fixedIncrement      // count什么类型
    let value = data.incrementForCount?(count: count)   // value 什么类型
}
```

1. ##### 在 protocol 里定义一个类型域上的方法或者计算属性应该使用哪个关键字

static 关键字；枚举，结构体都可以使用 static 定义类型域，在 class 中也可以使用 static 或者 class 定义

```swift
protocol Protocol {
    static func foo()
}

struct Struct: Protocol {
    static func foo() {}
}

enum Enum: Protocol {
    static func foo() {}
}

class MyClass: Protocol {
    static func foo() {}
    // 也可以用 class
//    class func foo() {
//    }
}
```

