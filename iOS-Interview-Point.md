#### Swift Interview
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




