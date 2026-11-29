# iOS 开发学习路线 | 26年最新零基础到精通一条龙（万人收藏⭐️）

> 编程导航学习网站：[学编程、做项目、拿 Offer！](https://www.codefather.cn)
> 
> 企业高频面试题库：[开始刷题，面试遇原题！](https://www.mianshiya.com)
>
> 精选简历模板大全：[1 分钟搞定简历！](https://www.laoyujianli.com)
>
> AI 资源导航网站：[获取最新 AI 黑科技！](https://ai.codefather.cn)
>
> 1 对 1 模拟面试：[随时随地提升面试能力](https://ai.mianshiya.com)



iOS 开发求职高频面试题：[开始刷题](https://www.mianshiya.com/bank/1820403194641326081)



## 开篇介绍

iOS 是苹果公司开发的移动操作系统，运行在 iPhone、iPad 等设备上。iOS 开发使用 Swift 编程语言和苹果提供的开发框架（UIKit、SwiftUI 等）。

**为什么要学 iOS 开发？**

首先，iOS 开发工程师的薪资普遍高于 Android 开发，一线城市的 iOS 开发工程师平均薪资在 20-40K，高级 iOS 开发可以达到 40-60K。而且 iOS 开发的技术门槛相对较高，竞争相对较小，更容易找到高薪工作。

![](https://pic.yupi.icu/1/image-20251203111035126.png)

虽然 iOS 的市场份额不如 Android，但 iOS 用户的付费意愿和消费能力普遍更高，这使得 iOS 应用的商业价值往往超过 Android 应用。从王者荣耀到抖音、从支付宝到微信，几乎所有主流应用都有 iOS 版本。

从技术层面来看，iOS 开发的技术栈相对统一，不像 Android 那样有很多碎片化的设备和系统版本。iOS 的开发体验也更好，Xcode（苹果官方 IDE）功能强大、调试方便。而且苹果对开发者非常友好，提供了完善的文档、[WWDC 视频](https://developer.apple.com/videos/)、示例代码等学习资源。



### 学习前提

学习 iOS 开发有一些硬件和软件要求：

硬件要求（这点可能劝退了不少同学，包括大学时的鱼皮）：
- 必须有一台 Mac 电脑（MacBook、iMac、Mac Mini 等）
- iOS 开发只能在 macOS 上完成，无法在 Windows 或 Linux 上开发

软件要求：
- 安装 Xcode（苹果官方 IDE，免费）
- 建议使用最新版本的 macOS 和 Xcode

知识储备：
- 掌握至少一门编程语言（建议 Swift 或 Java）。关于 Swift 的详细学习，可以查看 [Swift 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990754151050555394)
- 了解面向对象编程的基本概念
- 了解 Git 版本控制【建议】。关于 Git 的详细学习，可以查看 [Git 和 GitHub 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190804671012866)



### 学习路线图

![iOS 开发学习路线思维导图](https://pic.yupi.icu/1/roadmap-2026/mindmap/ios-development-roadmap-825d2a94.png)

### 就业方向

学完 iOS 开发后，对你从事下面的岗位有很大帮助：

1. iOS 开发工程师：开发和维护 iOS 应用，最主流的就业方向
2. 移动端开发工程师：同时负责 iOS 和 Android 开发
3. 全栈工程师：前端 + 后端 + 移动端全栈开发
4. 跨平台开发工程师：使用 Flutter、React Native 开发跨平台应用
5. iOS 架构师：负责 iOS 应用的架构设计和技术选型
6. AI 应用开发工程师：开发移动端 AI 应用



## 整体学习建议

1）必须有 Mac 电脑！

这几乎是硬性要求，没有 Mac 就无法学习 iOS 开发。如果暂时买不起 Mac，可以先学习 Swift 语言（可以在 Linux 上运行），或者先学习 Android 开发。

2）虽然 Objective-C 是 iOS 的传统语言，但 Swift 是苹果官方推荐的首选语言，语法更现代、更安全。新项目基本都使用 Swift 开发，**建议直接学习 Swift**，不要在 Objective-C 上花太多时间。

3）SwiftUI 是 iOS 现代 UI 开发的标准，是未来趋势。虽然很多老项目还在使用 UIKit，但新项目越来越多地使用 SwiftUI。建议学完 iOS 基础后就学习 SwiftUI。

4）iOS 开发的学习必须结合项目实践。建议从简单的 App 开始（比如计算器、待办事项），逐步开发更复杂的应用（比如社交 App、电商 App）。在 AI 时代，也可以多多使用 [AI 资源导航](https://ai.codefather.cn/) 中的 AI 工具辅助开发。

![AI资源大全网站](https://pic.yupi.icu/1/AI%E8%B5%84%E6%BA%90%E5%A4%A7%E5%85%A8%E7%BD%91%E7%AB%99.png)

5）苹果提供了非常丰富的学习资源，包括官方文档、WWDC 视频、示例代码等。建议多看 WWDC 视频，了解最新的技术和最佳实践。



## 阶段 1：Swift 编程语言（15-30 天，仅供参考）

Swift 是苹果推出的用来接替 Objective-C 的现代编程语言，语法简洁优雅，性能优秀，安全性高。Swift 的可选类型（Optional）是它的核心特性，能够在编译期避免空指针异常。



### 学习目标

掌握 Swift 编程语言，能够使用 Swift 完成基本的编程开发。



### 知识点

**Swift 基础语法【必学】：**

- 常量和变量（let、var）
- 基本数据类型（Int、Double、String、Bool）
- 运算符和表达式
- 控制流（if、switch、for、while）
- 可选类型（Optional）【重点】
- 元组（Tuple）

**函数和闭包【必学】：**

- 函数的定义和调用
- 参数和返回值
- 闭包（Closure）
- 尾随闭包（Trailing Closure）

**面向对象编程【必学】：**

- 类和结构体
- 属性（存储属性、计算属性）
- 方法
- 继承
- 构造器（Initializer）
- 析构器（Deinitializer）

**高级特性【建议学】：**

- 协议（Protocol）
- 扩展（Extension）
- 泛型（Generics）
- 枚举（Enum）
- 错误处理（Error Handling）
- ARC（自动引用计数）

**集合类型【必学】：**

- 数组（Array）
- 字典（Dictionary）
- 集合（Set）



### 学习重点

1）可选类型（Optional）是 Swift 的核心特性，用于处理值可能为空的情况。要深入理解可选类型的解包（!、?、if let、guard let）。

你可以把可选类型想象成一个盒子，盒子里可能装着值，也可能是空的。下面这张图对比了几种常见的拆盒方式，强制解包遇到空盒子会直接崩溃，平时更推荐使用 if let、guard let 和 ?? 这几种安全的写法。

![Swift 可选类型就像一个可能为空的盒子：强制解包遇到空值会崩溃，if let、guard let 和 ?? 默认值是安全的解包方式](https://pic.yupi.icu/1/roadmap-2026/mobile-ios/mobile-ios-01-%E5%8F%AF%E9%80%89%E7%B1%BB%E5%9E%8B%E6%8B%86%E7%9B%92.png)

2）Swift 的协议（Protocol）类似于 Java 的接口，但功能更强大。协议是 Swift 编程的重要组成部分，要重点学习。

3）ARC（自动引用计数）是 Swift 的内存管理机制，要理解强引用、弱引用、无主引用的区别，避免循环引用导致的内存泄漏。

4）建议了解一下 Swift 和 Objective-C 的区别。Swift 语法更简洁、更安全、性能更好。如果看到老教程提到 Objective-C，可以跳过，重点学习 Swift。

5）这个阶段要多写代码，熟悉 Swift 的语法和特性。可以在 Xcode 的 Playground 中练习。

![](https://pic.yupi.icu/1/swift-playground-xcode-project.png)



### 学习资源

- ⭐ [Swift 官方文档（中文版）](https://swiftgg.gitbook.io/swift/)：最权威的学习资料
- [Hacking with Swift - 100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)：免费的 100 天学习计划，从 Swift 语法一路学到 SwiftUI 项目（英文）
- [《Swift 编程语言》](https://docs.swift.org/swift-book/)：苹果官方书籍（英文）
- [Kotlin 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990754117106053122)：Kotlin 和 Swift 有相似之处，可以对比学习



### 面试题库

- [iOS 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1820403194641326081)



## 阶段 2：iOS 基础（10-30 天，仅供参考）

### 学习目标

掌握 iOS 开发的基础知识，能够开发简单的 iOS 应用。



### 知识点

**Xcode 开发环境【必学】：**

- Xcode 的安装和使用
- 项目的创建和运行
- 模拟器的使用
- 真机调试【建议学】
- Interface Builder（可选，SwiftUI 时代可以跳过）

**iOS 应用结构【必学】：**

- App 的生命周期
- UIApplication 和 AppDelegate
- SceneDelegate（iOS 13+）
- MVC 设计模式

**视图和控制器（UIKit）【必学】：**

- UIView：视图的基类
- UIViewController：视图控制器
- UILabel、UIButton、UIImageView 等基础控件
- UITableView 和 UICollectionView
- Auto Layout：自动布局

**导航和页面跳转【必学】：**

- UINavigationController：导航控制器
- UITabBarController：标签栏控制器
- Segue：页面跳转
- 模态视图（Modal）

**数据存储【必学】：**

- UserDefaults：轻量级存储
- 文件系统：File Manager
- Core Data：苹果官方数据库框架【建议学】
- SQLite【建议学】

**网络请求【必学】：**

- URLSession：网络请求
- JSON 解析（Codable）
- 图片加载和缓存
- 第三方库（Alamofire、Kingfisher）【建议学】



### 学习建议

1）Xcode 是 iOS 开发的官方 IDE，功能强大但学习难度较大。建议先熟悉 Xcode 的基本操作，比如创建项目、运行模拟器、调试代码等。

2）iOS 13+ 引入了 SceneDelegate，用于管理多窗口场景。但对于新手来说，可以先不用深入学习 SceneDelegate，重点学习 AppDelegate。

3）UITableView 是 iOS 开发中最常用的控件，用于显示列表数据。一定要熟练掌握 UITableView 的使用，包括自定义 Cell、数据刷新等。

4）Auto Layout 是 iOS 的自动布局系统，可以适配不同尺寸的设备。虽然学习曲线较陡，但非常重要，一定要掌握。

5）网络请求是 App 开发的核心功能，要学习如何使用 URLSession 发起网络请求，如何解析 JSON 数据。



### 学习资源

- ⭐ [斯坦福 CS193p](https://cs193p.sites.stanford.edu/)：斯坦福大学免费公开的 iOS 开发课程，课程视频和作业都可以在线获取（英文）
- [苹果官方 iOS 开发教程](https://developer.apple.com/tutorials/app-dev-training)：官方教程



### 面试题库

- [iOS 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1820403194641326081)
- [iOS 进阶面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430414500134914)



## 阶段 3：SwiftUI 开发（10-30 天，仅供参考）

SwiftUI 是苹果推出的声明式 UI 框架，是 iOS 现代 UI 开发的标准和未来趋势。相比传统的 UIKit，SwiftUI 使用声明式语法，代码更简洁、开发效率更高。

![](https://pic.yupi.icu/1/try-again-button.png)



### 学习目标

掌握 SwiftUI 框架，能够使用 SwiftUI 快速开发 iOS 应用。



### 知识点

**SwiftUI 基础【必学】：**

- 声明式 UI 的概念
- View 和 ViewBuilder
- 基础控件（Text、Image、Button、TextField 等）
- 布局（VStack、HStack、ZStack、Spacer）
- 修饰符（Modifier）

**状态管理【必学】：**

- @State：视图的私有状态
- @Binding：状态的绑定
- @ObservedObject：观察对象
- @StateObject：状态对象
- @EnvironmentObject：环境对象

**列表和导航【必学】：**

- List：列表视图
- NavigationView 和 NavigationStack
- TabView：标签栏

**数据流【建议学】：**

- Combine 框架
- async/await：异步编程

**动画和手势【建议学】：**

- 动画（Animation）
- 转场（Transition）
- 手势（Gesture）



### 学习建议

1）SwiftUI 是声明式 UI 框架，和传统的命令式 UI（UIKit）完全不同。要转变思维方式，理解声明式编程的理念。

下面这张图对比了两种写法。用 UIKit 时，数据变了要你一步步手动去改界面；用 SwiftUI 时，你只需要描述 “界面长什么样”，状态一变，界面就会自动刷新。

![UIKit 命令式和 SwiftUI 声明式的对比：UIKit 需要手动创建控件、修改文字、刷新界面，SwiftUI 只需描述界面，状态改变后自动刷新](https://pic.yupi.icu/1/roadmap-2026/mobile-ios/mobile-ios-02-%E5%91%BD%E4%BB%A4%E5%BC%8F%E5%92%8C%E5%A3%B0%E6%98%8E%E5%BC%8F%E5%AF%B9%E6%AF%94.png)

2）状态管理是 SwiftUI 的核心，要深入理解 @State、@Binding、@ObservedObject 等属性包装器的区别和使用场景。

3）SwiftUI 的学习曲线相对平缓，API 简洁优雅。建议多看官方示例，多写代码练习。苹果早期的 “Introducing SwiftUI” 教程已经标注不再代表当前的写法，现在官方主推的是 Develop in Swift 系列教程，从 App 设计、SwiftUI、数据建模一直讲到机器学习和应用分发。

![苹果官方 Develop in Swift 教程首页，左侧按 App 设计、SwiftUI、数据建模、应用开发等章节组织](https://pic.yupi.icu/1/roadmap-2026/mobile-ios/mobile-ios-03-DevelopInSwift%E6%95%99%E7%A8%8B.png)

4）SwiftUI 还在快速发展中，每年的 iOS 新版本都会引入新特性。建议关注 WWDC 视频，了解最新的 SwiftUI 特性。



### 学习资源

- ⭐ [Develop in Swift 官方教程](https://developer.apple.com/tutorials/develop-in-swift)：苹果官方主推的 SwiftUI 入门教程，跟着最新的 Xcode 一步步做 App（英文）
- [Hacking with Swift - 100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)：每天一小节的免费课程，包含大量 SwiftUI 小项目（英文）



### 面试题库

- [iOS UI 面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430497443131393)



## 阶段 4：iOS 进阶（20-45 天，仅供参考）

GCD（Grand Central Dispatch）是苹果提供的多线程编程框架，用于处理并发任务。Combine 是苹果的响应式编程框架，用于处理异步事件流。掌握这些技术，能够开发出高性能、响应迅速的 iOS 应用。



### 学习目标

掌握 iOS 的进阶知识，能够开发复杂的 iOS 应用。



### 知识点

**多线程【必学】：**

- GCD（Grand Central Dispatch）
- DispatchQueue：主队列和后台队列
- async/await：异步编程（Swift 5.5+）
- Operation 和 OperationQueue【建议学】

**网络和数据【必学】：**

- URLSession 高级用法
- Combine 框架
- JSON 解析（Codable、JSONDecoder）
- 第三方网络库（Alamofire）【建议学】

**持久化【必学】：**

- UserDefaults
- FileManager
- Core Data【建议学】
- Realm 数据库【可不学】

**系统框架【建议学】：**

- Core Location：定位服务
- MapKit：地图
- Core Animation：动画
- AVFoundation：音视频
- PhotoKit：相册

**第三方库【建议学】：**

- CocoaPods：依赖管理工具
- Swift Package Manager：苹果官方依赖管理（推荐）
- 常用第三方库（Alamofire、Kingfisher、SnapKit 等）

**性能优化【建议学】：**

- 内存优化
- 启动优化
- 卡顿优化
- 网络优化
- Instruments 性能分析工具



### 学习建议

1）GCD 是 iOS 多线程编程的基础，要理解主队列和后台队列的区别。UI 操作必须放在主线程执行，耗时操作应该放在后台线程。

下面这张图展示了最常见的写法。下载图片、读写文件这类耗时任务交给后台队列，完成后再切换回主队列刷新界面，这样 App 才不会卡顿。

![GCD 主队列和后台队列的分工：耗时的下载任务放在后台队列执行，完成后切换回主队列更新界面](https://pic.yupi.icu/1/roadmap-2026/mobile-ios/mobile-ios-04-GCD%E9%98%9F%E5%88%97%E5%88%86%E5%B7%A5.png)

2）async/await 是 Swift 5.5+ 引入的新特性，大大简化了异步编程。建议优先学习 async/await，而不是传统的回调方式。

3）Core Data 是苹果官方的数据库框架，功能强大但学习难度也较大。对于简单的应用，可以使用 UserDefaults 或 SQLite；对于复杂的应用，建议学习 Core Data。

4）Swift Package Manager 是苹果官方的依赖管理工具，正在逐渐取代 CocoaPods。建议优先学习 Swift Package Manager。

5）性能优化是 iOS 开发的重要工作，要学习如何使用 Instruments 分析应用的性能瓶颈。



### 学习资源

- [iOS 性能优化教程](https://developer.apple.com/videos/)：WWDC 视频
- [Combine 框架教程](https://developer.apple.com/documentation/combine)：官方文档



### 面试题库

- [iOS 进阶面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430414500134914)
- [iOS 性能优化面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430633489575937)
- [iOS 原理面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430699713441793)



## 阶段 5：项目实战（30-60 天，仅供参考）

### 学习目标

通过实际项目巩固所学知识，积累项目经验。



### 学习建议

1）从简单项目开始：先开发一些简单的 App，如计算器、待办事项、天气查询等，熟悉 iOS 开发的流程。

2）逐步增加复杂度：尝试开发更复杂的应用，如社交 App、电商 App、音乐播放器等。

3）应用所学技术：在项目中应用 SwiftUI、Combine、Core Data 等技术，检验学习成果。

4）发布到 App Store：完成项目后，可以尝试发布到 App Store，体验完整的应用发布流程。

5）参加开源项目：GitHub 上有很多优秀的 iOS 开源项目，可以学习和贡献代码。



### 项目推荐

**入门级项目：**

- 计算器 App
- 待办事项 App
- 笔记 App
- 天气查询 App

**进阶级项目：**

- 社交 App（类似微信、微博）
- 电商 App（类似淘宝、京东）
- 音乐播放器（类似网易云音乐）
- 新闻资讯 App
- 视频播放器

**优质开源项目：**

- [SwifterSwift](https://github.com/SwifterSwift/SwifterSwift)：14k+ stars，500+ 个原生 Swift 扩展集合
- [Awesome Swift](https://github.com/matteocrippa/awesome-swift)：25k+ stars，Swift 优质库和资源大全
- [Ice Cubes](https://github.com/Dimillian/IceCubesApp)：7k+ stars，完全使用 SwiftUI 开发的开源社交客户端，适合学习真实项目的架构
- [awesome-ios](https://github.com/vsouza/awesome-ios)：iOS 资源大全
- [SwiftUI 示例项目](https://github.com/topics/swiftui)：SwiftUI 开源项目



### 学习资源

- [App Store 上架教程](https://developer.apple.com/app-store/submissions/)：官方文档



## 阶段 6：求职备战（面试前 1 个月突击）

### 学习目标

熟练掌握 iOS 开发常见面试题，准备好简历和项目经历，顺利通过面试。



### 学习建议

1）准备 iOS 项目：简历上一定要有 1-2 个完整的 iOS 项目，包括项目介绍、使用的技术栈、实现的功能、遇到的问题和解决方案等。

面试时可能会要求演示你的项目，要提前准备好项目的演示视频或在手机上安装好应用。

2）准备简历：建议使用 [老鱼简历](https://www.laoyujianli.com/) 快速制作简历；关于如何写好简历，推荐学习鱼皮的 [保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)。

![老鱼简历网站简历模板大全](https://pic.yupi.icu/1/%E8%80%81%E9%B1%BC%E7%AE%80%E5%8E%86%E7%BD%91%E7%AB%99%E7%AE%80%E5%8E%86%E6%A8%A1%E6%9D%BF%E5%A4%A7%E5%85%A8.png)

3）多刷面试题：iOS 的面试题主要包括 Swift 语言、UIKit/SwiftUI、多线程、网络、数据存储、性能优化等，建议多多利用 [面试鸭](https://www.mianshiya.com/) 刷题工具。

![面试鸭刷题神器热门八股文](https://pic.yupi.icu/1/%E9%9D%A2%E8%AF%95%E9%B8%AD%E5%88%B7%E9%A2%98%E7%A5%9E%E5%99%A8%E7%83%AD%E9%97%A8%E5%85%AB%E8%82%A1%E6%96%87.png)

4）面试官可能会问你对 iOS 最新技术的了解，如 SwiftUI、Combine、async/await 等。建议关注 WWDC 视频，了解最新的技术趋势。

更多求职干货：[编程导航求职干货分享](https://www.codefather.cn/learn?category=76&type=2)



### 经典面试题

**Swift 语言：**

1. Swift 有什么特点？
2. Swift 的可选类型是什么？如何使用？
3. Swift 的协议（Protocol）是什么？
4. Swift 的闭包是什么？如何避免循环引用？
5. Swift 的 ARC 是什么？如何工作的？

**iOS 基础：**

1. iOS 应用的生命周期是怎样的？
2. UIViewController 的生命周期方法有哪些？
3. MVC 设计模式是什么？
4. UITableView 如何优化性能？

**SwiftUI：**

1. SwiftUI 和 UIKit 有什么区别？
2. SwiftUI 的状态管理如何实现？
3. @State、@Binding、@ObservedObject 有什么区别？

**多线程和网络：**

1. GCD 是什么？如何使用？
2. 主线程和后台线程有什么区别？
3. 如何发起网络请求？URLSession 如何使用？
4. 如何解析 JSON 数据？

**性能优化：**

1. iOS 应用的启动优化如何做？
2. 如何避免内存泄漏？
3. 如何优化 TableView 的滚动性能？



### 面试题库

- ⭐ [iOS 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1820403194641326081)
- [iOS 进阶面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430414500134914)
- [iOS UI 面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430497443131393)
- [iOS 性能优化面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430633489575937)
- [iOS 原理面试题 - 面试鸭](https://www.mianshiya.com/bank/1820430699713441793)



### 求职资源

- ⭐ [鱼皮的保姆级求职指南](https://www.codefather.cn/course/job)：从简历到面试的完整指南
- ⭐ [鱼皮的保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)：如何写出高质量简历
- [编程导航的求职干货分享](https://www.codefather.cn/learn?category=76&type=2)：求职经验和技巧
- [老鱼简历](https://www.laoyujianli.com/)：写简历工具 + 简历模板大全
- [真实面经大全](https://www.codefather.cn/job/experience)：了解真实的面试流程
- [几百场真实面试视频](https://www.codefather.cn/mockInterview)：观看他人的面试过程
- [1 对 1 模拟面试](https://ai.mianshiya.com/)：AI 模拟面试练习
- [面试题讲解视频](https://space.bilibili.com/3546383483144655)：面试鸭官方题解



## 更多学习资源

### 知识总结

- ⭐ [编程导航](https://www.codefather.cn/)：学习路线、项目教程、面试题、编程资源一站式平台
- ⭐ [苹果开发者文档](https://developer.apple.com/documentation/)：最权威的学习资料
- [Swift 官方文档](https://swift.org/documentation/)：Swift 官方文档

### iOS 开发社区

- [Swift.org](https://swift.org/)：Swift 官方网站
- [iOS Dev Weekly](https://iosdevweekly.com/)：iOS 开发周刊
- [Hacking with Swift](https://www.hackingwithswift.com/)：Swift 和 SwiftUI 的免费教程网站，文章和示例非常丰富

### 技术博客

- [Swift 官方博客](https://www.swift.org/blog/)：Swift 语言官方博客
- [Apple Developer News](https://developer.apple.com/news/)：苹果开发者资讯
- [Airbnb Tech Blog](https://airbnb.tech/)：Airbnb 技术博客，包含 iOS 开发实践
- [Uber Engineering Blog](https://www.uber.com/blog/engineering/)：Uber iOS 架构

### WWDC 视频

- [WWDC 官方视频](https://developer.apple.com/videos/)：每年的 WWDC 大会视频，了解最新技术



## 写在最后

iOS 开发是一个技术门槛相对较高、但薪资待遇也相对较好的技术方向。虽然必须有 Mac 电脑才能学习，但一旦入门，你会发现 iOS 开发的体验非常好，技术栈也相对统一。

学习 iOS 开发建议优先学习 Swift 和 SwiftUI，这是 iOS 开发的未来方向。虽然很多老项目还在使用 UIKit，但新项目越来越多地使用 SwiftUI。掌握 SwiftUI，不仅能提高开发效率，还能让你在求职时更有竞争力。

在 AI 时代，iOS 平台对 AI 应用的支持越来越好。苹果推出了 Core ML、Create ML 等机器学习框架，可以在 iOS 设备上运行 AI 模型。

就讲到这里，希望这份学习路线能够帮助大家少走弯路，更快速地掌握 iOS 开发。加油各位未来的 IOS 大师们！

![](https://pic.yupi.icu/1/%E5%8A%A0%E6%B2%B9%E8%A1%A8%E6%83%85%E5%8C%85.jpeg)



## 程序员必备资源

1）程序员学习交流圈：[极客教程、实战项目、求职宝典](https://www.codefather.cn)

2）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

3）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

4）AI 知识资源大全：[前沿技术、最新 AI 资讯、提示词大全](https://ai.codefather.cn)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)
