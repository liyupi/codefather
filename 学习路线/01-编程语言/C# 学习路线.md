# C# 学习路线 | 26年最新零基础到精通一条龙（万人收藏⭐️）

> 编程导航学习网站：[学编程、做项目、拿 Offer！](https://www.codefather.cn)
> 
> 企业高频面试题库：[开始刷题，面试遇原题！](https://www.mianshiya.com)
>
> 精选简历模板大全：[1 分钟搞定简历！](https://www.laoyujianli.com)
>
> AI 资源导航网站：[获取最新 AI 黑科技！](https://ai.codefather.cn)
>
> 1 对 1 模拟面试：[随时随地提升面试能力](https://ai.mianshiya.com)



C# 求职高频面试题：[开始刷题](https://www.mianshiya.com/bank/1984092061342732290)



## 开篇介绍

C#（读作 C Sharp）是微软开发的一门现代面向对象编程语言，最早随 .NET 框架一起发布。

C# 结合了 C++ 的强大功能和 Visual Basic 的易用性，语法简洁优雅，功能强大，是微软生态的核心编程语言。

虽然 C# 最初是为了开发 Windows 桌面应用而设计的，但随着 .NET 框架的发展，C# 的应用范围越来越广。现在 C# 不仅可以开发 Windows 桌面应用，还可以开发移动应用（Xamarin、MAUI）、游戏（Unity）、Web 应用（ASP.NET）、云服务等。

**为什么要学 C#？**

C# 是一门非常全面的编程语言，掌握 C# 可以让你在多个领域工作。如果你想开发 Unity 游戏，C# 是必学的脚本语言；如果你想开发 Windows 桌面应用，C# 是首选语言；如果你想开发企业级 Web 应用，ASP.NET Core 也是一个选择。而且 C# 的就业面很广，从游戏公司到传统企业，从互联网公司到金融机构，都有 C# 的岗位需求。

在 AI 时代，C# 也可以用于 AI 应用开发（虽然没 Python 和 Java 的生态那么好）。微软推出了 ML.NET 机器学习框架和 Microsoft Agent Framework 智能体开发框架（Semantic Kernel 和 AutoGen 的继任者），让 C# 程序员也能开发 AI 应用。



### 学习路线图

![C# 学习路线思维导图](https://pic.yupi.icu/1/roadmap-2026/mindmap/csharp-roadmap-e6ad57f9.png)



### 就业方向

学完 C# 后，可以从事以下岗位：

1. Unity 游戏开发工程师：使用 C# 开发 Unity 游戏。关于 Unity 游戏开发的详细学习，可以查看 [Unity 游戏开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755898217246722)
2. .NET 后端开发工程师：使用 ASP.NET Core 开发 Web 应用和 API
3. 桌面应用开发工程师：使用 WPF 或 WinForms 开发 Windows 桌面应用
4. 全栈工程师：ASP.NET Core 后端 + 前端框架
5. 移动端开发工程师：使用 .NET MAUI 开发跨平台移动应用



## 整体学习建议

1）C# 的语法设计得非常好，简洁优雅，比 Java 更现代、比 C++ 更简单。如果你有 Java 或 C++ 基础，学习 C# 会非常快。

2）关注 .NET 生态：C# 离不开 .NET，要了解 .NET 的核心库和框架，建议优先学习官方长期支持的 LTS 版本（比如 .NET 10）。

3）选择发展方向：C# 的应用范围很广，建议根据自己的兴趣选择方向（游戏开发、Web 开发、桌面应用等），重点学习相关的框架和技术。

4）多看微软官方文档：微软的官方文档写得非常好，遇到问题时，建议优先搭配 AI 工具来查阅微软官方文档。

C# 官方文档有中文版，首页就把入门教程、基础概念、新增功能和免费的学习路径整理好了，零基础的同学也可以直接从这里开始学。

![微软 C# 语言文档首页，提供入门教程、基础概念、新增功能和免费学习路径的入口](https://pic.yupi.icu/1/roadmap-2026/lang-csharp/lang-csharp-02-%E5%AE%98%E6%96%B9%E6%96%87%E6%A1%A3.png)

5）学习 C# 时可以多用 AI 工具（如 ChatGPT、Cursor）辅助学习和开发，可以在鱼皮的 [AI 资源大全](https://ai.codefather.cn/) 中发现很多优秀的工具。

![AI资源大全网站](https://pic.yupi.icu/1/AI%E8%B5%84%E6%BA%90%E5%A4%A7%E5%85%A8%E7%BD%91%E7%AB%99.png)



## 阶段 1：C# 基础语法（10-20 天，仅供参考）

### 学习目标

掌握 C# 的基础语法，能够编写简单的 C# 程序。



### 知识点

**基础语法【必学】：**

- 变量和常量
- 数据类型（int、float、double、string、bool）
- 运算符和表达式
- 控制流（if、switch、for、while、do-while、foreach）
- 数组和集合

**方法【必学】：**

- 方法的定义和调用
- 参数和返回值
- 方法重载
- ref 和 out 参数

**字符串【必学】：**

- 字符串的创建和操作
- 字符串插值（$""）
- StringBuilder

**异常处理【必学】：**

- try-catch-finally
- throw
- 自定义异常



### 学习建议

1）C# 的开发工具推荐 Visual Studio（Windows）或 Visual Studio Code（跨平台）+ .NET SDK。Visual Studio 是最强大的 C# IDE，功能完善。

2）C# 的字符串插值非常方便，可以在字符串中嵌入表达式，比 string.Format() 更简洁。

3）foreach 是 C# 遍历集合的标准方式，比 for 循环更简洁。

4）这个阶段要多写代码，熟悉 C# 的基本语法。可以在 Visual Studio 中创建控制台应用练习。



### 学习资源

- ⭐ [C# 官方文档](https://learn.microsoft.com/zh-cn/dotnet/csharp/)：微软官方文档
- [微软 Learn C# 入门课程](https://learn.microsoft.com/zh-cn/training/paths/get-started-c-sharp-part-1/)：微软官方的免费交互式课程，可以在浏览器里边学边写代码



## 阶段 2：面向对象编程（10-20 天，仅供参考）

### 学习目标

掌握 C# 的面向对象编程，理解类、对象、继承、多态等概念。



### 知识点

**类和对象【必学】：**

- 类的定义
- 字段、属性、方法
- 构造函数和析构函数
- this 和 base 关键字
- static 静态成员

**封装、继承、多态【必学】：**

- 访问修饰符（public、private、protected、internal）
- 继承
- 虚方法和重写（virtual、override）
- 抽象类和抽象方法（abstract）
- 接口（interface）
- 多态

**属性和索引器【必学】：**

- 自动属性
- 只读属性
- 索引器

**委托和事件【建议学】：**

- 委托（Delegate）
- 事件（Event）
- Lambda 表达式



### 学习重点

1）C# 的属性（Property）比 Java 的 getter/setter 更简洁，可以直接定义属性而不需要写方法。

2）接口在 C# 中非常重要，C# 不支持多继承，但支持实现多个接口。

3）委托和事件是 C# 的特色功能，可以实现回调和观察者模式。虽然相对复杂，但在 Unity 和 ASP.NET 中非常常用。

4）Lambda 表达式可以让代码更简洁，特别是在 LINQ 和事件处理中。



### 学习资源

- [C# 面向对象编程](https://learn.microsoft.com/zh-cn/dotnet/csharp/fundamentals/object-oriented/)：官方文档



## 阶段 3：C# 高级特性（15-20 天，仅供参考）

### 学习目标

掌握 C# 的高级特性，比如泛型、LINQ、异步编程等，让代码更加优雅和高效。



### 知识点

**泛型【必学】：**

- 泛型类和泛型方法
- 泛型约束
- 泛型集合（List<T>、Dictionary<TKey, TValue>）

**LINQ【必学】：**

- LINQ 查询语法
- LINQ 方法语法
- 常用 LINQ 操作（Where、Select、OrderBy、GroupBy）

**异步编程【必学】：**

- async 和 await
- Task 和 Task<T>
- 异步方法的编写

**扩展方法【建议学】：**

- 扩展方法的定义和使用

**空值处理【必学】：**

- 可空类型（Nullable<T> 和 ?）
- 空值合并运算符（??）
- 空条件运算符（?.）

**新特性（C# 9-12）【建议学】：**

- 记录类型（record）
- 模式匹配
- init 访问器
- 主构造函数（C# 12）
- 集合表达式（C# 12）



### 学习重点

1）LINQ 是 C# 的强大特性，可以用统一的语法查询各种数据源（数组、集合、数据库、XML 等）。LINQ 在数据处理中非常常用，一定要掌握。

你可以把 LINQ 想象成一条流水线，数据依次经过筛选、排序、转换等工序，每一步只关心自己的事情，代码读起来就像在描述需求。

![LINQ 数据处理流水线：原始数据经过 Where 筛选掉小于等于 2 的数，再经过 OrderBy 排序和 Select 乘以 10，得到最终结果](https://pic.yupi.icu/1/roadmap-2026/lang-csharp/lang-csharp-03-LINQ%E6%B5%81%E6%B0%B4%E7%BA%BF.png)

2）async/await 是 C# 异步编程的标准方式，可以让异步代码看起来像同步代码，大大提高了代码的可读性。

下面这张图对比了同步阻塞和 async/await 的区别。同步代码在等待数据库返回时，线程只能干等；使用 await 之后，线程可以先去处理其他请求，等数据返回了再继续执行后面的代码。

![同步阻塞和 async/await 的对比：同步时线程干等数据库返回，异步时线程先处理其他请求，数据返回后再继续执行](https://pic.yupi.icu/1/roadmap-2026/lang-csharp/lang-csharp-04-async%E5%AF%B9%E6%AF%94.png)

3）C# 每年都会发布新版本，引入新特性。建议多关注 C# 的最新特性，保持技术更新。

4）这个阶段的内容相对高级，建议先确保掌握了前面的基础知识，再学习高级特性。



### 学习资源

- [C# LINQ 教程](https://learn.microsoft.com/zh-cn/dotnet/csharp/linq/)：官方文档
- [C# async/await 教程](https://learn.microsoft.com/zh-cn/dotnet/csharp/asynchronous-programming/)：官方文档



## 阶段 4：.NET 框架和应用开发（15-30 天，仅供参考）


.NET 框架提供了丰富的类库和工具，支持 Web、桌面、移动等多种应用开发，是 C# 开发的重要基础。



### 学习目标

掌握 .NET 的核心框架，能够开发实际的应用。

💡 下面的知识点要根据自己感兴趣的方向来选择。



### 知识点

**ASP.NET Core（Web 开发）：**

- ASP.NET Core 的安装和使用
- MVC 模式
- 路由和控制器
- Razor 页面
- Web API 开发
- Entity Framework Core（ORM）

**WPF（桌面应用）：**

- WPF 的基础概念
- XAML 语法
- 数据绑定
- MVVM 模式

**.NET MAUI（跨平台应用）【可不学】：**

- .NET MAUI 的概念
- 跨平台 UI 开发

**Unity 游戏开发：**

- Unity 中的 C# 脚本
- MonoBehaviour 生命周期
- 详见：[Unity 游戏开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755898217246722)



### 学习建议

C# 的应用方向很多，建议根据自己的兴趣选择一个方向深入学习，不需要全部学完。如果想做 Web 开发，学习 ASP.NET Core；如果想做游戏开发，学习 Unity；如果想做桌面应用，学习 WPF。

下面这张图汇总了 C# 的主要应用方向，它们都建立在 .NET 平台之上，所以前面学的语法和基础类库在每个方向都用得上。

![C# 的主要应用方向：基于 .NET 平台，可以开发 Unity 游戏、ASP.NET Core 后端、WPF 桌面应用、.NET MAUI 移动端和 AI 应用](https://pic.yupi.icu/1/roadmap-2026/lang-csharp/lang-csharp-01-%E5%BA%94%E7%94%A8%E6%96%B9%E5%90%91.png)



### 学习资源

- [ASP.NET Core 官方文档](https://learn.microsoft.com/zh-cn/aspnet/core/)：官方文档
- [Unity 游戏开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755898217246722)：完整的 Unity 学习路线



## 阶段 5：项目实战（20-30 天，仅供参考）

### 学习目标

通过实际项目巩固所学知识，积累项目经验。



### 学习建议

1）从简单项目开始：先开发一些简单的项目，如控制台应用、桌面小工具等。

2）选择方向：根据你选择的方向（Web、游戏、桌面）开发相应的项目。

3）完整的开发流程：从需求分析到设计、开发、测试、部署，体验完整的项目开发流程。



### 项目推荐

控制台应用：

- 计算器
- 学生管理系统
- 文件管理工具

Web 应用（ASP.NET Core）：

- 博客系统
- 任务管理系统
- 电商网站

游戏（Unity）：

- [Unity Official Tutorials](https://github.com/Unity-Technologies)：Unity 官方教程和示例项目
- 更多可以看 [Unity 游戏开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755898217246722)

桌面应用（WPF）：

- 笔记应用
- 图片浏览器
- 音乐播放器

优质开源项目：

- ⭐ [awesome-dotnet](https://github.com/quozd/awesome-dotnet)：.NET 资源大全，包含各种 C# 库、框架和工具（20k+ stars）
- [ASP.NET Core Samples](https://github.com/dotnet/AspNetCore.Docs)：Microsoft 官方 ASP.NET Core 示例



## 阶段 6：求职备战（面试前 1 个月突击）

### 学习目标

熟练掌握 C# 常见面试题，准备好简历和项目经历，顺利通过面试。



### 学习建议

1）打磨简历和项目：简历上一定要有 C# 项目经历。建议使用 [老鱼简历](https://www.laoyujianli.com/) 制作简历，关于如何写好简历，推荐学习鱼皮的 [保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)。

![老鱼简历网站简历模板大全](https://pic.yupi.icu/1/%E8%80%81%E9%B1%BC%E7%AE%80%E5%8E%86%E7%BD%91%E7%AB%99%E7%AE%80%E5%8E%86%E6%A8%A1%E6%9D%BF%E5%A4%A7%E5%85%A8.png)

2）多刷面试题：C# 的面试题主要包括基础语法、面向对象、高级特性、.NET 框架等。建议使用 [面试鸭](https://www.mianshiya.com/) 刷题。

![面试鸭刷题神器热门八股文](https://pic.yupi.icu/1/%E9%9D%A2%E8%AF%95%E9%B8%AD%E5%88%B7%E9%A2%98%E7%A5%9E%E5%99%A8%E7%83%AD%E9%97%A8%E5%85%AB%E8%82%A1%E6%96%87.png)

3）对比 C# 和 Java：面试时可能会被问到 C# 和 Java 的区别，要能够说出 C# 的优势（如属性、LINQ、async/await 等）。

更多求职干货：[编程导航求职干货分享](https://www.codefather.cn/learn?category=76&type=2)



### 经典面试题

**基础语法：**

1. C# 有什么特点？
2. C# 和 Java 有什么区别？
3. var 关键字的作用是什么？
4. ref 和 out 有什么区别？

**面向对象：**

1. C# 的访问修饰符有哪些？
2. C# 如何实现多态？
3. 抽象类和接口有什么区别？
4. C# 的属性（Property）是什么？

**高级特性：**

1. 什么是委托？什么是事件？
2. 什么是 LINQ？如何使用？
3. async/await 的工作原理是什么？
4. 什么是泛型？为什么要使用泛型？

**其他：**

1. 值类型和引用类型有什么区别？
2. string 和 StringBuilder 有什么区别？
3. C# 的垃圾回收机制是怎样的？



### 面试题库

- ⭐ [C# 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1838761258828980226)
- [C# 面向对象面试题 - 面试鸭](https://www.mianshiya.com/bank/1838761213920567298)
- [C# 集合面试题 - 面试鸭](https://www.mianshiya.com/bank/1838761230756503554)
- [C# 并发面试题库 - 面试鸭](https://www.mianshiya.com/bank/1838761191313268737)
- [C# 底层原理面试题 - 面试鸭](https://www.mianshiya.com/bank/1838761177052635138)
- [C# .NET 面试题 - 面试鸭](https://www.mianshiya.com/bank/1838761146933338114)
- [C# WPF 面试题 - 面试鸭](https://www.mianshiya.com/bank/1838761134207819778)
- [C# 框架面试题 - 面试鸭](https://www.mianshiya.com/bank/1838761163509227522)



### 求职资源

- ⭐ [鱼皮的保姆级求职指南](https://www.codefather.cn/course/job)：从简历到面试的完整指南
- ⭐ [鱼皮的保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)：如何写出高质量简历
- [编程导航的求职干货分享](https://www.codefather.cn/learn?category=76&type=2)：求职经验和技巧
- [老鱼简历](https://www.laoyujianli.com/)：写简历工具 + 简历模板大全
- [真实面经大全](https://www.codefather.cn/job/experience)：了解真实的面试流程
- [几百场真实面试视频](https://www.codefather.cn/mockInterview)：观看他人的面试过程
- [1 对 1 模拟面试](https://ai.mianshiya.com/)：AI 模拟面试练习
- [面试题讲解视频](https://space.bilibili.com/3546383483144655)：面试鸭官方题解



## 持续学习资源

### 知识总结

- ⭐ [编程导航](https://www.codefather.cn/)：学习路线、项目教程、面试题、编程资源一站式平台
- ⭐ [C# 官方文档](https://learn.microsoft.com/zh-cn/dotnet/csharp/)：最权威的学习资料

### C# 专题资源

- [C# GitHub](https://github.com/dotnet/csharplang)：C# 语言设计
- [awesome-dotnet](https://github.com/quozd/awesome-dotnet)：.NET 资源大全
- [C#/.NET 学习指南](https://github.com/YSGStudyHards/DotNetGuide)：完整的学习指南

### 技术博客

- [.NET 官方博客](https://devblogs.microsoft.com/dotnet/)：微软 .NET 官方博客
- [Microsoft DevBlogs](https://devblogs.microsoft.com/)：微软开发者博客
- [C# Corner](https://www.c-sharpcorner.com/)：C# 技术社区



## 最后总结

C# 是一门优秀的现代编程语言，语法简洁优雅，功能强大，应用范围广。无论你想做游戏开发、Web 开发还是桌面应用开发，C# 都是优秀的选择。

学习 C# 建议从基础语法开始，逐步掌握面向对象、高级特性、.NET 框架。根据自己的兴趣选择发展方向，重点学习相关的框架和技术。在 AI 时代，C# 结合 ML.NET、Microsoft Agent Framework 等框架，可以快速开发 AI 应用。

希望这份学习路线能够帮助大家少走弯路，更高效地掌握 C#。

加油小伙伴们 💪🏻！

![](https://pic.yupi.icu/1/xiongmaotouthumb.jpeg)



## 程序员必备资源

1）程序员学习交流圈：[极客教程、实战项目、求职宝典](https://www.codefather.cn)

2）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

3）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

4）AI 知识资源大全：[前沿技术、最新 AI 资讯、提示词大全](https://ai.codefather.cn)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)
