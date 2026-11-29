# Node.js 学习路线 | 26年最新零基础到精通一条龙（万人收藏⭐️）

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



Node.js 求职高频面试题：[开始刷题](https://www.mianshiya.com/bank/1843955995837042689)



## 开篇介绍

Node.js 是一个基于 Chrome V8 引擎的 JavaScript 运行时环境，让 JavaScript 可以运行在服务器端。在 Node.js 出现之前，JavaScript 只能运行在浏览器中，主要用于前端开发。Node.js 的出现打破了这个限制，使得 JavaScript 可以用于后端开发、命令行工具、桌面应用等多种场景。

Node.js 的核心特点是事件驱动、非阻塞 I/O 模型，这使得 Node.js 非常适合处理高并发的 I/O 密集型应用，如 Web 服务器、实时通信、API 网关等。Node.js 使用单线程处理请求，但通过事件循环机制实现异步 I/O，能够同时处理成千上万的并发连接。

我画了一张图帮你理解。Node.js 就像一家只有一个服务员的餐厅，服务员接到点单后马上交给后厨，自己不站着等，而是继续接待下一位顾客，等菜做好了再按顺序端出去，这就是事件循环和非阻塞 I/O 的思路。

![Node.js 事件循环和非阻塞 I/O 示意图：单线程的事件循环像一个服务员，把请求交给后台 I/O 处理后继续接待下一个请求，完成的任务进入回调队列再依次处理](https://pic.yupi.icu/1/roadmap-2026/nodejs/nodejs-01-%E4%BA%8B%E4%BB%B6%E5%BE%AA%E7%8E%AF.png)

**为什么要学 Node.js？**

对于前端开发者来说，学习 Node.js 可以让你成为全栈工程师，既能开发前端界面，又能开发后端接口，大大提升你的竞争力。对于后端开发者来说，Node.js 是一个轻量级、高性能的后端技术选择，特别适合快速开发中小型应用。

💡 如果学过 Java 后端再学 Node 后端，可以说是轻而易举了。

Node.js 的生态系统非常丰富，npm（Node Package Manager）是全球最大的开源库生态系统，拥有数百万个开源包。无论你想实现什么功能，几乎都能找到现成的 npm 包，大大提高了开发效率。

![](https://pic.yupi.icu/1/image-20251128183935610.png)

必须要提的是，Node.js 也可以用于 AI 应用开发。虽然 AI 模型训练一般使用 Python，但 Node.js 可以用于 AI 应用的 API 开发、数据处理、前端交互等，是构建 AI 应用较为流行的方式。



### 学习前提

学习 Node.js 建议先掌握：
1. JavaScript 基础：变量、函数、对象、数组等基本语法
2. ES6+ 语法：箭头函数、Promise、async/await 等现代 JavaScript 语法
3. 前端基础：HTML、CSS、JavaScript【建议】

如果你还不会 JavaScript，关于 JavaScript 的详细学习，可以查看 [JavaScript 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990753900055015426)，或者查看 [前端开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190394078011393) 中的 JavaScript 部分。



### 学习路线图

![Node.js 学习路线思维导图](https://pic.yupi.icu/1/roadmap-2026/mindmap/nodejs-roadmap-aae83a15.png)

### 就业方向

学完 Node.js 后，有助于帮你从事下列岗位：

1. Node.js 后端开发工程师：使用 Node.js 开发后端服务和 API
2. 全栈工程师：前端 + Node.js 后端全栈开发
3. 前端工程师：使用 Node.js 开发前端工具链（Webpack、Vite 等）
4. DevOps 工程师：使用 Node.js 开发自动化运维工具
5. 微服务工程师：使用 Node.js 开发微服务

会 Node.js 的同学转 AI 全栈会很顺，前后端都能自己搞定。如果你感兴趣，可以了解一下我们的 [AI 大模型全栈开发训练营](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)，或者直接扫码添加导师微信，免费评估你的转型可行性：

![AI 大模型全栈开发训练营海报](https://pic.yupi.icu/1/%E5%90%8E%E7%AB%AF%E8%BD%ACAI%E8%AE%AD%E7%BB%83%E8%90%A5%E6%B5%B7%E6%8A%A5.jpeg?imageSlim)



## 整体学习建议

1）掌握 JavaScript 是前提：Node.js 使用 JavaScript 语言，如果 JavaScript 基础不牢固，学习 Node.js 会很吃力。建议先系统学习 JavaScript，特别是 ES6+ 的新特性。

2）理解异步编程：Node.js 的核心是异步非阻塞 I/O，要深入理解异步编程的概念。从回调函数到 Promise，再到 async/await，是一个循序渐进的过程。

下面这张图展示了异步写法的演进过程。回调函数层层嵌套容易写成 “回调地狱”，Promise 把嵌套改成了链式调用，async/await 则让异步代码读起来和同步代码一样直观。

![JavaScript 异步写法的演进：从层层嵌套的回调函数，到链式调用的 Promise，再到像同步代码一样直观的 async/await](https://pic.yupi.icu/1/roadmap-2026/nodejs/nodejs-02-%E5%BC%82%E6%AD%A5%E5%86%99%E6%B3%95%E6%BC%94%E8%BF%9B.png)

3）多做项目实践：Node.js 的学习必须结合项目实践。建议从简单的 HTTP 服务器开始，逐步开发 RESTful API、Web 应用、实时聊天等项目。

4）善用 npm 生态：npm 有数百万个开源包，学会使用 npm 包可以大大提高开发效率。但也要避免过度依赖第三方包，有些核心逻辑还是要自己实现。

5）学习 Node.js 时建议多用 AI 工具辅助开发，如生成代码、调试错误、理解概念等，有时间可以多到鱼皮的 [AI 资源大全](https://ai.codefather.cn/) 中找找工具、看看资讯。

![AI资源大全网站](https://pic.yupi.icu/1/AI%E8%B5%84%E6%BA%90%E5%A4%A7%E5%85%A8%E7%BD%91%E7%AB%99.png)



## 阶段 1：Node.js 基础（8-15 天，仅供参考）

### 学习目标

理解 Node.js 的基本概念，掌握 Node.js 的安装和基本使用。



### 知识点

**Node.js 基础概念【必学】：**

- Node.js 的定义和特点
- Node.js 的应用场景
- 事件驱动和非阻塞 I/O
- 单线程模型
- 事件循环（Event Loop）

**安装和配置【必学】：**

- Node.js 的安装（官网下载、nvm 管理版本）
- npm 的使用（安装、卸载、更新包）
- package.json 文件
- node_modules 目录

**模块系统【必学】：**

- CommonJS 模块（require、module.exports）
- ES Module（import、export）
- 内置模块和第三方模块
- 自定义模块

**npm 包管理【必学】：**

- npm init：初始化项目
- npm install：安装依赖
- npm scripts：脚本命令
- package-lock.json
- yarn 和 pnpm【建议学】



### 学习建议

1）建议使用 nvm（Node Version Manager）来管理 Node.js 版本，方便在不同项目之间切换 Node.js 版本。配置环境时可以参考鱼皮的 [1 分钟搞定 Java 和前端开发环境视频](https://www.bilibili.com/video/BV14SUNYREv8)。

2）CommonJS 是 Node.js 的传统模块系统，ES Module 是 JavaScript 的标准模块系统。Node.js 现在同时支持两种模块系统，建议优先学习 ES Module。

3）npm 是 Node.js 的默认包管理器，但 yarn 和 pnpm 在某些方面更优秀（如速度、磁盘占用），建议了解 yarn 和 pnpm。

4）这个阶段要 **多动手实践**，创建简单的 Node.js 脚本，熟悉 Node.js 的基本操作。

5）除了 API 文档，Node.js 官网还有一个 Learn 板块，从 Node.js 和浏览器的区别、V8 引擎、npm、版本管理讲到调试和安全实践，每篇只需要几分钟就能读完，很适合配合视频教程一起看。

![Node.js 官网的 Learn 板块，左侧是入门、npm、版本管理、调试等主题目录，右侧是 Node.js 简介正文](https://pic.yupi.icu/1/roadmap-2026/nodejs/nodejs-03-%E5%AE%98%E7%BD%91Learn%E6%9D%BF%E5%9D%97.png)



### 学习资源

- [尚硅谷 Node.js 视频教程](https://www.bilibili.com/video/BV1gM411W7ex/)：零基础视频教程，从新手到高手
- [20 分钟入门 Node.js](https://www.bilibili.com/video/BV1vVyeYMEAs)
- [Node.js 官方入门教程](https://nodejs.org/en/learn)：官网的 Learn 板块，按主题讲解核心概念
- [Node.js 官方文档](https://nodejs.org/docs/latest/api/)：官方文档
- [Node.js 中文文档](https://nodejs.cn/)：中文翻译



## 阶段 2：Node.js 核心模块（8-15 天，仅供参考）

### 学习目标

掌握 Node.js 的核心模块，能够使用 Node.js 完成文件操作、网络请求等基本开发。



### 知识点

**文件系统（fs）【必学】：**

- 读取文件（readFile、readFileSync）
- 写入文件（writeFile、writeFileSync）
- 文件信息（stat）
- 目录操作（mkdir、readdir）
- 文件流（Stream）

**路径处理（path）【必学】：**

- path.join()：路径拼接
- path.resolve()：绝对路径
- path.dirname()、path.basename()、path.extname()

**HTTP 模块【必学】：**

- 创建 HTTP 服务器
- 处理请求和响应
- 路由处理
- 静态文件服务

**事件（events）【必学】：**

- EventEmitter
- on()：监听事件
- emit()：触发事件
- once()、off()

**流（Stream）【建议学】：**

- 可读流（Readable）
- 可写流（Writable）
- 管道（pipe）

**Buffer【建议学】：**

- Buffer 的创建和使用
- Buffer 和字符串的转换

**其他核心模块【建议学】：**

- url：URL 解析
- querystring：查询字符串解析
- crypto：加密
- util：工具函数



### 学习重点

1）fs 模块是 Node.js 最常用的核心模块之一，要熟练掌握文件的读写操作。同步方法（如 readFileSync）会阻塞代码执行，建议使用异步方法。

2）HTTP 模块是 Node.js 的核心，可以用来创建 Web 服务器。虽然实际开发中更推荐使用 Express、Koa 等框架，但理解 HTTP 模块的工作原理非常重要。

3）事件驱动是 Node.js 的核心特性，要理解 EventEmitter 的工作原理。Node.js 的很多模块都继承自 EventEmitter。

4）Stream 是 Node.js 处理大文件的利器，可以边读边处理，避免一次性加载整个文件到内存。



### 学习资源

- [Node.js 核心模块教程](https://nodejs.org/docs/latest/api/)：官方文档



### 面试题库

- [Node.js 面试题 - 面试鸭](https://www.mianshiya.com/bank/1843955995837042689)

![面试鸭前端 Node 高频八股文](https://pic.yupi.icu/1/image-20251128185237901.png)



## 阶段 3：Web 框架（10-20 天，仅供参考）


Web 框架包括 Express、Koa 等，提供了快速构建 Web 应用的工具和中间件，是 Node.js 后端开发的核心。



### 学习目标

掌握 Express 或 Koa 框架，能够快速开发 RESTful API。



### 知识点

**Express 框架【必学】：**

- Express 的安装和使用
- 路由（Router）
- 中间件（Middleware）
- 请求和响应对象
- 模板引擎（EJS、Pug）【可不学】
- 错误处理
- 静态文件服务

**Koa 框架【建议学】：**

- Koa 的特点（洋葱模型）
- Koa 中间件
- Koa 路由（koa-router）
- 错误处理

**RESTful API 设计【必学】：**

- RESTful API 的概念和规范
- HTTP 方法（GET、POST、PUT、DELETE）
- 状态码
- 参数传递（Query、Body、Params）
- API 文档（Swagger、Postman）

**身份认证【必学】：**

- Session 和 Cookie
- JWT（JSON Web Token）
- OAuth 2.0【建议学】

**文件上传【建议学】：**

- Multer 中间件
- 文件存储（本地存储、云存储）



### 学习建议

1）Express 是 Node.js 最流行的 Web 框架，简单易学，社区活跃。建议优先学习 Express。

2）Koa 是 Express 团队开发的新一代框架，采用 async/await 语法，代码更简洁。如果时间充足，建议学习 Koa。

3）中间件是 Express/Koa 的核心概念，要理解中间件的执行顺序和洋葱模型。

洋葱模型可以对照下面这张图来理解。请求会从外到内依次穿过日志、鉴权、参数解析等中间件，到达业务处理后，响应再从内到外原路返回，所以每个中间件在 "await next()" 前后都有机会执行代码。

![Koa 洋葱模型：请求从外到内依次经过日志、鉴权、解析参数中间件到达业务处理，响应再从内到外原路返回](https://pic.yupi.icu/1/roadmap-2026/nodejs/nodejs-04-Koa%E6%B4%8B%E8%91%B1%E6%A8%A1%E5%9E%8B.png)

4）RESTful API 是现代 Web 开发的标准，要理解 RESTful 的设计规范，如使用 HTTP 方法表示操作、使用 HTTP 状态码表示结果等。

5）JWT 是现代 Web 应用最常用的认证方式，要理解 JWT 的工作原理和使用方法。



### 学习资源

- ⭐ [Express 官方文档](https://expressjs.com/)：官方文档
- [Koa 官方文档](https://koajs.com/)：官方文档
- [尚硅谷 Node.js 视频教程](https://www.bilibili.com/video/BV1gM411W7ex/)：零基础视频教程，新手到高手
- [20 分钟入门 Node.js](https://www.bilibili.com/video/BV1vVyeYMEAs)



### 面试题库

- [Node.js 面试题 - 面试鸭](https://www.mianshiya.com/bank/1843955995837042689)
- [Node.js 框架面试题 - 面试鸭](https://www.mianshiya.com/bank/1846179720813404162)
- [Express 框架面试题 - 面试鸭](https://www.mianshiya.com/bank/1846180235148320769)
- [Koa 框架面试题 - 面试鸭](https://www.mianshiya.com/bank/1846179823896813569)



## 阶段 4：数据库操作（10-15 天，仅供参考）

### 学习目标

数据库操作是后端开发的必备技能，需要掌握如何在 Node.js 中连接和操作 MySQL、MongoDB 等数据库，能够对数据做增删改查。



### 知识点

**MySQL 操作【必学】：**

- mysql2 库
- 连接数据库
- 执行 SQL 语句
- 参数化查询（防止 SQL 注入）
- 连接池

**MongoDB 操作【建议学】：**

- mongoose 库
- 定义 Schema 和 Model
- CRUD 操作
- 查询和聚合

**ORM 框架【建议学】：**

- Sequelize：MySQL ORM
- Prisma：现代 ORM 框架（推荐）
- TypeORM

**Redis 操作【建议学】：**

- ioredis 库
- 基本操作（set、get、del）
- 缓存应用



### 学习建议

1）Node.js 操作数据库一般使用第三方库。MySQL 推荐使用 mysql2，MongoDB 推荐使用 mongoose。

2）ORM 框架可以简化数据库操作，避免编写 SQL 语句。Prisma 是近年来非常流行的 ORM 框架，语法简洁、类型安全，建议学习。鱼皮当年也用它做过项目。

![](https://pic.yupi.icu/1/image-20251128185831194.png)

3）数据库的完整学习路线可以参考 [MySQL 数据库学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190581420793858) 和 [MongoDB 数据库学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990755151434002433)。



### 学习资源

- [Sequelize 官方文档](https://sequelize.org/)：Sequelize ORM
- [Prisma 官方文档](https://www.prisma.io/)：Prisma ORM
- [Mongoose 官方文档](https://mongoosejs.com/)：Mongoose ODM



## 阶段 5：项目实战（20-30 天，仅供参考）

### 学习目标

通过实际项目巩固所学知识，积累项目经验。



### 学习建议

1）从简单项目开始：先开发一些简单的项目，如 Todo API、博客系统 API、用户管理系统等。

2）逐步增加复杂度：尝试开发更复杂的应用，如电商系统、社交平台、实时聊天系统等。

3）全栈开发：结合前端框架（Vue、React）和 Node.js 后端，开发完整的全栈应用。

4）应用所学技术：在项目中应用 Express/Koa、数据库、身份认证、文件上传等技术。

5）部署上线：完成项目后，可以部署到服务器上（如阿里云、腾讯云），体验完整的项目上线流程。



### 项目推荐

**入门级项目：**

- RESTful API 服务
- 博客系统后端
- 用户管理系统
- 文件上传服务

**进阶级项目：**

- 电商系统后端
- 社交平台 API
- 实时聊天系统（WebSocket）
- 内容管理系统（CMS）

**鱼皮原创项目：**

- ⭐ [AI 热点监控工具](https://www.codefather.cn/course/2026625439052627970)：Node.js 全栈项目，自动发现并推送 AI 领域前沿热点，实战多源数据抓取、OpenRouter 大模型接入、智能内容清洗和相关性分析，还能学会用 MCP 和 Agent Skills 扩展 AI 编程能力
- [极客范 Web 终端](https://www.codefather.cn/course/1966423442205900801)：Vue 3 + Express 全栈项目，从 0 实现 Web 终端组件和命令系统，学习插件化架构设计

**优质开源项目：**

- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)：100k+ stars，Node.js 最佳实践大全
- [Awesome Node.js](https://github.com/sindresorhus/awesome-nodejs)：59k+ stars，Node.js 资源大全

**鱼皮原创项目（适合 Java + 前端全栈）：**

- ⭐ [编程导航原创项目教程](https://www.codefather.cn/post/1797431216467001345)：保姆级项目教程
- [用户中心项目](https://www.codefather.cn/course/1790943469757837313)：适合新手入门
- [API 开放平台](https://www.codefather.cn/course/1790979723916521474)：学习 API 开发



### 学习资源

- [Express 官方示例](https://github.com/expressjs/express/tree/master/examples)：官方提供的路由、中间件、鉴权、文件上传等示例代码，做项目时可以随时参考



## 阶段 6：求职备战（面试前 1 个月突击）

### 学习目标

熟练掌握 Node.js 常见面试题，准备好简历和项目经历，顺利通过面试。



### 学习建议

1）打磨简历和项目：简历上一定要有 1-2 个完整的 Node.js 项目，包括项目介绍、技术栈、实现的功能、技术难点等。

对于第一次写简历的同学，建议使用 [老鱼简历](https://www.laoyujianli.com/) 制作简历，用现成的模板很快就搞定了。

![老鱼简历网站简历模板大全](https://pic.yupi.icu/1/%E8%80%81%E9%B1%BC%E7%AE%80%E5%8E%86%E7%BD%91%E7%AB%99%E7%AE%80%E5%8E%86%E6%A8%A1%E6%9D%BF%E5%A4%A7%E5%85%A8.png)

关于如何写好简历，推荐学习鱼皮的 [保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)，能得到很多提升面试率的技巧。

2）多刷面试题：Node.js 的面试题主要包括 JavaScript 基础、Node.js 核心概念、异步编程、Express/Koa 框架、数据库操作等。建议使用 [面试鸭](https://www.mianshiya.com/) 刷题。

![面试鸭刷题神器热门八股文](https://pic.yupi.icu/1/%E9%9D%A2%E8%AF%95%E9%B8%AD%E5%88%B7%E9%A2%98%E7%A5%9E%E5%99%A8%E7%83%AD%E9%97%A8%E5%85%AB%E8%82%A1%E6%96%87.png)

3）理解 Node.js 的优势：面试时要能够说出 Node.js 的优势（如高并发、JavaScript 全栈、npm 生态）和适用场景（I/O 密集型应用）。

4）面试时可能会要求手写代码，如实现一个简单的 HTTP 服务器、Promise、async/await 等。建议提前准备常见的代码题。

更多求职干货：[编程导航求职干货分享](https://www.codefather.cn/learn?category=76&type=2)



### 经典面试题

**基础概念：**

1. Node.js 是什么？有什么特点？
2. Node.js 的事件循环是怎样的？
3. Node.js 为什么是单线程的？单线程如何处理高并发？
4. Node.js 的非阻塞 I/O 是什么？

**模块和包管理：**

1. CommonJS 和 ES Module 有什么区别？
2. require 和 import 有什么区别？
3. npm、yarn、pnpm 有什么区别？
4. package.json 和 package-lock.json 有什么区别？

**异步编程：**

1. 回调函数、Promise、async/await 有什么区别？
2. 如何避免回调地狱？
3. Promise 的状态有哪些？
4. async/await 的原理是什么？

**Web 开发：**

1. Express 和 Koa 有什么区别？
2. 中间件是什么？如何实现一个中间件？
3. 如何实现身份认证（JWT）？
4. 如何处理跨域（CORS）？

**性能优化：**

1. Node.js 如何做性能优化？
2. 如何避免内存泄漏？
3. 如何处理错误？



### 面试题库

- ⭐ [Node.js 面试题 - 面试鸭](https://www.mianshiya.com/bank/1843955995837042689)
- [Node.js 框架面试题 - 面试鸭](https://www.mianshiya.com/bank/1846179720813404162)
- [Express 框架面试题 - 面试鸭](https://www.mianshiya.com/bank/1846180235148320769)
- [Koa 框架面试题 - 面试鸭](https://www.mianshiya.com/bank/1846179823896813569)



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
- ⭐ [Node.js 官方文档](https://nodejs.org/docs/latest/api/)：最权威的学习资料
- [Node.js 中文文档](https://nodejs.cn/)：中文翻译

### Node.js 专题资源

- [Node.js GitHub](https://github.com/nodejs/node)：Node.js 开源项目
- [awesome-nodejs](https://github.com/sindresorhus/awesome-nodejs)：Node.js 资源大全
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)：Node.js 最佳实践

### 技术博客

- [Node.js 官方博客](https://nodejs.org/en/blog)：Node.js 官方技术博客
- [Netflix TechBlog](https://netflixtechblog.com/)：Netflix 技术实践
- [PayPal Engineering](https://medium.com/paypal-tech)：PayPal 技术博客



## 写在最后

Node.js 是一个轻量级、高性能的后端技术，特别适合快速开发和微服务架构。对于前端开发者来说，学习 Node.js 可以让你成为全栈工程师，大大提升你的竞争力。

学习 Node.js 的关键是理解异步编程和事件驱动模型。虽然这些概念比较抽象，但只要多做实践，多写代码，就能逐渐掌握。

在 AI 时代，Node.js 可以用于 AI 应用的 API 开发、数据处理等，建议多了解一些新技术，比如鱼皮之前分享过的 [Vercel AI 网关技术](https://www.bilibili.com/video/BV14NyrBTEeB/)，就是用 Node.js 来开发 AI 应用的神器。

希望这份学习路线能够帮助大家少走弯路，更高效地掌握 Node.js。加油小伙伴们 💪🏻！

![](https://pic.yupi.icu/1/%E9%B1%BC%E7%9A%AE%E6%84%9F%E8%B0%A2.png)


## 程序员必备资源

1）程序员学习交流圈：[极客教程、实战项目、求职宝典](https://www.codefather.cn)

2）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

3）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

4）AI 知识资源大全：[前沿技术、最新 AI 资讯、提示词大全](https://ai.codefather.cn)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)

6）AI 求职训练营：[1 对 1 规划、企业级项目、简历和面试辅导](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)
