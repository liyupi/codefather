# Python 学习路线 | 26年最新零基础到精通一条龙（万人收藏⭐️）

> 编程导航学习网站：[学编程、做项目、拿 Offer！](https://www.codefather.cn)
> 
> 企业高频面试题库：[开始刷题，面试遇原题！](https://www.mianshiya.com)
>
> 精选简历模板大全：[1 分钟搞定简历！](https://www.laoyujianli.com)
>
> AI 资源导航网站：[获取最新 AI 黑科技！](https://ai.codefather.cn)
>
> 1 对 1 模拟面试：[随时随地提升面试能力](https://ai.mianshiya.com)
>
> 转 AI 应用开发求职：[1 对 1 规划 + 企业级项目 + 简历和面试辅导](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)



Python 求职高频面试题：[开始刷题](https://www.mianshiya.com/bank/1810643768400019458)



## 开篇介绍

Python 是一门诞生于上世纪九十年代初的编程语言，由荷兰程序员 Guido van Rossum 创造。Python 的设计哲学强调代码的可读性和简洁性，其语法非常接近自然语言，因此被称为 “最适合人类阅读的编程语言”。

**为什么 Python 这么火？**

主要有以下几个原因：

首先，Python 语法简单易学，其他语言 5 行代码才能实现的东西，Python 一行搞定！可以少写很多代码，开发效率极高。

其次，Python 的类库生态非常丰富，想做什么功能基本都有现成的代码，拿来直接用就行，无比方便！最重要的是，Python 是数据科学、人工智能、机器学习的首选语言，踩到了时代的风口。

![](https://pic.yupi.icu/1/image-20251124213430443.png)

特别是在 AI 时代，Python 的价值更加凸显。几乎所有主流的 AI 框架（TensorFlow、PyTorch、LangChain 等）都是基于 Python 的，大模型应用开发也主要用 Python。如果你想从事 AI 相关的工作，Python 是必学的语言。

但是，鱼皮这里要泼个冷水，很多同学可能听说过 “学了 Python 找不到工作” 的说法。这是为什么呢？

一方面，大多数企业不用 Python 来开发业务应用。因为 Python 的运行速度相对较慢（比 Java、Go 慢很多），不适合开发高并发、对性能要求高的系统，而企业级应用开发恰恰是程序员岗位占比最高的方向。

另一方面，虽然 Python 在 AI、数据科学领域很火，但这些岗位的门槛很高，不是会 Python 就能做的。这些岗位更看重的是算法能力、数学基础、领域知识，Python 只是一个工具而已。而且这些岗位竞争激烈，研究生居多。

**那还要不要学 Python 呢？**

我认为：**必须要学！** 但要明确学习目标。

如果你是想快速找开发工作，不建议把 Python 作为主语言，建议主学 Java 或 Go，把 Python 当成辅助工具。只需简单学学 Python 基础，就可以编写脚本自动化办公、做小工具、写爬虫，性价比很高。

如果你的目标是 AI、数据科学、算法研究，那 Python 是必学的，而且要深入学习。但同时也要加强算法、数学、领域知识的学习。

如果你是初学编程或出于好奇学编程，我也建议你学 Python，语法简单、好玩、能培养兴趣，这些对初学者非常重要。有了编程基础后，再学其他语言就会很快。

想了解更多关于 Python 的定位和学习建议，推荐观看鱼皮的视频：[保姆级 Python 学习路线](https://www.bilibili.com/video/BV133411C7u5/)



### 就业方向

学习 Python 后，有哪些常见的就业方向呢？

主要包括：

1. Python 后端开发工程师：使用 Django、Flask、FastAPI 等框架开发 Web 应用和后端服务。虽然岗位相对 Java 少一些，但在一些对开发速度要求高、对性能要求不那么极致的场景下，Python 也有应用。

2. 数据分析师：使用 Python 做数据处理、数据分析和数据可视化。需要熟悉 Pandas、NumPy、Matplotlib 等库，以及统计学、业务分析等知识。这是 Python 岗位中需求较大的方向之一。关于数据分析的详细学习，可以查看 [数据分析学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755430476853250)。

3. AI 算法工程师：从事机器学习、深度学习、自然语言处理、计算机视觉等方向的算法研究和开发。这是 Python 的王牌领域，但门槛很高，需要深厚的数学基础、算法功底，一般要求研究生及以上学历。关于机器学习的详细学习，可以查看 [机器学习学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990748464077647873)；关于深度学习的详细学习，可以查看 [深度学习学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990748511389396993)。

4. AI 应用开发工程师：开发 AI 应用，调用大模型 API，实现智能对话、内容生成等功能。这是 AI 时代新兴的方向，门槛相对算法岗低，但需要熟悉 LangChain、大模型 API 调用等技术。关于 AI 大模型应用开发的详细学习，可以查看 [AI 大模型应用开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1912024009574629377)。

5. 爬虫工程师：使用 Python 编写网络爬虫，抓取和处理网络数据。需要熟悉 requests、BeautifulSoup、Scrapy 等库，以及反爬虫技术。

6. 自动化测试工程师：使用 Python 编写自动化测试脚本，完成接口测试、UI 测试等工作。需要熟悉 pytest、selenium 等测试框架。关于自动化测试的详细学习，可以查看 [自动化测试学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755686727856129)。

7. 运维工程师：使用 Python 编写运维脚本，实现自动化运维。需要熟悉 Linux、Shell 脚本，以及各种运维工具。关于 Linux 运维的详细学习，可以查看 [Linux 运维学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190769740849154)。

8. 数据工程师：负责数据采集、数据清洗、数据处理等工作。需要熟悉大数据相关技术（Spark、Hadoop 等）以及 Python 的数据处理库。关于大数据开发的详细学习，可以查看 [大数据开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755401435492353)。

Python 同学转 AI 应用开发有天然的语言优势。如果你想往这个方向发展，可以先了解一下我们的 [AI 大模型全栈开发训练营](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)，或者直接扫码添加导师微信，免费评估你的转型可行性：

![AI 大模型全栈开发训练营海报](https://pic.yupi.icu/1/%E5%90%8E%E7%AB%AF%E8%BD%ACAI%E8%AE%AD%E7%BB%83%E8%90%A5%E6%B5%B7%E6%8A%A5.jpeg?imageSlim)



## 学习路线图

下面是完整的 Python 学习路线图，帮助大家理清学习脉络：

![Python 学习路线思维导图](https://pic.yupi.icu/1/roadmap-2026/mindmap/python-roadmap-1a4a5384.png)

## 整体学习建议

1）明确学习目标：Python 的应用方向很多（Web 开发、数据分析、AI、爬虫、自动化等），学习之前一定要先明确自己的目标方向，不同方向要学的东西差别很大。**不要什么都想学，最后什么都学不精。**

下面这张图展示了 Python 的学习路径。基础语法和进阶知识是所有方向共用的，学完之后再根据自己的目标选择一个方向深入。

![Python 学习路径：先学基础语法和进阶知识，再从 Web 开发、爬虫、数据分析、AI 开发、自动化运维中选择一个方向深入](https://pic.yupi.icu/1/roadmap-2026/lang-python/lang-python-01-%E5%AD%A6%E4%B9%A0%E6%96%B9%E5%90%91%E9%80%89%E6%8B%A9.png)

2）先打好基础：无论你选择哪个方向，Python 的基础语法和常用库都要先学扎实。基础打牢了，后面学什么方向都会快很多。

3）善用 AI 工具：Python 和 AI 的结合最紧密！学习 Python 的时候，可以大胆使用 AI 工具。遇到不懂的可以问 AI，写代码卡壳了可以让 AI 帮你生成模板代码。推荐使用鱼皮的 [AI 资源大全](https://ai.codefather.cn/)，里面有各种好用的 AI 编程工具。

![](https://pic.yupi.icu/1/ai%E8%B5%84%E6%BA%90%E5%A4%A7%E5%85%A8%E7%BD%91%E7%AB%99.png)

4）多动手实践：Python 最适合用来做各种小项目和工具，建议边学边做。比如学完基础就可以写个自动化脚本，学完爬虫就可以爬点数据分析，学完 AI 就可以做个聊天机器人。

5）工具属性：对于非 AI/数据方向的同学，建议把 Python 当成工具来学，了解基础语法和常用库即可，需要的时候查文档、用 AI 辅助写代码就行。不用花太多时间深入学习。



## 阶段 1：Python 基础（15-30 天，仅供参考）

### 学习建议

选择合适的开发工具：Python 的开发工具推荐 [PyCharm](https://www.jetbrains.com/pycharm/)（功能强大，JetBrains 出品）或 VS Code + Python 插件（轻量级）。PyCharm 有社区版，免费使用，功能已经够用了。

![](https://pic.yupi.icu/1/image-20251124214010407.png)



### 知识点

- Python 安装
- 开发工具 
   - PyCharm
   - Sublime
   - VS Code
- 变量 
   - 定义变量
   - 关键字
   - 命名规则
   - 基本数据类型
   - 类型转换
- 运算符和表达式
- 流程控制 
   - 条件分支
   - 循环
- 基本数据结构 
   - 字符串
   - 列表
   - 元组
   - 集合
   - 字典
- 函数 
   - 定义
   - 参数传递
   - 作用域
   - lambda 表达式
   - 常用内置函数
- ⭐ 面向对象编程 
   - 类和对象
   - 三大特性 
      - 封装 
         - self
         - 属性
         - 方法 
            - 类方法
            - 实例方法
            - 静态方法
         - 访问控制
      - 继承 
         - 单继承
         - 多继承
      - 多态 
         - 方法重写
   - 运算符重载
   - 装饰器
   - 反射
- 模块 
   - 导入模块
   - 常用模块 
      - 文件处理
      - 日期时间
- 包 
   - 导入包
   - 生成包
- 异常处理 
   - 捕获异常
   - try ... else ... finally 结构
   - 自定义异常
- 文件操作 
   - 文件开闭
   - 文件读写



### 学习资源

- ⭐ [黑马程序员 Python + AI 大模型零基础到项目实战](https://www.bilibili.com/video/BV1h1VbzHER2/)：涵盖 Python、Linux、LangChain、大模型应用开发
- ⭐ [黑马程序员 Python + AI 零基础入门到大神](https://www.bilibili.com/video/BV1sHU9BmEne)：覆盖 Python 核心语法、AI 应用、数据分析和 Web 应用开发，配有实战项目
- ⭐ [黑马程序员 8 天 Python 从入门到精通](https://www.bilibili.com/video/BV1qW4y1a7fU)：节奏紧凑，适合想快速掌握 Python 基础的同学
- [千锋教育 700 集零基础 Python 教程](https://www.bilibili.com/video/BV1R7411F7JV)：非常全面，基础、Web、爬虫、数据分析、AI 都讲了
- ⭐ [Python 官方文档](https://docs.python.org/zh-cn/3/)：官方中文文档，必读



## 阶段 2：Python 进阶（15-20 天，仅供参考）

### 学习建议

1）掌握并发编程：Python 的并发编程包括多线程、多进程、协程三种方式，每种都有自己的应用场景。特别是协程（asyncio），在 Python 3.5 之后变得非常重要，很多现代的 Python 框架（如 FastAPI）都是基于协程的。

下面这张图用厨房做了个比喻。多线程像几个厨师共用一个灶台，受 GIL（全局解释器锁）限制，同一时刻只有一个线程在执行 Python 代码，比较适合等待网络和磁盘的 IO 密集型任务；多进程像每个厨师都有自己的厨房，能真正同时干活，适合计算量大的 CPU 密集型任务；协程则是一个厨师在等水烧开的间隙去照看别的锅，用 asyncio 就能实现。

![Python 三种并发方式对比：多线程共用灶台受 GIL 限制适合 IO 密集，多进程各用一个厨房适合 CPU 密集，协程是一个厨师在等待时切换照看多口锅，对应 asyncio](https://pic.yupi.icu/1/roadmap-2026/lang-python/lang-python-02-%E5%B9%B6%E5%8F%91%E6%96%B9%E5%BC%8F%E5%AF%B9%E6%AF%94.png)

2）了解 Python 的最佳实践：建议阅读 [PEP 8 代码规范](https://peps.python.org/pep-0008/)，学习如何写出 Pythonic 的代码。



### 知识点

- 函数进阶 
   - 闭包
   - 匿名函数
   - 生成器函数
   - 装饰器
   - 高阶函数
- 正则表达式。关于正则表达式的详细学习，可以查看 [正则表达式学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990756025048805377)
- 数据库编程
   - 数据库基础。关于 MySQL 数据库的详细学习，可以查看 [MySQL 数据库学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190581420793858)
   - SQL 编写。关于 SQL 的详细学习，可以查看 [SQL 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755217309741058)；
   - 查询 
      - 聚合
      - 分组
      - 关联
      - 排序
   - 事务
   - 数据库设计
   - 数据库调优
- 并发编程 
   - 同步和异步
   - 阻塞和非阻塞
   - 多线程
   - 多进程
   - 协程
   - 并发类库
- 网络编程 
   - 网络基础（七层模型、IP）
   - 网络协议（TCP、UDP、HTTP、HTTPS、FTP、DNS）
   - WebSocket



## 方向 1：Web 开发（选学，30-45 天）

### 学习建议

1）选择框架：Python 的 Web 框架主要有 Django、Flask、FastAPI。新手建议从 [Django](https://www.djangoproject.com/) 开始学，功能最全面。

![](https://pic.yupi.icu/1/image-20251124215831533.png)

2）Python Web 岗位相对较少：要有心理准备，Python Web 开发的岗位相对 Java、Go 少很多。如果想做 Web 开发找工作，建议主学 Java 或 Go，Python 作为辅助。



### 知识点

- Django 框架 
   - 安装和跑 Demo
   - MVT 分层
   - 模型 
      - 数据库基础
      - ORM 
         - 单表查询
         - 多表查询
         - 聚合查询
   - 视图
   - 模板 
      - 模板语法
      - 静态资源
   - 路由
   - Django Admin 管理工具
   - 测试
   - 会话
   - 鉴权
   - 文件上传
   - 中间件
   - 高级特性 
      - 分页
      - 缓存 
         - 本地缓存
         - Redis 分布式缓存
      - 序列化
      - 信号
      - celery 任务调度
   - Restful API 开发 
      - 概念
      - 数据序列化
      - Django Rest Framework
   - 部署
   - 项目实战
- 前端基础 
   - HTML
   - CSS
   - JavaScript
- Flask 框架



### 学习资源

- ⭐ [Django 官方教程](https://docs.djangoproject.com/zh-hans/stable/)：Django 官方中文文档
- [FastAPI 官方文档](https://fastapi.tiangolo.com/zh/)：FastAPI 中文文档，现代 Python Web 框架
- [黑马程序员 FastAPI 从入门到实战](https://www.bilibili.com/video/BV1zV2QBtE39)：涵盖路由、依赖注入、Pydantic、异步编程、ORM 和项目拆分



## 方向 2：爬虫开发（选学，20-30 天）

### 学习建议

1）了解爬虫的合法性：爬虫只能在法律允许的范围内使用，不要爬取个人隐私信息、不要对网站造成压力、要遵守 robots.txt 协议。违法爬虫是要负法律责任的！（到时候别说鱼皮没提醒过）

![](https://pic.yupi.icu/1/python%E7%88%AC%E8%99%AB%E8%A1%A8%E6%83%85%E5%8C%85.jpg)

2）爬虫岗位相对较少：爬虫工程师的岗位不多，而且很多公司都有法务风险。建议把爬虫当成一项技能来学，而不是作为主要的求职方向。

3）先理解爬虫的基本流程：不管用什么库，爬虫做的事情都可以拆成发送请求、获取网页、解析数据、保存数据这四步，下面这张图把它们串了起来。动手之前先看一眼目标网站的 robots.txt，确认哪些内容允许抓取。

![爬虫的四个步骤：用 requests 发送请求、获取网页、用 BeautifulSoup 解析数据、保存数据，同时遵守 robots.txt 规则](https://pic.yupi.icu/1/roadmap-2026/lang-python/lang-python-03-%E7%88%AC%E8%99%AB%E6%B5%81%E7%A8%8B.png)



### 知识点

- 概念
- 合法性
- 数据抓取 
   - 常用网络协议（http / https）概念
   - 请求 
      - 请求头
      - 请求参数
      - 请求类型
   - 响应 
      - 响应头
      - 响应参数
   - requests 模块
   - urllib 模块
   - 模拟登陆
   - 静态 / 动态网站抓取
   - 无头浏览器 
      - selenium
      - puppeteer
- 数据解析 
   - 常用标签
   - BeautifulSoup
   - 正则表达式
   - xpath
- 数据导出 
   - 文件 
      - Excel
      - CSV
   - 数据库 
      - MongoDB
      - MySQL
   - 中间件 
      - Redis
- Scrapy 框架 
   - 核心概念 
      - 命令行工具
      - Spiders
      - Selectors
      - Items
      - Item Loaders
      - 管道
      - Scrapy Shell
      - Link Extractors
   - 调度器
   - 分布式爬虫
   - 部署
- 并发异步爬虫 
   - aioHttp
   - asyncio
- 高级 
   - IP 代理
   - 验证码识别
   - APP 抓取
   - 增量式爬虫
- 项目实战
- 反爬虫 
   - 请求头限制
   - 验证码
   - 黑白名单
   - 封禁 IP
   - 数据加密
   - 数据混淆
   - 行为分析



### 学习资源

- [GenJi 的 Python + 爬虫公开课](https://www.bilibili.com/video/BV1d54y1g7db)：UP 主原创的入门课程，用 4 个小时讲清楚 Python 基础和爬虫的核心用法
- [Python 爬虫编程基础 5 天速成](https://www.bilibili.com/video/BV12E411A7ZQ)：快速入门爬虫
- [崔庆才的个人博客](https://cuiqingcai.com/)：《Python 3 网络爬虫开发实战》作者的博客，有大量免费的爬虫教程和案例
- [Scrapy 官方文档](https://docs.scrapy.org/en/latest/)：Scrapy 框架官方文档



## 方向 3：数据分析 / 数据科学（选学，45-60 天）

### 学习建议

1）数据分析需要一定的数学基础（统计学、概率论、线性代数等），不需要特别深入，但基本概念要理解。

2）数据分析最好的学习方法就是 **用真实的数据集来练习**。可以从 [Kaggle](https://www.kaggle.com/)、UCI 等网站下载数据集，尝试做一些数据分析项目。

![](https://pic.yupi.icu/1/image-20251124214752843.png)

3）按流程来练习：一个完整的数据分析项目，通常要经过获取数据、数据清洗、分析统计、可视化这几步，下面这张图标出了每一步最常用的库。建议拿到数据集后就按这个顺序走一遍，每一步都用代码实现出来。

![数据分析的四个步骤：获取数据、用 Pandas 做数据清洗、用 NumPy 做分析统计、用 Matplotlib 做可视化](https://pic.yupi.icu/1/roadmap-2026/lang-python/lang-python-04-%E6%95%B0%E6%8D%AE%E5%88%86%E6%9E%90%E6%B5%81%E7%A8%8B.png)



### 知识点

- Linux 环境
- Shell 脚本编写
- 脚本管理
- 脚本发布
- Python 运维库
- 常用运维工具



### 数据分析（数据科学）

- 环境搭建 
   - Anaconda
   - Conda
   - Miniconda
   - Jupyter Notebook
- 常用数据结构
- 常用类库 
   - Numpy 
      - 数组
      - 索引
      - 切片
      - 多维数组
      - 函数
   - Pandas 
      - Series
      - DataFrame
      - 索引
      - 对齐
      - 函数
      - 统计
- 数据处理 
   - 数据清洗
   - 层次化索引
   - 数据连接
   - 数据合并
   - 分组聚合
   - 轴向旋转
- 数据可视化 
   - matplotlib
   - seaborn
   - pyechart



### 学习资源

- ⭐ [尚硅谷 Python 数据分析教程](https://www.bilibili.com/video/BV1D9GLzyEL6)：零基础讲解 NumPy、Pandas、Matplotlib 数据分析和可视化
- [黑马程序员 Python 数据分析全套教程](https://www.bilibili.com/video/BV1ReshzoEgG)：除了 NumPy、Pandas、Matplotlib，还会讲 Linux、MySQL 等数据处理相关技术
- [自学数据分析课程](https://www.bilibili.com/video/BV1ZM4y1u7uF)：数据分析 + 可视化，适合办公党
- [Pandas 官方文档](https://pandas.pydata.org/docs/)：Pandas 官方文档
- [NumPy 官方文档](https://numpy.org/doc/)：NumPy 官方文档



## 方向 4：AI 开发（选学，60+ 天）

### 学习建议

1）AI 分两个方向，一个是算法研究（机器学习、深度学习），一个是应用开发（调用大模型 API、开发 AI 应用）。算法研究门槛极高；应用开发相对容易，会调用 API、会用框架就行。

2）算法方向要慎重选择！如果没有读研的打算、数学基础不好、没有相关专业背景，不建议选择算法方向。算法岗位竞争激烈，而且很多公司要求硕士及以上学历。

3）⭐️ AI 应用开发是新机会：随着大模型的普及，AI 应用开发成为新的方向。这个方向门槛相对低，就业机会多。系统的学习方法可以参考 [AI 大模型应用开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1912024009574629377)；如果想有人带着做企业级项目、准备面试，也可以了解一下我们的 [AI 大模型全栈开发训练营](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)，其中的 Python + AI 路线有一个用 FastAPI + LangChain + LangGraph 开发的企业级 Agentic RAG 知识库项目。

![](https://pic.yupi.icu/1/G6Sw3sbbsAA2PPG.jpeg)



### 知识点


- 数学基础 
   - 高等数学
   - 线性代数
   - 概率论
   - 统计分析
- 机器学习 
   - 特征工程
   - 模型 
      - 模型分类
      - 模型评估
      - 模型训练
      - 模型调优
   - 常用算法 
      - 监督和无监督学习
      - 回归（有监督） 
         - 线性回归
         - 决策树
         - 集成算法
      - 分类（有监督） 
         - 逻辑回归
         - 决策树
         - 支持向量机
         - 集成算法
         - 贝叶斯算法
      - 聚类（无监督） 
         - k-means
         - dbscan
      - 降维 
         - 主成分分析
         - 线性判别分析
      - 进阶 
         - GBDT 提升算法
         - lightgbm
         - EM 算法
         - 隐马尔科夫模型
   - 多因子模型
   - 常用库 
      - Scikit-learn
   - 量化交易策略
- 深度学习 
   - 数据预处理
   - 算法 
      - 神经网络
      - 卷积神经网络
      - 递归神经网络
      - 对抗生成网络
      - 序列网络模型
   - 常用算法
   - 框架和平台 
      - Tenserflow2
      - Pytorch
      - Keras
      - Caffe
- 自然语言处理（NLP）
- 图像处理
- 计算机视觉（CV）



### 学习资源

- ⭐ [黑马程序员 Python + AI 大模型实战](https://www.bilibili.com/video/BV1h1VbzHER2/)：从大模型私有化部署到应用开发
- [LLM Universe - 大模型应用开发教程](https://github.com/datawhalechina/llm-universe)：基于个人知识库的大模型应用开发
- [TensorFlow 官方教程](https://www.tensorflow.org/tutorials?hl=zh-cn)：深度学习框架
- [PyTorch 官方教程](https://pytorch.org/tutorials/)：深度学习框架



## 方向 5：自动化运维 / 测试（选学，15-20 天）

### 知识点

- Linux 环境
- Shell 脚本编写
- Python 运维库
  - psutil（系统和进程管理）
  - paramiko（远程连接）
  - fabric（自动化部署）
- 自动化测试
  - pytest（测试框架）
  - selenium（Web 自动化测试）
  - unittest（单元测试）
- CI/CD
  - Jenkins
  - GitLab CI

### 学习资源

- [Ansible 官方文档](https://docs.ansible.com/)：自动化运维工具
- [pytest 官方文档](https://docs.pytest.org/)：Python 测试框架
- [selenium 官方文档](https://www.selenium.dev/documentation/)：Web 自动化测试



## 项目实战

### 项目推荐

**鱼皮原创 Python 项目：**

- ⭐ [AI 智能 PPT 生成器](https://www.codefather.cn/course/2091823677833220098)：FastAPI + LangChain + LangGraph + React，用户输入主题或上传文档就能生成可编辑的 PPTX 文件，实战结构化输出、自纠错工作流、ARQ + Redis 异步任务和 SSE 实时进度推送
- ⭐ [全能 AI 修图智能体](https://www.codefather.cn/course/2099386518517915649)：FastAPI + LangGraph + React，实战 AI 智能体状态图、统一工具注册、异步任务队列、SAM 点选分割和人机协作
- [AI 闯关学习小程序](https://www.codefather.cn/course/2037104890135748610)：Taro 小程序 + FastAPI，实战 DeepSeek 大模型出题、Tavily 联网搜索、Chroma 向量库 RAG 知识库和小程序上线全流程
- [AI 万能视频下载总结器](https://www.codefather.cn/course/2027618983506640897)：纯 AI 编程开发的商业级网站，实战 FastAPI 后端、yt-dlp 视频解析、Stripe 海外支付和 SEO 优化

另外，[AI 爆款文章创作器](https://www.codefather.cn/course/2031299079576838146)、[企业级 AI 网关](https://www.codefather.cn/course/2029830328322994177) 和 [AI 大模型评测平台](https://www.codefather.cn/course/2029864890566553602) 这 3 个项目同时提供 Java、Go、Python 三种语言的教程，可以直接选择 Python 版本学习。

**项目教程和灵感：**

- ⭐ [project-based-learning](https://github.com/practical-tutorials/project-based-learning)：按编程语言分类的项目实战教程合集，Python 分类下有爬虫、Web 应用、机器学习等大量从零动手的项目
- [HelloGitHub](https://github.com/521xueweihan/HelloGitHub)：每月精选有趣、入门级的开源项目，其中 Python 项目很多，适合寻找练手灵感
- [geekcomputers/Python](https://github.com/geekcomputers/Python)：大量实用的 Python 小脚本，可以挑感兴趣的读懂后自己重写一遍

**经典开源项目：**

- [Python - 100 天从新手到大师](https://github.com/jackfrued/Python-100-Days)：十几万 star，系统的 Python 学习项目
- [awesome-python-applications](https://github.com/mahmoud/awesome-python-applications)：开源 Python 应用程序大全



## 常用类库

Python 能被广泛应用，很大程度上是因为其丰富的类库，就是他人提前写好并封装的代码。基本你要做什么东西都能找到对应的类库，直接看文档用就行了，大大提高开发效率！

开源项目 [awesome-python](https://github.com/vinta/awesome-python) 已经帮大家整理了各方向的 Python 类库，数量非常多。鱼皮在此基础上筛选了一些相对优质的库，分享给大家。



### 通用 Python 类库

#### Python 日期处理类库

- delorean：日期处理库
- pendulum：日期时间操作库
- dateutil：对标准 datetime 模块的强大扩展

#### Python 终端优化类库

- IPython：功能丰富的交互式 Python 解析器
- Jupyter Notebook：基于网页的用于交互计算的应用程序
- Prettytable：生成美观的 ASCII 格式的表格
- Colorama：让终端具有颜色
- bashplotlib：在终端中绘制基本图表
- emoji：支持在 Python 终端输出表情
- Ipyvolume：在 Jupyter notebook 中可视化 3d 体积和字形

#### Python 文本处理类库

- FlashText：高效的文本查找替换库
- furl：url 处理库
- pypinyin：汉字拼音转换工具
- simplejson：JSON 编 / 解码器
- JMESPath：JSON 查询语法库

#### 其他 Python 类库

-  Pipenv：Python 官方推荐的新一代包管理工具 
-  threading：自带的线程库 
-  multiprocessing：自带的多线程库 
-  Chardet：字符编码检测器 
-  logging：日志功能 
-  PySnooper：Python 调试工具 
-  sphinx：Python 文档生成器 
-  pyttsx3：文字转语音库 
-  PyWin32：提供和 windows 的交互 
-  shortuuid：生成唯一 uuid 的库 
-  more-itertools：支持迭代操作对象 
-  cryptography：密码学工具包 

### Python 网络请求 & 解析类库

- requests：HTTP 请求库
- aiohttp：异步 HTTP 网络库
- scrapy：分布式网页采集框架
- pyspider：一个强大的爬虫系统
- BeautifulSoup：从 HTML 或 XML 文件中提取数据的库
- you-get：网页视频下载器
- wget：网页文件下载
- musicdl：Python 音乐下载器

### Python 文件处理类库

- openpyxl：Excel 读写库
- tablib：处理表格数据
- csvkit：用于转换和操作 CSV 的工具
- XlsxWriter：操作 Excel
- python-docx：操作 office word 文档
- PyPDF2：操作 PDF 文档
- pdfminer：从 PDF 文档中抽取信息的工具
- xhtml2pdf：HTML 转 PDF 工具
- WeasyPrint：可视化网页，并支持导出为 PDF
- html2text：将 HTML 转换为 Markdown 文档
- xmltodict：像处理 JSON 一样处理 XML
- moviepy：基于脚本的视频编辑模块
- eyeD3：操作音频文件的工具
- pyAudioAnalysis：音频特征提取分析

### Python 界面开发类库

- pyQT：跨平台的用户界面开发框架
- Turtle：交互式绘画库
- pyglet：跨平台界面及多媒体框架
- wxPython：Python 用户界面开发工具
- Pygame：一组用来开发游戏的 Python 模块
- Manim：Python 数学动画引擎
- progressbar：一个滚动条函数库
- progress：进度条输出
- tqdm：快速、可扩展的进度条

### Python 测试类库

- nose：测试框架
- faker：生成假数据
- PyAutoGUI：跨平台 GUI 自动测试模块
- coverage：代码覆盖率测量
- sqlmap：自动 SQL 注入和渗透测试工具

### Python Web 开发类库

- Django：Python 界最流行的 web 框架
- Django REST framework：用于开发 web api 的框架
- FastAPI：快速构建 web 应用程序
- flask：Python 微型框架
- Twisted：一个事件驱动的网络引擎

### Python 运维类库

- psutil：跨平台的进程和系统工具模块
- supervisor：进程控制管理系统
- sh：让 Python 支持 shell 脚本
- dnspython：DNS 工具包
- scapy：数据包处理库
- pexpect：在伪终端中控制交互程序
- paramiko：远程连接服务
- Ansible：IT 自动化平台
- SaltStack：基础设施自动化和管理系统
- watchdog：管理文件系统事件的 API 和 shell 工具

### Python 图像处理 & 计算机视觉类库

- Pillow：图像处理库
- kornia：计算机视觉库
- Opencv：开源计算机视觉库
- Mahotas：计算机视觉和图像处理库
- Luminoth：计算机视觉的深度学习工具集

### Python 数据分析 & 数据科学类库

- NumPy：数值计算工具包
- Pandas：主流的数据分析工具
- pyecharts：基于百度 Echarts 的数据可视化库
- Dash：快速构建 Web 数据可视化应用
- matplotlib：Python 2D 绘图库
- Seaborn：基于 Matplotlib 的统计数据可视化库
- python-recsys：实现推荐系统的库
- vaex：高速大数据处理库
- SciPy：算法和数学工具库
- blaze：NumPy 和 Pandas 的大数据接口
- statsmodels：统计建模和计量经济学

### Python 人工智能类库

- Tensorflow：谷歌开源的最受欢迎的深度学习框架
- keras：深度学习封装库，快速上手神经网络
- Pytorch：具有张量和动态神经网络，并有强大 GPU 加速能力的深度学习框架
- Caffe2：一个轻量、模块化、可扩展的深度学习框架
- scikit-learn：基于 SciPy 构建的机器学习 Python 模块
- PyMC：马尔科夫链蒙特卡洛采样工具
- mmdetection：深度学习目标检测工具箱
- imbalanced-learn：不平衡学习工具包
- XGBoost：分布式梯度增强库
- Gym：强化学习算法的工具包

### Python 自然语言处理类库

- NLTK：自然语言处理工具包
- Gensim：话题建模库
- Pattern：自然语言处理工具
- fuzzywuzzy：用于字符串模糊匹配、令牌匹配等
- TextBlob：为常见的自然语言处理任务提供统一的 API
- PyFlux：时间序列处理库
- jieba：中文分词工具



## 求职备战

### 学习建议

1）建议至少提前 3 个月开始准备、尽早做规划。必须明确自己的求职方向（Web、数据分析、AI 等），针对性地准备。

推荐阅读鱼皮的 [保姆级求职指南](https://www.codefather.cn/course/job)。

2）打磨简历：简历上一定要有能体现你 Python 能力的项目。如果是 Web 方向，要有 Web 项目；如果是 AI 方向，要有 AI 项目。项目要能讲清楚背景、技术选型、实现思路。

建议使用 [老鱼简历](https://www.laoyujianli.com/) 制作简历，有很多优质的模板。

![](https://pic.yupi.icu/1/%E8%80%81%E9%B1%BC%E7%AE%80%E5%8E%86%E7%BD%91%E7%AB%99.png)

关于如何写好简历，推荐学习鱼皮的 [保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)。

3）多刷面试题：使用 [面试鸭](https://www.mianshiya.com/) 刷题，支持按公司、题型、难度筛选。Python 的面试题主要考察语言基础、常用库、以及你选择的方向（Web、数据分析、AI 等）。

![](https://pic.yupi.icu/1/%E9%9D%A2%E8%AF%95%E9%B8%AD%E5%88%B7%E9%A2%98%E7%A5%9E%E5%99%A8python.png)

4）多看真实面经：[真实面经大全](https://www.codefather.cn/job/experience)、[几百场真实面试视频](https://www.codefather.cn/mockInterview)。

5）参与模拟面试：使用 [1 对 1 模拟面试](https://ai.mianshiya.com/) 提前练习，消除真实面试时的紧张感。

6）看面试题讲解视频：关注 [面试鸭 B 站账号](https://space.bilibili.com/3546383483144655)，有大量面试题讲解视频。

7）如果你的目标是 AI 应用开发岗，面试官会围绕你的 AI 项目一路追问。想提前演练这些追问、每场面试后有人帮你逐题复盘的话，可以了解一下 [训练营](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)。

更多求职干货：[编程导航求职干货分享](https://www.codefather.cn/learn?category=76&type=2)



### 面试题

**Python 基础面试题：**

- ⭐ [Python 面试题 - 面试鸭](https://www.mianshiya.com/bank/1810643768400019458)
- [Python 代码分析面试题 - 面试鸭](https://www.mianshiya.com/bank/1810643851299573761)
- [Python 手写代码面试题 - 面试鸭](https://www.mianshiya.com/bank/1810643851299573761)

**AI 相关面试题：**

- [机器学习面试题 - 面试鸭](https://www.mianshiya.com/bank/1821834636175642625)
- [深度学习面试题 - 面试鸭](https://www.mianshiya.com/bank/1821834656568348674)
- [自然语言处理面试题 - 面试鸭](https://www.mianshiya.com/bank/1821834668446617601)
- [计算机视觉面试题 - 面试鸭](https://www.mianshiya.com/bank/1821834679154675713)
- [AI 应用面试题 - 面试鸭](https://www.mianshiya.com/bank/1821834688998707201)



## 持续学习资源

### 官方资源

- ⭐ [Python 官方网站](https://www.python.org/)：Python 官网
- ⭐ [Python 官方文档](https://docs.python.org/zh-cn/3/)：官方中文文档，必读
- [PEP 8 代码规范](https://peps.python.org/pep-0008/)：Python 代码规范
- [Python 官方教程](https://docs.python.org/zh-cn/3/tutorial/)：官方入门教程

### 视频教程

- ⭐ [千锋教育 700 集零基础 Python 教程](https://www.bilibili.com/video/BV1R7411F7JV)：非常全面，基础、Web、爬虫、数据分析、AI 都讲了
- ⭐ [黑马程序员 8 天 Python 从入门到精通](https://www.bilibili.com/video/BV1qW4y1a7fU)：节奏紧凑，基础知识讲得很清楚
- [黑马程序员大模型 Python 语言进阶](https://www.bilibili.com/video/BV1U2WmzfEqp)：从面向对象讲到数据结构和算法，适合学完基础后进阶
- [北京大学数据结构与算法 Python 版](https://www.icourse163.org/course/PKU-1206307812)：中国大学 MOOC 上的名校课程
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/)：《Python 编程快速上手》的英文原版，作者免费公开在线阅读，讲的都是处理 Excel、PDF、邮件等自动化办公的实用技巧

### 书籍

- ⭐ [《Python 编程：从入门到实践》](https://book.douban.com/subject/36365320/)：适合零基础入门
- [《Python 学习手册》](https://book.douban.com/subject/30364619/)：系统全面的 Python 书籍
- [《笨办法学 Python 3》](https://book.douban.com/subject/30237842/)：通过练习学 Python
- [《Python 编程快速上手》](https://book.douban.com/subject/35387685/)：实用导向
- [《Python Cookbook 中文版》](https://book.douban.com/subject/26381341/)：Python 实用技巧
- [《父与子的编程之旅》](https://book.douban.com/subject/35224225/)：适合亲子学习
- ⭐ [《Python 深度学习》](https://book.douban.com/subject/36078304/)：深度学习入门
- [《Python 3网络爬虫开发实战》](https://book.douban.com/subject/30175598/)：爬虫实战
- [《Python 数据科学手册》](https://book.douban.com/subject/27667378/)：数据科学必读
- [《利用 Python 进行数据分析》](https://book.douban.com/subject/25779298/)：Pandas 作者编写
- [《轻量级 Django》](https://book.douban.com/subject/26932863/)：Django 实战

### 在线教程

- ⭐ [Python - 100 天从新手到大师](https://github.com/jackfrued/Python-100-Days)：十几万 star，系统的 Python 学习教程
- [廖雪峰 Python 教程](https://www.liaoxuefeng.com/wiki/1016959663602400)：图文并茂的入门教程
- [莫烦 Python 教程](https://mofanpy.com/)：包括基础、数据处理、机器学习等
- [Google Python 代码规范](https://google.github.io/styleguide/pyguide.html)：谷歌出品

### 在线实战平台

- ⭐ [蓝桥云课 Python 实战合集](https://www.lanqiao.cn/courses/?fee=free&tag=Python)：免费在线实战
- [CheckiO 游戏学 Python](https://py.checkio.org/)：通过游戏学 Python
- [Python Koans](https://github.com/gregmalcolm/python_koans)：通过测试学 Python
- [Interactive Coding Challenges](https://github.com/donnemartin/interactive-coding-challenges)：交互式 Python 挑战

### 开源代码

- [数据结构和算法 Python 实现](https://github.com/keon/algorithms)：经典算法实现
- [Python Machine Learning 代码](https://github.com/rasbt/python-machine-learning-book-3rd-edition)：机器学习实战代码
- [Python 小脚本](https://github.com/RealHacker/python-gems)：实用小工具集合

### Python 资源合集

- ⭐ [GitHub Python 专区](https://github.com/topics/python)：最新的 Python 开源项目
- ⭐ [awesome-python](https://github.com/vinta/awesome-python)：Python 类库大全
- [awesome-python-applications](https://github.com/mahmoud/awesome-python-applications)：开源 Python 应用程序大全
- [awesome-machine-learning](https://github.com/josephmisiti/awesome-machine-learning#python)：机器学习相关库
- [awesome-deep-learning](https://github.com/ChristosChristofidis/awesome-deep-learning)：深度学习框架
- [awesome-asyncio](https://github.com/timofurrer/awesome-asyncio)：Python 异步编程资源
- [awesome-jupyter](https://github.com/markusschanta/awesome-jupyter)：Jupyter 相关资源
- ⭐ [StackOverflow Python 专区](https://stackoverflow.com/questions/tagged/python)：解决问题必备

### 技术博客

- [Real Python Blog](https://realpython.com/)：Python 教程和最佳实践
- [Python Software Foundation Blog](https://pyfound.blogspot.com/)：Python 基金会官方博客
- [Google AI Blog](https://blog.google/technology/ai/)：谷歌 Python AI 应用
### 技术社区

- ⭐ [编程导航](https://www.codefather.cn/)：学习路线、项目教程、面试题、编程资源一站式平台
- [Learnku Python 技术论坛](https://learnku.com/python)：Python 中文社区

### 在线工具

- [Python 在线编程](https://www.online-python.com/)：在线运行 Python 代码
- [腾讯云 Python 在线手册](https://cloud.tencent.com/developer/devdocs)：在线文档
- [Python 模块推荐](https://pymotw.com/3/)：Python 模块周刊

### 其他资源

- ⭐ [Python 常见问题 FAQ](https://docs.python.org/zh-cn/3/faq/general.html)：官方提供
- [GitHub Python 趋势](https://github.com/trending/python)：最新热门项目


## 写在最后

Python 是一门非常友好的编程语言，语法简洁、功能强大、应用广泛。无论你是想做 AI 开发、数据分析，还是只是想学个工具提高工作效率，Python 都是很好的选择。

但是要记住，Python 只是工具，重要的是用 Python 能做什么。如果目标是找开发工作，建议主学 Java 或 Go，Python 作为辅助；如果目标是 AI、数据科学，那就要在 Python 的基础上，深入学习算法、数学、领域知识。

特别是在 AI 时代，Python 的价值会越来越高，因为几乎所有的 AI 框架都是基于 Python 的。掌握 Python + AI，将会拥有更强的竞争力。

希望这份学习路线能够帮助大家少走弯路，找到适合自己的学习方向。加油小伙伴们！

![](https://pic.yupi.icu/1/%E5%8A%A0%E6%B2%B9%E8%A1%A8%E6%83%85%E5%8C%85.jpeg)


## 程序员必备资源

1）程序员学习交流圈：[极客教程、实战项目、求职宝典](https://www.codefather.cn)

2）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

3）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

4）AI 知识资源大全：[前沿技术、最新 AI 资讯、提示词大全](https://ai.codefather.cn)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)

6）AI 求职训练营：[1 对 1 规划、企业级项目、简历和面试辅导](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)
