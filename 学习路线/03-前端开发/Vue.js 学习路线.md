# Vue.js 学习路线 | 26年最新零基础到精通一条龙（万人收藏⭐️）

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



Vue.js 求职高频面试题：[开始刷题](https://www.mianshiya.com/bank/1817900864917000193)



## 开篇介绍

Vue.js 是一款渐进式 JavaScript 前端框架，由尤雨溪大大创建。Vue 的核心特点是响应式数据绑定和组件化开发，语法简洁直观，个人认为是最适合上手的前端框架了。

**为什么要学 Vue？**

Vue 是国内最流行的前端框架之一，在国内的招聘需求甚至超过 React。很多中小型公司和创业公司都在使用 Vue，因为 Vue 的学习成本低、开发效率高、中文文档完善。掌握 Vue，能够让你快速找到前端开发的工作。

Vue 3 是当前的主流版本，采用了 Composition API、更好的 TypeScript 支持等新特性。几乎所有新项目都使用 Vue 3，**建议直接学习 Vue 3**。



### 学习前提

学习 Vue 建议先掌握：
1. HTML 和 CSS：网页的基础
2. JavaScript 基础：变量、函数、对象、数组等
3. ES6+ 语法：箭头函数、Promise、async/await、解构等【重点】

如果还不会 JavaScript，可以先查看 [JavaScript 学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990753900055015426)，或者查看 [前端开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190394078011393) 中的 JavaScript 部分。



### 学习路线图

![Vue.js 学习路线思维导图](https://pic.yupi.icu/1/roadmap-2026/mindmap/vuejs-roadmap-4e97c016.png)

### 就业方向

学完 Vue 后，主要从事的是前端相关的岗位，包括：

1. 前端开发工程师：使用 Vue 开发 Web 应用
2. 全栈工程师：Vue 前端 + Node.js/Java 后端
3. 小程序开发工程师：使用 uni-app（基于 Vue）开发小程序
4. 跨平台开发工程师：使用 uni-app 开发 iOS、Android、小程序

AI 应用的交互界面也是 Vue 的用武之地。如果你想从 Vue 出发转 AI 全栈，可以了解一下我们的 [AI 大模型全栈开发训练营](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)，或者直接扫码添加导师微信，免费评估你的转型可行性：

![AI 大模型全栈开发训练营海报](https://pic.yupi.icu/1/%E5%90%8E%E7%AB%AF%E8%BD%ACAI%E8%AE%AD%E7%BB%83%E8%90%A5%E6%B5%B7%E6%8A%A5.jpeg?imageSlim)



## 整体学习建议

1）Vue 3 是 Vue 的未来，几乎所有新项目都使用 Vue 3。不要在 Vue 2 上花时间，直接学习 Vue 3 即可。

2）重点掌握 Composition API：Composition API 是 Vue 3 的核心特性，代码组织更灵活、逻辑复用更简单。虽然 Vue 3 仍然支持 Options API，但 Composition API 是推荐的写法。

3）Vue 的学习要结合项目实践，边学边做。建议每学完一个知识点就动手实现一个小功能，如待办事项、计数器等。

4）官方文档是最好的老师：Vue 的官方文档写得非常好，中文文档质量也很高。遇到问题时，优先查阅官方文档，而不是只靠搜索引擎。当然，现在利用 AI 来帮忙解决也是完全 OK 的。

![](https://pic.yupi.icu/1/4ade6d0ef2664114abc48abf06d0e440.png)

总之，学习阶段不管你用什么工具，尽量不要靠他人的力量，自己解决问题，这样印象才更深刻哦~



## 阶段 1：Vue 3 基础（7-20 天，仅供参考）

### 学习目标

掌握 Vue 3 的基础知识，能够使用 Vue 开发简单的应用。



### 知识点

**Vue 基础概念【必学】：**

- Vue 的特点和优势
- MVVM 模式
- 响应式数据绑定
- 虚拟 DOM

**项目创建【必学】：**

- Vite 脚手架（推荐）
- Vue CLI（传统方式，已进入维护模式，了解即可）
- 项目结构

**模板语法【必学】：**

- 插值语法（{{ }}）
- 指令（v-bind、v-on、v-if、v-for、v-show、v-model）
- 缩写（: 和 @）
- 条件渲染和列表渲染

**计算属性和侦听器【必学】：**

- computed：计算属性
- watch：侦听器
- watchEffect

**生命周期【必学】：**

- Vue 3 的生命周期钩子
- onMounted、onUpdated、onUnmounted 等



### 学习建议

1）Vite 是 Vue 官方推荐的新一代构建工具，启动速度快、热更新快，建议使用 Vite 创建 Vue 项目。

官方文档里其实就有快速上手指南：

![](https://pic.yupi.icu/1/image-20251202193648424.png)

2）v-model 是 Vue 的双向绑定指令，可以方便地实现表单输入的数据绑定。要理解 v-model 的工作原理（本质是 `:value` 和 `@input` 的语法糖）。

下面这张图把 v-model 拆成了两个方向，数据通过 `:value` 显示到输入框里，用户输入时再通过 `@input` 把新值写回数据，两边就始终保持一致了。

![v-model 双向绑定原理：数据通过 :value 同步到输入框，用户输入时通过 @input 写回数据](https://pic.yupi.icu/1/roadmap-2026/vue/vue-01-v-model%E5%8F%8C%E5%90%91%E7%BB%91%E5%AE%9A.png)

3）计算属性（computed）会基于响应式依赖缓存结果，只有依赖发生变化时才会重新计算。侦听器（watch）用于监听数据的变化并执行副作用。

4）学 Vue 的过程中一定要多练习，尝试用 Vue 实现一些简单的功能，如待办事项、计数器、表单验证等。如果不想搭建环境，可以先做一遍官方的互动教程，左边讲解知识点，右边直接写代码，下方马上就能看到运行效果，一共 15 个小节，很快就能过完。

![Vue 官方互动教程页面，左侧讲解声明式渲染和响应式，右侧是可以直接编辑的单文件组件代码和实时预览](https://pic.yupi.icu/1/roadmap-2026/vue/vue-02-%E5%AE%98%E6%96%B9%E4%BA%92%E5%8A%A8%E6%95%99%E7%A8%8B.png)



### 学习资源

- ⭐ [Vue 3 官方文档](https://cn.vuejs.org/)：最权威的学习资料
- ⭐ [尚硅谷 Vue3 入门到实战](https://www.bilibili.com/video/BV1Za4y1r7KE)：Vue 3 + TypeScript 系统教程，讲解细致，适合零基础
- [Vue 官方互动教程](https://cn.vuejs.org/tutorial/)：边学边写代码，适合快速上手



### 面试题库

- [Vue 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900864917000193)



## 阶段 2：组件开发（7-15 天，仅供参考）


组件开发是 Vue.js 的核心思想，通过组件化可以构建可复用、可维护的前端应用。



### 学习目标

掌握 Vue 的组件化开发，能够开发可复用的组件。



### 知识点

**组件基础【必学】：**

- 组件的定义和注册
- 全局组件和局部组件
- 单文件组件（.vue 文件）
- 组件的生命周期

**组件通信【必学，面试重点】：**

- Props：父传子
- Emits：子传父
- Provide/Inject：跨层级传递
- v-model：双向绑定
- Ref：父组件调用子组件方法

**插槽【必学】：**

- 默认插槽
- 具名插槽
- 作用域插槽

**动态组件【建议学】：**

- component :is
- keep-alive：缓存组件



### 学习建议

1）组件化是 Vue 的核心思想，要理解组件的复用性和独立性。一个好的组件应该是高内聚、低耦合的。

2）组件通信是 Vue 开发的重点，也是面试的高频考点。要熟练掌握各种组件通信的方式，并理解各自的适用场景。

我画了一张图帮你梳理常见的通信方式。父子组件之间用 Props 和 Emits，隔了好几层的组件用 Provide / Inject，很多组件都要用到的数据就交给 Pinia 统一管理。

![Vue 组件通信方式：父传子用 Props，子传父用 Emits，跨层级用 Provide / Inject，全局共享用 Pinia](https://pic.yupi.icu/1/roadmap-2026/vue/vue-03-%E7%BB%84%E4%BB%B6%E9%80%9A%E4%BF%A1%E6%96%B9%E5%BC%8F.png)

3）插槽（slot）可以让组件更加灵活，可以在使用组件时自定义部分内容。作用域插槽可以让父组件访问子组件的数据。

![](https://pic.yupi.icu/1/slots.CKcE8XYd.png)

4）这个阶段要多写组件，尝试封装一些常用的组件，比如按钮、输入框、对话框等。



### 学习资源

- [Vue 组件官方文档](https://cn.vuejs.org/guide/essentials/component-basics.html)：官方文档



### 面试题库

- [Vue 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900864917000193)
- [Vue 进阶面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900926871064578)



## 阶段 3：Composition API（7-15 天，仅供参考）

Composition API 是 Vue 3 的核心特性，是推荐的编程方式。



### 学习目标

掌握 Composition API，能够使用 `<script setup>` 语法编写组件。



### 知识点

**响应式 API【必学】：**

- ref：基本类型的响应式
- reactive：对象的响应式
- toRef 和 toRefs
- computed：计算属性
- watch 和 watchEffect：侦听器

**生命周期钩子【必学】：**

- onMounted、onUpdated、onUnmounted 等

**依赖注入【必学】：**

- provide 和 inject

**组合式函数（Composables）【建议学】：**

- 自定义组合式函数
- 逻辑复用

**`<script setup>` 语法【必学】：**

- setup 的使用
- defineProps 和 defineEmits
- defineExpose



### 学习建议

1）ref 和 reactive 是 Vue 3 响应式系统的核心。ref 适合基本类型，reactive 适合对象。在模板中使用 ref 时会自动解包，不需要写 `.value`。

2）Composition API 相比 Options API 的优势是逻辑组织更灵活、逻辑复用更简单、TypeScript 支持更好。建议优先学习 Composition API。

![](https://pic.yupi.icu/1/1*QpBrPVr7sTsIY_ocShru1g.png)

3）`<script setup>` 是 Vue 3.2+ 引入的语法糖，可以让代码更简洁。建议使用 `<script setup>` 编写组件。

4）组合式函数（Composables）是逻辑复用的最佳实践，可以将可复用的逻辑抽取成独立的函数，类似于 React 的自定义 Hooks。



### 学习资源

- ⭐ [Vue 3 Composition API 官方文档](https://cn.vuejs.org/guide/extras/composition-api-faq.html)：官方文档
- [Vue 组合式函数官方文档](https://cn.vuejs.org/guide/reusability/composables.html)：讲解如何把可复用的逻辑抽成组合式函数



### 面试题库

- [Vue 进阶面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900926871064578)
- [Vue3 面试题 - 面试鸭](https://www.mianshiya.com/bank/1817901329041903618)



## 阶段 4：Vue Router（3-7 天，仅供参考）

Vue Router 是 Vue 的官方路由管理器，用于构建单页面应用（SPA）。



### 学习目标

掌握 Vue Router，能够实现页面路由和导航。



### 知识点

**路由基础【必学】：**

- 路由的概念和作用
- 安装和配置 Vue Router
- 路由的定义和注册
- router-link 和 router-view
- 编程式导航（push、replace、go）

**动态路由【必学】：**

- 路由参数（params）
- 查询参数（query）
- 路由传参

**嵌套路由【必学】：**

- 子路由的配置
- 多层嵌套

**路由守卫【必学】：**

- 全局守卫（beforeEach、afterEach）
- 路由独享守卫（beforeEnter）
- 组件内守卫（beforeRouteEnter、beforeRouteUpdate、beforeRouteLeave）

**懒加载【建议学】：**

- 路由懒加载
- 代码分割



### 学习重点

1）Vue Router 是构建 SPA 的必备工具，要理解单页面应用的概念和路由的作用。

2）路由守卫可以实现权限控制、登录验证等功能，是 Vue Router 的重要特性。

3）路由懒加载可以按需加载组件，减少首屏加载时间，提升性能。



### 学习资源

- ⭐ [Vue Router 官方文档](https://router.vuejs.org/zh/)：官方文档



### 面试题库

- [Vue Router 面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900981241827329)



## 阶段 5：Pinia 状态管理（3-7 天，仅供参考）

状态管理用于管理多个组件或页面共享的状态，比如用户信息、购物车、主题设置等。对于小型应用，可以不使用状态管理；对于大型应用，状态管理是必须的。

Pinia 是 Vue 3 推荐的状态管理库，比 Vuex 更简洁、更符合 Composition API 的风格，而且 Pinia 的 API 非常简洁、学习成本很低。所以建议直接学习 Pinia，而不是 Vuex。

一个 Pinia Store 主要由三部分组成，State 存放数据，Getters 根据数据计算出新值，Actions 负责修改数据和发请求。下面这张图展示了多个页面是怎么共用同一个 Store 的。

![Pinia Store 的结构：State 存数据、Getters 做计算、Actions 写方法，首页、购物车、个人中心等页面共用同一个 Store](https://pic.yupi.icu/1/roadmap-2026/vue/vue-04-Pinia-Store%E7%BB%93%E6%9E%84.png)



### 学习目标

掌握 Pinia，能够管理应用的全局状态。



### 知识点

**状态管理基础【必学】：**

- 状态管理的概念和作用
- Pinia 的安装和配置
- Store 的定义

**Store 的使用【必学】：**

- State：状态
- Getters：计算属性
- Actions：方法
- 在组件中使用 Store

**Store 的组合【建议学】：**

- 多个 Store 的使用
- Store 之间的通信



### 学习资源

- ⭐ [Pinia 官方文档](https://pinia.vuejs.org/zh/)：官方文档



### 面试题库

- [Vue 状态管理面试题 - 面试鸭](https://www.mianshiya.com/bank/1817901056433115138)



## 阶段 6：项目实战（30-45 天，仅供参考）

### 学习目标

通过实际项目巩固所学知识，积累项目经验。



### 学习建议

1）从简单项目开始：先开发一些简单的项目，如待办事项、天气查询、音乐播放器等。

2）使用 UI 组件库：推荐使用 Element Plus（桌面端）、Vant（移动端）等 UI 组件库，可以快速搭建界面。

3）完整的技术栈：Vue 3 + Vite + Vue Router + Pinia + Element Plus + Axios

4）前后端分离：结合后端 API（可以使用 Mock 数据或真实 API）开发完整的前后端分离应用，可以通过鱼皮的 [什么是前后端分离视频](https://www.bilibili.com/video/BV1AasqzWEj5) 来快速了解这个概念。

5）部署上线：完成项目后，可以部署到服务器上（如 Vercel、Netlify、阿里云），体验完整的项目上线流程。



### 项目推荐

**入门级项目：**

- 待办事项（TodoList）
- 笔记应用
- 天气查询
- 音乐播放器

**进阶级项目：**

- 后台管理系统
- 电商网站
- 博客系统
- 社交平台

**鱼皮原创项目（Vue 技术栈，强烈推荐）：**

新手入门：

- ⭐ [用户中心项目](https://www.codefather.cn/course/1790943469757837313)：Vue 2 前端 + Java 后端，适合新手入门，系统学习完整的项目开发流程和上线方法
- ⭐ [伙伴匹配系统](https://www.codefather.cn/course/1790950013153095682)：Vue 3 前端 + Java 后端，巩固开发流程，学习移动端 H5 开发
- ⭐ [AI 程序员技术练兵场](https://www.codefather.cn/course/1965699176489484289)：Vue 3 全栈 AI 应用开发，实战 LangChain4j AI 框架、结构化输出、提示词工程

企业级项目：

- ⭐ [智能协同云图库](https://www.codefather.cn/course/1864210260732116994)：Vue 3 企业级智能协同云图库平台，涉及 MySQL 分库分表、Redis + Caffeine 多级缓存、COS 对象存储、Sa-Token 权限控制、WebSocket 实时通讯
- ⭐ [AI 零代码应用生成平台](https://www.codefather.cn/course/1948291549923344386)：Vue 3 微服务全栈项目，实战 LangChain4j AI 智能体、LangGraph4j 工作流、Spring Cloud + Dubbo 微服务架构、多维度系统优化
- ⭐ [智能 BI 项目](https://www.codefather.cn/course/1790980531403927553)：Vue 3 + AI 应用，学习实践 AI 应用开发、RabbitMQ 消息队列、AIGC Prompt 优化
- [AI 答题应用平台](https://www.codefather.cn/course/1790274408835506178)：Vue 3 AI 应用网站开发，学习实战分库分表、分布式锁、缓存、幂等设计、RxJava 响应式编程、SSE 实时推送



### 学习资源

- ⭐ [编程导航原创项目教程](https://www.codefather.cn/post/1797431216467001345)：保姆级项目教程
- [鱼皮的项目教程合集](https://www.codefather.cn/post/1797431216467001345)：所有项目教程
- [黑马程序员 Vue3 小兔鲜电商项目](https://www.bilibili.com/video/BV1Ac411K7EQ)：Vue 3 全家桶电商项目实战，适合学完基础后练手



## 阶段 7：求职备战（面试前 1 个月突击）

### 学习目标

熟练掌握 Vue 常见面试题，准备好简历和项目经历，顺利通过面试。



### 学习建议

1）准备项目：简历上一定要有 1-2 个完整的 Vue 前端项目，包括项目介绍、技术栈、实现的功能、技术难点等。最好能够提供项目的在线演示链接或 GitHub 地址，增加真实性。

2）准备简历：建议使用 [老鱼简历](https://www.laoyujianli.com/) 制作简历，可以省去很多挑模板的时间。

![老鱼简历网站简历模板大全](https://pic.yupi.icu/1/%E8%80%81%E9%B1%BC%E7%AE%80%E5%8E%86%E7%BD%91%E7%AB%99%E7%AE%80%E5%8E%86%E6%A8%A1%E6%9D%BF%E5%A4%A7%E5%85%A8.png)

关于如何写好简历，推荐学习鱼皮的 [保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)。

3）多刷面试题：Vue 的面试题主要包括基础概念、组件通信、响应式原理、Composition API、Vue Router、Pinia 等。建议使用 [面试鸭](https://www.mianshiya.com/) 刷题。

![面试鸭刷题神器前端八股文](https://pic.yupi.icu/1/%E9%9D%A2%E8%AF%95%E9%B8%AD%E5%88%B7%E9%A2%98%E7%A5%9E%E5%99%A8%E5%89%8D%E7%AB%AF%E5%85%AB%E8%82%A1%E6%96%87.png)

4）想要通过面试，不仅要会用 Vue，还要对原理有一定的了解。比如响应式系统的实现原理、虚拟 DOM 的 Diff 算法、Composition API 的优势等。学起来也不难，多刷刷八股文就好了。

5）面试时可能会被问到 Vue 和 React 的区别，要能够说出各自的优势和适用场景。

更多求职干货：[编程导航求职干货分享](https://www.codefather.cn/learn?category=76&type=2)



### 经典面试题

**基础概念：**

1. Vue 有什么特点？
2. MVVM 模式是什么？
3. Vue 的响应式原理是什么？
4. 虚拟 DOM 是什么？有什么作用？

**组件：**

1. Vue 的组件通信方式有哪些？
2. Props 和 Emits 如何使用？
3. 插槽（Slot）是什么？有哪些类型？
4. keep-alive 有什么作用？

**Composition API：**

1. Composition API 和 Options API 有什么区别？
2. ref 和 reactive 有什么区别？
3. computed 和 watch 有什么区别？
4. setup 函数有什么作用？

**Vue Router：**

1. Vue Router 的路由模式有哪些？
2. 路由守卫有哪些？如何使用？
3. 如何实现路由懒加载？

**Pinia：**

1. Pinia 和 Vuex 有什么区别？
2. Pinia 如何使用？



### 面试题库

- ⭐ [Vue 基础面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900864917000193)
- [Vue 进阶面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900926871064578)
- [Vue Router 面试题 - 面试鸭](https://www.mianshiya.com/bank/1817900981241827329)
- [Vue 状态管理面试题 - 面试鸭](https://www.mianshiya.com/bank/1817901056433115138)
- [Vue3 面试题 - 面试鸭](https://www.mianshiya.com/bank/1817901329041903618)
- [Vue 工具和库面试题 - 面试鸭](https://www.mianshiya.com/bank/1818115209181564929)



### 求职资源

- ⭐ [鱼皮的保姆级求职指南](https://www.codefather.cn/course/job)：从简历到面试的完整指南
- ⭐ [鱼皮的保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)：如何写出高质量简历
- [编程导航的求职干货分享](https://www.codefather.cn/learn?category=76&type=2)：求职经验和技巧
- [老鱼简历](https://www.laoyujianli.com/)：写简历工具 + 简历模板大全
- [真实面经大全](https://www.codefather.cn/job/experience)：了解真实的面试流程
- [几百场真实面试视频](https://www.codefather.cn/mockInterview)：观看他人的面试过程
- [1 对 1 模拟面试](https://ai.mianshiya.com/)：AI 模拟面试练习
- [面试题讲解视频](https://space.bilibili.com/3546383483144655)：面试鸭官方题解



## 更多资源

### 知识总结

- ⭐ [编程导航](https://www.codefather.cn/)：学习路线、项目教程、面试题、编程资源一站式平台
- ⭐ [Vue 3 官方文档](https://cn.vuejs.org/)：最权威的学习资料
- [前端开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190394078011393)：完整的前端学习路线

### Vue 专题资源

- [Vue.js 官方博客](https://blog.vuejs.org/)：Vue 官方博客
- [Vue.js GitHub](https://github.com/vuejs/core)：Vue 3 源码
- [awesome-vue](https://github.com/vuejs/awesome-vue)：Vue 资源大全

### 技术博客

- [Vue.js 官方博客](https://blog.vuejs.org/)：Vue.js 官方技术博客
- [京东凹凸实验室](https://aotu.io/)：京东前端技术分享



## 写在最后

学习 Vue 建议直接从 Vue 3 开始，重点掌握 Composition API 和 `<script setup>` 语法。虽然 Vue 2 仍然有很多项目在使用，但 Vue 3 已经是主流，掌握 Vue 3 能让你在求职时更有竞争力。

在 AI 时代，Vue 依然是开发 AI 应用前端界面的主流选择，结合 AI 网关、大模型 API 可以快速构建智能 Web 应用。

希望这份学习路线能够帮助大家少走弯路，更高效地掌握 Vue，找到理想的前端工作。

加油！

![](https://pic.yupi.icu/1/%E5%8A%A0%E6%B2%B9%E8%A1%A8%E6%83%85%E5%8C%85.jpeg)


## 程序员必备资源

1）程序员学习交流圈：[极客教程、实战项目、求职宝典](https://www.codefather.cn)

2）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

3）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

4）AI 知识资源大全：[前沿技术、最新 AI 资讯、提示词大全](https://ai.codefather.cn)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)

6）AI 求职训练营：[1 对 1 规划、企业级项目、简历和面试辅导](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)
