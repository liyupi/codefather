# Next.js 全栈开发学习路线 | 26年最新零基础到精通一条龙（万人收藏⭐️）

> 编程导航学习网站：[学编程、做项目、拿 Offer！](https://www.codefather.cn)
> 
> 企业高频面试题库：[开始刷题，面试遇原题！](https://www.mianshiya.com)
>
> 精选简历模板大全：[1 分钟搞定简历！](https://www.laoyujianli.com)
>
> AI 资源导航网站：[获取最新 AI 黑科技！](https://ai.codefather.cn)
>
> 1 对 1 模拟面试：[随时随地提升面试能力](https://ai.mianshiya.com)



Next.js 求职高频面试题：[开始刷题](https://www.mianshiya.com/bank/1991432252206088193)



## 开篇介绍

Next.js 是由 Vercel 开发的基于 React 的全栈 Web 框架，提供了服务器端渲染（SSR）、静态站点生成（SSG）、API 路由、文件系统路由等开箱即用的功能。Next.js 让你能够使用 React 构建生产级的全栈 Web 应用，而不需要复杂的配置。

Next.js 经过多年的发展，已经成为最流行的 React 框架之一。从 Next.js 13 开始，官方陆续推出了 App Router、React Server Components、Server Actions 等革命性特性，标志着 Next.js 进入了全新的时代。

**为什么要学 Next.js？**

Next.js 是目前最热门的 **全栈框架** 之一，被 Vercel、Netflix、GitHub、Uber 等知名公司使用。Next.js 不仅可以用于开发企业官网、博客、电商网站，还可以开发复杂的 SaaS 平台、管理后台等。而且 Next.js 的就业前景非常好，一线城市的 Next.js 工程师平均薪资在 20-40K，资深全栈工程师可以达到 40-80K+。

![](https://pic.yupi.icu/1/image-20251202142216878.png)

Next.js 的核心特性包括：服务器端渲染（SSR）提升首屏加载速度和 SEO、静态站点生成（SSG）生成静态页面、增量静态再生（ISR）、App Router 和 React Server Components 实现零 JS 传输、API Routes 开发后端接口、自动代码分割和优化等。Next.js 的 App Router 是全新的路由系统，支持 React 19 的 Server Components、Server Actions 等新特性，代表了 React 全栈开发的未来方向。

在 AI 时代，Next.js 结合 AI 技术可以快速开发智能 Web 应用。Vercel 推出了 AI SDK 和 AI 网关，可以方便地在 Next.js 中集成大语言模型。

💡 鱼皮专门 [出视频介绍过 AI 网关技术](https://www.bilibili.com/video/BV14NyrBTEeB/)，建议大家了解一下。

鱼皮的 [编程导航](https://www.codefather.cn/) 和 [面试鸭刷题网站](https://www.mianshiya.com/) 都是用 Next.js 开发的哦~



### 学习前提

学习 Next.js 建议先掌握：
1. React 基础：熟练使用 React、Hooks、组件等【必学】
2. JavaScript/TypeScript：熟练使用 ES6+ 语法【必学】
3. HTML/CSS：理解网页基础【建议】

关于 React 的详细学习，可以查看 [React 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990754184068116481)



### 学习路线图

![Next.js 全栈开发学习路线思维导图](https://pic.yupi.icu/1/roadmap-2026/mindmap/nextjs-fullstack-development-roadmap-18ed6075.png)

### 就业方向

学完 Next.js 后，可以从事以下岗位：

1. 全栈工程师：使用 Next.js 开发前后端应用
2. 前端工程师：使用 Next.js 开发高性能前端应用
3. React 工程师：精通 React 和 Next.js 的前端工程师
4. Web 开发工程师：开发各类 Web 应用



## 整体学习建议

1）Next.js 是基于 React 的框架，一定要先熟练掌握 React 的基础知识（组件、Hooks、状态管理等），再学习 Next.js。

2）Next.js 发展很快，建议优先学习最新版本。尤其是 App Router 和 React Server Components，这是 Next.js 的未来方向。

3）服务器端渲染（SSR）和静态站点生成（SSG）是 Next.js 的核心特性，要理解它们的原理和使用场景。

4）Next.js 有两套路由系统。Pages Router 是旧版，App Router 是新版（Next.js 13+）。建议优先学习 App Router。

5）学习 Next.js 时可以用 AI 工具辅助开发，可以到 [AI 资源大全网站](https://ai.codefather.cn/) 中找找合适的工具。



## 阶段 1：Next.js 基础（10-20 天，仅供参考）

### 学习目标

理解 Next.js 的核心概念，掌握 Next.js 项目的创建和基本使用。



### 知识点

**Next.js 简介【必学】：**

- Next.js 的特点和优势
- Next.js 和 React 的关系
- SSR、SSG、ISR 的概念

**项目创建【必学】：**

- create-next-app 脚手架
- 项目结构
- 配置文件（next.config.js）

**路由系统【必学】：**

- 文件系统路由
- 动态路由
- 路由导航（Link 组件）
- 嵌套路由

**页面和布局【必学】：**

- 页面组件
- 布局组件（Layout）
- 模板（Template）
- 加载和错误处理



### 学习重点

1）Next.js 的路由是基于文件系统的，在 app 目录下创建文件夹和文件即可自动生成路由。这比传统的路由配置更简单直观。

2）新版 Next.js 默认使用 App Router（在 app 目录下），这是推荐的路由系统。Pages Router（在 pages 目录下）仍然支持但不推荐新项目使用。

3）Layout 是 Next.js 的重要概念，可以为多个页面共享布局（如导航栏、侧边栏）。Layout 会在页面切换时保持状态，不会重新渲染。

4）入门阶段强烈推荐跟着官方的 Learn 课程做一遍。整个课程围绕一个全栈仪表盘项目展开，从创建项目、样式、布局、数据库、数据获取一直讲到 Server Actions、登录鉴权和 SEO 元数据，学完就能把本路线前几个阶段的知识点串起来。

![Next.js 官方 Learn 课程的章节目录，从项目创建、布局路由、数据获取、流式渲染一直讲到 Server Actions、登录鉴权和元数据](https://pic.yupi.icu/1/roadmap-2026/nextjs/nextjs-01-%E5%AE%98%E6%96%B9Learn%E8%AF%BE%E7%A8%8B%E7%9B%AE%E5%BD%95.png)



### 学习资源

- ⭐ [Next.js 官方文档](https://nextjs.org/docs)：最权威的学习资料
- ⭐ [Next.js 官方教程](https://nextjs.org/learn)：官方 Learn 课程
- [小满 zs 的 Next.js 全栈教程](https://www.bilibili.com/video/BV1P9CxBsEUA)：基于 Next.js 16 的中文视频课，还结合了 AI 和 SEO 实战



## 阶段 2：App Router 和 React Server Components（5-15 天，仅供参考）

### 学习目标

App Router 是 Next.js 13+ 的新路由系统，结合 React Server Components 可以实现更高效的服务端渲染，一定要深入理解。



### 知识点

**App Router【必学，核心重点】：**

- App Router 和 Pages Router 的区别
- app 目录结构
- 路由组（Route Groups）
- 并行路由（Parallel Routes）【建议学】
- 拦截路由（Intercepting Routes）【建议学】

**React Server Components【必学，核心重点】：**

- Server Components 和 Client Components
- "use client" 指令
- Server Components 的优势
- 何时使用 Server Components 和 Client Components

**Server Actions【必学】：**

- Server Actions 的定义和使用
- "use server" 指令
- 表单处理
- 数据变更

**流式渲染【建议学】：**

- Streaming
- Suspense
- loading.js



### 学习建议

1）App Router 是 Next.js 13+ 的新路由系统，支持 React 19 的 Server Components。Server Components 在服务器上渲染，可以直接访问数据库，不会增加客户端 JS 体积。

2）一定要理解 Server Components 和 Client Components 的区别！Server Components 默认在服务器渲染，Client Components 使用 "use client" 标记，在客户端渲染。大部分组件应该是 Server Components。

你可以把一个页面想象成由两类组件拼起来的。下面这张图里，导航栏、文章列表这些只负责展示的部分放在服务端渲染，点赞、搜索这类需要交互的部分才交给客户端组件。

![Server Components 和 Client Components 的分工：服务端组件直连数据库渲染导航栏、文章列表、页脚，客户端组件用 use client 标记，负责点赞按钮、搜索框等交互，最终拼成完整页面](https://pic.yupi.icu/1/roadmap-2026/nextjs/nextjs-02-%E6%9C%8D%E5%8A%A1%E7%AB%AF%E5%92%8C%E5%AE%A2%E6%88%B7%E7%AB%AF%E7%BB%84%E4%BB%B6.png)

3）Server Actions 是 React 19 的新特性，可以在服务器上执行函数（如表单提交、数据变更），无需编写 API 路由。Server Actions 大大简化了全栈开发。

4）框架版本更新迭代较快，建议仔细阅读官方文档来学习。React Server Components 就曾经曝出过可以远程执行代码的高危漏洞，鱼皮的服务器也因此中招，还专门出了一期 [React/Next.js 漏洞入侵复盘视频](https://www.bilibili.com/video/BV1xQ2WBZEgs)。所以线上项目一定要关注安全公告，及时升级 Next.js 版本。



### 学习资源

- ⭐ [Next.js App Router 官方文档](https://nextjs.org/docs/app)：官方文档
- [技术爬爬虾 Next.js 与 RSC 入门基础](https://www.bilibili.com/video/BV1Bw21BrEig)：10 分钟讲清楚 Server Components 为什么能在服务器上执行



## 阶段 3：数据获取和缓存（5-15 天，仅供参考）


数据获取和缓存是 Next.js 的核心功能，支持多种数据获取方式和智能缓存策略，优化应用性能。



### 学习目标

掌握 Next.js 的数据获取方法，理解缓存机制。



### 知识点

**数据获取【必学】：**

- Server Components 中的数据获取
- fetch() API
- 数据库查询（Prisma、Drizzle）【建议学】

**渲染策略【必学】：**

- 静态渲染（Static Rendering）
- 动态渲染（Dynamic Rendering）
- 增量静态再生（ISR）【建议学】

**缓存【必学】：**

- Request Memoization
- Data Cache
- Full Route Cache
- Router Cache
- revalidate 和 revalidatePath



### 学习建议

1）在 App Router 中，Server Components 可以直接在组件中使用 async/await 获取数据，不需要 useEffect 或 useState。这大大简化了数据获取的代码。

2）Next.js 有强大的缓存机制，可以自动缓存数据和渲染结果。要理解不同的缓存层级和如何控制缓存。

3）静态渲染在构建时生成页面，动态渲染在请求时生成页面。要根据页面特性选择合适的渲染策略。

下面这张图对比了三种常见的渲染方式。CSR 把页面交给浏览器自己拼装，SSR 在每次请求时由服务器现做一份，SSG 则在构建时提前印好，用户来了直接拿走，所以速度最快。

![CSR、SSR、SSG 三种渲染方式对比：CSR 由浏览器拼装页面，SSR 每次请求时在服务器生成，SSG 在构建时提前生成静态页面](https://pic.yupi.icu/1/roadmap-2026/nextjs/nextjs-03-%E4%B8%89%E7%A7%8D%E6%B8%B2%E6%9F%93%E6%96%B9%E5%BC%8F%E5%AF%B9%E6%AF%94.png)



### 学习资源

- [Next.js 数据获取文档](https://nextjs.org/docs/app/building-your-application/data-fetching)：官方文档



## 阶段 4：API 路由和后端开发（7-20 天，仅供参考）

Next.js 的 API 路由可以让你在同一个项目中开发前端和后端，实现真正的全栈开发。API 路由在 `app/api` 目录下，使用 `route.ts` 文件定义。

![](https://pic.yupi.icu/1/route-special-file.png)



### 学习目标

掌握 Next.js 的 API 路由，能够开发后端接口。



### 知识点

**Route Handlers【必学】：**

- API 路由的定义（route.ts）
- GET、POST、PUT、DELETE 方法
- 请求和响应处理
- 路由段配置

**数据库集成【建议学】：**

- Prisma ORM
- MongoDB
- PostgreSQL

**认证和鉴权【建议学】：**

- NextAuth.js（Auth.js）、Better Auth
- JWT
- Session 管理

**文件上传【建议学】：**

- 文件上传处理
- 图片优化



### 学习建议

1）Prisma 是目前最流行的 TypeScript ORM，和 Next.js 配合非常好。建议学习用 Prisma 操作数据库。

2）NextAuth.js 是 Next.js 生态的认证库，支持多种认证方式（OAuth、邮箱密码、Magic Link 等），非常方便。NextAuth.js 的团队后来并入了 Better Auth，新项目也可以直接选择 Better Auth。



### 学习资源

- [Next.js Route Handlers 文档](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)：官方文档
- [Prisma 官方文档](https://www.prisma.io/docs)：ORM 文档
- [Auth.js 文档](https://authjs.dev/)：NextAuth.js 的新版文档，官方 Learn 课程也用它实现登录
- [Better Auth 文档](https://www.better-auth.com/docs)：TypeScript 认证库，适合新项目



## 阶段 5：优化和部署（5-15 天，仅供参考）

### 学习目标

掌握 Next.js 的性能优化和部署方法，让应用更快更稳定。



### 知识点

**性能优化【必学】：**

- 图片优化（next/image）
- 字体优化（next/font）
- 代码分割
- 懒加载

**SEO 优化【必学】：**

- Metadata API
- 生成 sitemap
- robots.txt

**部署【必学】：**

- Vercel 部署（一键部署）
- 自托管部署（Node.js、Docker）【建议学】
- 静态导出【建议学】



### 学习建议

1）Vercel 是 Next.js 的官方部署平台，部署非常简单，而且免费。对于个人项目和小型项目，推荐使用 Vercel 部署。可以跟着鱼皮的 [免费上线个人网站视频](https://www.bilibili.com/video/BV1TV4y1j76t/) 学习如何使用 Vercel 部署项目。

2）next/image 组件可以自动优化图片（懒加载、响应式、格式转换），大大提升性能。要使用 next/image 替代原生 img 标签。

3）Metadata API 可以方便地设置页面的 meta 标签，提升 SEO。每个页面都应该设置合适的 metadata。



### 学习资源

- [Next.js 部署文档](https://nextjs.org/docs/app/building-your-application/deploying)：官方文档
- [Vercel 官网](https://vercel.com/)：部署平台



## 阶段 6：项目实战（30-60 天，仅供参考）

### 学习目标

通过实际项目巩固所学知识，积累 Next.js 项目经验。



### 学习建议

1）从简单项目开始：如个人博客、企业官网等，熟悉 Next.js 的完整开发流程。

2）开发全栈项目：使用 Next.js 的 API 路由开发后端，使用 Server Components 开发前端，体验真正的全栈开发。

3）利用 Next.js 特性：在项目中应用 SSR、SSG、ISR 等特性，理解不同渲染策略的适用场景。

4）部署上线：完成项目后，部署到 Vercel 或其他平台，让你的项目真正可访问。



### 项目推荐

**入门级项目：**

- 个人博客（支持 Markdown）
- 企业官网
- 作品集网站
- 待办事项应用

**鱼皮原创项目（Next.js 技术栈，强烈推荐）：**

- ⭐ [智能面试刷题平台](https://www.codefather.cn/course/1826803928691945473)：真实企业级项目，React + Next.js 服务端渲染网站开发，学习 SSR、SSG、App Router、Server Components、Redis 多级缓存、Elasticsearch 搜索、Redisson 高级数据结构、Druid 并发、HotKey 探测、Sa-Token 权限控制、Nacos 动态配置、Sentinel 流控、反爬虫设计等，全面掌握 Next.js 全栈开发和系统优化
- ⭐ [GitHub 文档翻译平台](https://www.codefather.cn/course/2014303010343092226)：以 AI 编程为核心的 Next.js 全栈 SaaS 项目，让 AI 自动翻译 GitHub 仓库的文档并创建 PR，实战 GitHub App 开发、OAuth 授权、Webhook、OpenRouter 接入多种大模型、Prisma ORM、shadcn/ui 组件库和 Vercel 部署

**进阶级项目：**

- 全栈电商网站
- SaaS 平台
- 社交媒体应用
- 在线教育平台

**官方示例：**

- [Next.js 示例](https://github.com/vercel/next.js/tree/canary/examples)：官方示例项目



### 学习资源

- ⭐ [智能面试刷题平台](https://www.codefather.cn/course/1826803928691945473)：鱼皮原创，Next.js 企业级全栈项目
- [Next.js 示例项目](https://github.com/vercel/next.js/tree/canary/examples)：官方示例



## 阶段 7：求职备战

### 学习目标

熟练掌握 Next.js 常见面试题，准备好简历和项目经历，顺利通过面试。



### 学习建议

1）准备项目：简历上一定要有 Next.js 全栈项目，对前端求职非常加分！强烈推荐学习鱼皮的 [智能面试刷题平台](https://www.codefather.cn/course/1826803928691945473)，这是真实的企业级 Next.js 项目，涵盖了 SSR、App Router、Server Components 等核心特性，而且鱼皮提供了现成的简历写法，可以直接写到简历上。

2）准备简历：建议使用鱼皮团队开发的 [老鱼简历](https://www.laoyujianli.com/) 制作简历，有大量专业简历模板。关于如何写好简历，推荐学习鱼皮的 [保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)。

![老鱼简历网站简历模板大全](https://pic.yupi.icu/1/%E8%80%81%E9%B1%BC%E7%AE%80%E5%8E%86%E7%BD%91%E7%AB%99%E7%AE%80%E5%8E%86%E6%A8%A1%E6%9D%BF%E5%A4%A7%E5%85%A8.png)

3）多刷面试题：Next.js 的面试题主要包括 SSR、SSG、App Router、Server Components 等，建议使用 [面试鸭](https://www.mianshiya.com/) 刷题。

![面试鸭刷题神器前端八股文](https://pic.yupi.icu/1/%E9%9D%A2%E8%AF%95%E9%B8%AD%E5%88%B7%E9%A2%98%E7%A5%9E%E5%99%A8%E5%89%8D%E7%AB%AF%E5%85%AB%E8%82%A1%E6%96%87.png)

4）准备项目经历：面试时一定会问项目经历，要能够清楚地介绍为什么使用 Next.js、使用了哪些特性、如何优化性能等。

更多求职干货：[编程导航求职干货分享](https://www.codefather.cn/learn?category=76&type=2)



### 经典面试题

**基础概念：**

1. Next.js 是什么？有什么特点？
2. Next.js 和 React 有什么区别？
3. 什么是 SSR？什么是 SSG？
4. App Router 和 Pages Router 有什么区别？

**Server Components：**

1. 什么是 React Server Components？
2. Server Components 和 Client Components 有什么区别？
3. 什么时候使用 Server Components？什么时候使用 Client Components？
4. "use client" 和 "use server" 有什么作用？

**数据获取：**

1. Next.js 如何获取数据？
2. 什么是 ISR（增量静态再生）？
3. Next.js 的缓存机制是怎样的？
4. 如何在 Server Components 中获取数据？

**其他：**

1. Next.js 如何优化性能？
2. Next.js 如何部署？
3. Next.js 的图片优化是如何实现的？



### 面试题库

- ⭐ [Next.js 面试题 - 面试鸭](https://www.mianshiya.com/bank/1991432252206088193)
- [React 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900465338241026)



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
- [React 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990754184068116481)：完整的 React 学习路线
- [前端开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190394078011393)：完整的前端学习路线
- [TypeScript 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990753941477961730)：TypeScript 必学
- [Vue.js 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990754217060511746)：对比学习 Vue

### Next.js 资源

- [Next.js 官网](https://nextjs.org/)：官方网站
- [Next.js GitHub](https://github.com/vercel/next.js)：源码
- [Vercel](https://vercel.com/)：部署平台

### 技术博客

- [Vercel 博客](https://vercel.com/blog)：Next.js 官方技术博客
- [Next.js 官方博客](https://nextjs.org/blog)：Next.js 最新动态
- [Airbnb Tech Blog](https://medium.com/airbnb-engineering)：Airbnb 全栈实践
- [Stripe Engineering](https://stripe.com/blog/engineering)：Stripe 工程技术



## 写在最后

Next.js 是目前最热门的 React 全栈框架，让你能够使用 React 开发生产级的全栈 Web 应用。

学习 Next.js 要先打好 React 基础，理解 React 的组件、Hooks、状态管理等核心概念。然后学习 Next.js 的特性，特别是 App Router 和 Server Components。多做项目实践，体验 Next.js 的全栈开发流程。

在 AI 时代，Next.js 结合 Vercel AI SDK 可以快速开发 AI 应用。掌握 Next.js + AI，将增加你求职的竞争力。

希望这份学习路线能够帮助大家少走弯路，更高效地掌握 Next.js 全栈开发。

加油小伙伴们 💪🏻！

![](https://pic.yupi.icu/1/xiongmaotouthumb.jpeg)



## 程序员必备资源

1）程序员学习交流圈：[极客教程、实战项目、求职宝典](https://www.codefather.cn)

2）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

3）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

4）AI 知识资源大全：[前沿技术、最新 AI 资讯、提示词大全](https://ai.codefather.cn)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)
