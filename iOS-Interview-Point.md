#### Objective-C

#### Swift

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





#### 第三方开源库

##### SDWebImage

##### AFNetworking

##### FMDB

##### 1. FMDB 是如何进行多线程数据操作的，又是防止多线程问题的？？

- 创建`FMDatabaseQueue`，然后执行`inDatabase`或者`inTransaction` 方法
- `FMDatabaseQueue` 内部是有一条串行队列

```objective-c
- (instancetype)initWithPath:(NSString*)aPath flags:(int)openFlags vfs:(NSString *)vfsName {
    self = [super init];
    
    if (self != nil) {
        // 创建 DataBase
		....
        // Open DataBase
		...
        _path = FMDBReturnRetained(aPath);
        // 创建串行队列，并为创建的串行对象添加 specific
        _queue = dispatch_queue_create([[NSString stringWithFormat:@"fmdb.%@", self] UTF8String], NULL);
		....
    }
    
    return self;
}
```

- 在执行操作数据库时使用

```objective-c
- (void)inDatabase:(void (^)(FMDatabase *db))block {
    dispatch_sync(_queue, ^() {
      ...
    });
}
- (void)beginTransaction:(FMDBTransaction)transaction withBlock:(void (^)(FMDatabase *db, BOOL *rollback))block {
    dispatch_sync(_queue, ^() { 
       ...
    });
}
```

通过同步，串行队列的方式来确保数据的安全，所以无论我们是在后台线程还是主线程，通过 DataBaseQueue 方式来进行数据操做时，都是进行的串行操作

##### 2. 既然是用的同步串行队列，那么是有可能出现死锁的，那么它是如何防止线程死锁的？？

比如我们在主线程中通过如下方式会造成主线程的线程死锁:

```objective-c
dispatch_sync(mainQueue, ^{});
```

原因是我们往主队列添加 block 的操作，block 操作在等待主线程的执行，而主线程有在等待 block 的执行，进而造成的死锁；

所以说如果我们在 FMDATABaseQueue 创建的线程中用同样的方式依旧会出现死锁

```objective-c
dispatch_sync(_queuq, ^{});
```

FMDB 是通过为队列设置标识，如果是同一队列则assert

```objc
static const void * const kDispatchQueueSpecificKey = &kDispatchQueueSpecificKey;
- (instancetype)initWithPath:(NSString*)aPath flags:(int)openFlags vfs:(NSString *)vfsName {
    self = [super init];
    
    if (self != nil) {
    	// ...
        _queue = dispatch_queue_create([[NSString stringWithFormat:@"fmdb.%@", self] UTF8String], NULL);
        // 为队列关联 值
        dispatch_queue_set_specific(_queue, kDispatchQueueSpecificKey, (__bridge void *)self, NULL);
    }
    
    return self;
}

- (void)inDatabase:(void (^)(FMDatabase *db))block {
  	// 获取关联值，如果能够获取到关联值，则是在我们创建的串行队列，会造成死锁
    FMDatabaseQueue *currentSyncQueue = (__bridge id)dispatch_get_specific(kDispatchQueueSpecificKey);
    assert(currentSyncQueue != self && "inDatabase: was called reentrantly on the same queue, which would lead to a deadlock");
}


```





#### HTTP2.0

HTTP2.0 相比于 HTTP1.x 大幅度提升了 web 性能。在与 HTTP1.1完全语义兼容的基础上，进一步减少网络延迟。

**多路复用**

- 多路复用允许同时通过单一的 HTTP2.0 连接发起多重`请求-响应`消息


- 在 HTTP1.1协议中，`浏览器在同一时间，针对同一域名下的请求有一定数量限制。超过数量限制的请求会被阻塞`
- HTTP2.0把 HTTP 协议通信的基本单位缩小为一个一个的帧，这些帧对应着逻辑流中的消息。并行地在同一个 TCP 连接中**双向交换**信息

**二进制分帧**

`HTTP2.0 是如何做到突破 HTTP1.0性能限制，改进传输性能，实现低延迟和高吞吐量的`？？

关键就是**应用层(HTTP2.0) 和传输层(TCP/UDP) 之间增加了一个二进制分帧层**

在`二进制分帧层`中，HTTP2.0 会**将所有传输的信息分割成更小的消息和帧，并对他们进行二进制编码；其中 HTTP1.x 的首部信息封装到`Header Frame`，而相应的`Request Body`则被封装到`DATA Frame`中**

**HTTP2 通信都在一个连接上完成，这个链接可以承载任意数量的双向数据流**

> 在过去 HTTP 性能优化的关键是**低延迟**，并不在于**高带宽**，TCP 连接会随着时间进行自我`调谐`，起初会限制连接的最大速度，如果数据传输成功，会随着时间的推移提高传输速度。这被称为`TCP 慢启动`。由于这种原因，让原本具有突发性和短时性的 HTTP 连接变得十分低效

`HTTP2.0 通过让所有数据共用一个连接，可以有效地使用 TCP连接，让高带宽也能真正服务于 HTTP 性能提升`

- HTTP2.0单链接多资源方式，减少服务端的压力，内存占用少，连接吞度量更大
- 由于 TCP 连接的减少，是网络拥塞状况得以改善，同时减少慢启动时间，时拥塞和丢包恢复速度更快

**首部压缩**

**服务端推送**

`服务端推送是一种在客户端发送请求之前发送数据的机制`。在 HTTP2.0中服务端可以对客户端的一个请求发送多个相应。例如：如果客户端发起主页请求，服务端可能会响应主页内容，logo，及样式表。`服务端推送还有一个很大优势：可以缓存；让在遵循同资源的情况下，不同页面之间可以共享缓存资源`。

[参考](https://www.zhihu.com/question/34074946)

#### APNs (Apple Push Notification service)

`推送指的是由APNs服务器、ProviderService、iOS系统、App构成的通讯系统，是移动互联网与传统的Web最明显的区别的地方。正因为有了推送，实现了服务端能够反向与用户建立联系，而不是等待用户访问Web服务器。这里我们着重讲一下APNs与ProviderService。`

`2014年6月份WWDC搭载iOS8及以上系统的iOS设备，能够接收的最大playload大小提升到2KB。低于iOS8的设备以及OS X设备维持256字节。`

`2015年12月17日起，发布 “基于 HTTP/2 的全新 APNs 协议”,iOS 系统以及 OS X 系统，统一将最大 playload 大小提升到4KB。`




