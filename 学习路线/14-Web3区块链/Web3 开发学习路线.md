# Web3 开发学习路线 | 26年最新零基础到精通一条龙（万人收藏⭐️）

> 编程导航学习网站：[学编程、做项目、拿 Offer！](https://www.codefather.cn)
> 
> 企业高频面试题库：[开始刷题，面试遇原题！](https://www.mianshiya.com)
>
> 精选简历模板大全：[1 分钟搞定简历！](https://www.laoyujianli.com)
>
> AI 资源导航网站：[获取最新 AI 黑科技！](https://ai.codefather.cn)
>
> 1 对 1 模拟面试：[随时随地提升面试能力](https://ai.mianshiya.com)



Web3 开发求职高频面试题：[开始刷题](https://www.mianshiya.com/bank/1991434903517921282)



## 开篇介绍

Web3 是基于区块链技术构建的去中心化网络，核心理念是将数据和资产的所有权还给用户。从 DeFi 到 NFT、从 DAO 到 GameFi，Web3 正在重塑互联网格局。

我画了一张图来对比 Web2 和 Web3 的核心区别，大家可以直观地感受一下去中心化的魅力。

![Web2 和 Web3 核心区别的对比图，左侧展示中心化服务器控制数据，右侧展示去中心化网络和用户掌握资产。](https://pic.yupi.icu/1/roadmap-2026/web3-dev/web3-dev-01-Web2%E5%92%8CWeb3%E7%9A%84%E6%A0%B8%E5%BF%83%E5%8C%BA%E5%88%AB%E5%AF%B9%E6%AF%94.png)

**为什么要学 Web3 开发？**

Web3 是当前最具创新性的技术方向之一。掌握 Web3 开发，不仅能让你参与 “区块链革命”，还能获得可观的薪资回报。一线城市的 Web3 工程师平均薪资在 30-60K。而且 Web3 开发工程师的需求量持续增长，职业发展空间广阔。

![](https://pic.yupi.icu/1/image-20251202192055339.png)

不过鱼皮友情提示：Web3 领域存在钓鱼网站、私钥泄露等安全风险，开发者要特别注重安全，保护用户的私钥和资产。而且很多公司可能会通过高薪来钓鱼，甚至通过让你拉取个开源代码来盗取你的加密货币，谨防受骗！

本篇学习路线侧重于 Web3 前端开发，包括使用 ethers.js/web3.js 与区块链交互、集成钱包（MetaMask）、处理交易、连接 IPFS 等。关于智能合约开发的详细学习，可以查看 [智能合约开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990756156976443394)



### 学习前提

学习 Web3 开发建议先掌握：
1. 前端开发基础：熟练使用 HTML、CSS、JavaScript【必学】
2. React 或 Vue：熟练使用现代前端框架【建议】
3. 区块链基础：理解区块链和以太坊的基本概念【建议】

关于区块链开发的详细学习，可以查看 [区块链开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990756125376557057)



### 学习路线图

![Web3 开发学习路线思维导图](https://pic.yupi.icu/1/roadmap-2026/mindmap/web3-development-roadmap-b012c4ff.png)

### 就业方向

学完 Web3 开发后，可以从事以下岗位：

1. Web3 前端工程师：开发 DApp 前端
2. Web3 全栈工程师：开发 DApp 前后端
3. 区块链开发工程师：开发区块链应用
4. DApp 开发工程师：开发去中心化应用



## 整体学习建议

1）Web3 前端开发是前端开发的延伸，**一定要先掌握前端基础**（HTML、CSS、JavaScript、React/Vue），再学习 Web3 特性。关于

前端开发的详细学习，可以查看 [前端开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1789190394078011393)。

2）ethers.js 是和以太坊交互的 JavaScript 库，是 Web3 前端开发的核心。**要熟练掌握 ethers.js 的使用。**

3）Web3 开发要理解区块链的基本概念，如账户、交易、Gas、智能合约等。不需要深入研究区块链原理，但要理解基本概念。

4）记住，永远不要在主网上测试！可以使用 Sepolia 等测试网络来开发和测试，避免资产损失。测试网的 ETH 可以通过水龙头免费领取。



## 阶段 1：Web3 基础（7-15 天，仅供参考）

### 学习目标

理解 Web3 的核心概念，掌握基本的区块链知识。



### 知识点

**Web3 基础概念【必学】：**

- Web3 的定义和特点
- Web3 和 Web2 的区别
- 去中心化应用（DApp）
- 区块链、钱包、Gas

**以太坊基础【必学】：**

- 以太坊账户
- 交易和区块
- 智能合约【简单了解】

**开发工具【必学】：**

- MetaMask 钱包
- Etherscan 区块链浏览器
- 测试网络（Sepolia）



### 学习建议

1）Web3 的核心是去中心化，用户拥有自己的数据和资产，理解 Web3 和 Web2 的本质区别非常重要。

![](https://pic.yupi.icu/1/67cafd5352963054f086f569_blogblog.png)

2）MetaMask 是最流行的以太坊钱包，是 DApp 的必备工具。要熟练使用 MetaMask，理解账户、私钥、交易等概念。

![](https://pic.yupi.icu/1/mm-mobile-hero.png)

3）Etherscan 是以太坊的区块链浏览器，可以查看交易、区块、合约等信息。要学会使用 Etherscan 查询链上数据。



### 学习资源

- ⭐ [Web3 开发学习路线全指南](https://learnblockchain.cn/article/10152)：登链社区整理的详细指南
- [Web3 揭秘](https://cloud.tencent.com/developer/article/2586327)：适合新手入门的文章
- [Web3 入门计划](https://polebug.github.io/2025/07/05/web3_2025/)：系统化的学习步骤



## 阶段 2：ethers.js / web3.js（15-25 天，仅供参考）


ethers.js 和 web3.js 是跟以太坊交互的 JavaScript 库，是开发 Web3 前端应用的核心工具。



### 学习目标

掌握 ethers.js，能够使用 JavaScript 和区块链交互。



### 知识点

**ethers.js 基础【必学，推荐】：**

- Provider（连接以太坊网络）
- Signer（签名交易）
- Contract（合约交互）
- 读取区块链数据

**web3.js【建议学】：**

- web3.js 的使用
- ethers.js 和 web3.js 的对比

**合约交互【必学】：**

- 调用合约的只读函数
- 调用合约的写函数（发送交易）
- 监听合约事件
- ABI 和合约地址



### 学习重点

1）ethers.js 和 web3.js 是两大以太坊 JavaScript 库。ethers.js 更轻量、更现代、API 更友好，建议优先学习 ethers.js。web3.js 是老牌库，功能更全面。

2）Provider 用于连接以太坊网络，Signer 用于签名交易。要理解 Provider 和 Signer 的区别和使用场景。

![Provider 和 Signer 职责对比图，左侧 Provider 负责连接网络和读取数据，右侧 Signer 负责签名交易和改变状态。](https://pic.yupi.icu/1/roadmap-2026/web3-dev/web3-dev-02-Provider%E5%92%8CSigner%E7%9A%84.png)

3）ABI（Application Binary Interface）是合约的接口定义，前端通过 ABI 和合约交互。要理解 ABI 的作用。

![](https://pic.yupi.icu/1/image-20251202192634040.png)



### 学习资源

- ⭐ [ethers.js 官方文档](https://docs.ethers.org/)：最权威的学习资料
- [WTF Ethers 教程](https://github.com/WTFAcademy/WTF-Ethers)：WTF Academy 开源的 ethers.js 中文教程，每一讲都配有可运行的代码



## 阶段 3：钱包集成和 DApp 开发（15-25 天，仅供参考）

### 学习目标

钱包集成是 DApp 开发的第一步，要学会连接 MetaMask、获取账户、签名交易等。

本阶段的目标是掌握钱包集成，能够开发完整的 DApp 前端。



### 知识点

**钱包集成【必学】：**

- MetaMask 连接
- 账户授权
- 网络切换
- 交易签名

**DApp 前端开发【必学】：**

- React / Vue + ethers.js
- 合约状态展示
- 交易发送
- 事件监听

**IPFS【建议学】：**

- 去中心化存储
- 上传和获取文件
- IPFS 网关

**Web3 UI 库【建议学】：**

- RainbowKit（钱包连接）
- wagmi（React Hooks）
- web3-react



### 学习建议

1）DApp 的前端开发和传统 Web 开发类似，主要区别是需要和区块链交互。可以使用 React 或 Vue，结合 ethers.js 开发 DApp。

下面这张图展示了 DApp 前端是如何通过 ethers.js 和钱包跟区块链网络打交道的。

![DApp 前端架构图，展示了前端页面通过 ethers.js 调用钱包授权，最终连接到区块链网络的流程。](https://pic.yupi.icu/1/roadmap-2026/web3-dev/web3-dev-03-DApp%E5%89%8D%E7%AB%AF%E6%9E%B6%E6%9E%84%E4%B8%8E%E4%BA%A4%E4%BA%92%E6%B5%81%E7%A8%8B.png)

2）IPFS 是去中心化存储方案，可以用于存储 DApp 的前端文件、NFT 的元数据等。理解 IPFS 的基本原理和使用方法。

![](https://pic.yupi.icu/1/image-20251202192758432.png)

3）几个非常重要的安全提醒：

   - 永远不要在前端代码中暴露私钥
   - 验证用户签名的交易参数，防止钓鱼攻击
   - 提供清晰的交易确认界面，让用户知道在签什么
   - 检测和警告用户钓鱼网站
   - 使用 HTTPS 保护网站安全



### 学习资源

- [如何使用 ethers.js 连接 MetaMask](https://learnblockchain.cn/article/11752)：详细教程



## 阶段 4：项目实战（20-40 天，仅供参考）

### 学习目标

通过实际项目巩固所学知识，积累 Web3 项目经验。



### 学习建议

1）从简单 DApp 开始：如展示账户余额、发送交易等，熟悉 Web3 开发流程。

2）开发完整 DApp：开发一个完整的 DApp（如 NFT 市场、去中心化投票、简单的 DeFi 应用），体验前后端开发。

3）部署 DApp：将 DApp 部署到 IPFS 或 Vercel，让用户可以访问。

4）关注用户体验：Web3 DApp 的用户体验相比 Web2 应用较差（如需要连接钱包、确认交易、等待区块确认等），要尽可能优化用户体验。



### 项目推荐

**入门级项目：**

- 简单的代币转账 DApp
- NFT 展示页面
- 去中心化投票
- 区块链浏览器（简化版）

**进阶级项目：**

- NFT 市场（Mint、交易）
- 去中心化交易所前端
- DeFi 借贷协议前端
- DAO 治理界面

**优质开源项目：**

- ⭐ [Full Blockchain Solidity Course](https://github.com/smartcontractkit/full-blockchain-solidity-course-js)：32k+ stars，Web3 完整课程
- [Awesome Web3](https://github.com/ahmet/awesome-web3)：Web3 开发资源大全
- [Web3 DApp Examples](https://github.com/topics/web3)：Web3 DApp 项目专题



### 学习资源

- [以太坊 DApp 开发视频教程](https://www.bilibili.com/video/BV14A411178x)
- [Web3 开发者生态指南](https://zhuanlan.zhihu.com/p/1924997208173970696)：新手脱颖而出



## 求职备战

### 学习建议

1）准备项目：简历上一定要有 Web3 DApp 项目，最好能提供可访问的链接（部署到 IPFS 或 Vercel）。面试时要能够演示你的 DApp，介绍技术实现、用户体验优化和安全措施。

2）准备简历：建议使用 [老鱼简历](https://www.laoyujianli.com/) 制作简历，有很多现成的模板直接拿来套~

![](https://pic.yupi.icu/1/%E8%80%81%E9%B1%BC%E7%AE%80%E5%8E%86%E7%BD%91%E7%AB%99%E7%AE%80%E5%8E%86%E6%A8%A1%E6%9D%BF%E5%A4%A7%E5%85%A8.png)

关于如何写好简历，推荐学习鱼皮的 [保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)。

3）多刷面试题：Web3 的面试题主要包括 Web3 概念、ethers.js 使用、钱包集成、安全注意事项等。建议使用 [面试鸭](https://www.mianshiya.com/) 刷题。

![面试鸭刷题神器热门八股文](https://pic.yupi.icu/1/%E9%9D%A2%E8%AF%95%E9%B8%AD%E5%88%B7%E9%A2%98%E7%A5%9E%E5%99%A8%E7%83%AD%E9%97%A8%E5%85%AB%E8%82%A1%E6%96%87.png)

4）安全是 Web3 的要点，面试时一定要展现出你的安全意识，能够说出 Web3 开发中的常见安全问题和防范措施。

更多求职干货：[编程导航求职干货分享](https://www.codefather.cn/learn?category=76&type=2)



### 经典面试题

1. 什么是 Web3？和 Web2 有什么区别？
2. 什么是 DApp？有什么特点？
3. ethers.js 和 web3.js 有什么区别？
4. 如何连接 MetaMask？
5. 如何调用智能合约？
6. Web3 开发有哪些安全注意事项？



### 求职资源

- ⭐ [鱼皮的保姆级求职指南](https://www.codefather.cn/course/job)
- ⭐ [鱼皮的保姆级写简历指南](https://www.codefather.cn/course/1802644557818343425)
- [编程导航的求职干货分享](https://www.codefather.cn/learn?category=76&type=2)
- [老鱼简历](https://www.laoyujianli.com/)
- [真实面经大全](https://www.codefather.cn/job/experience)
- [几百场真实面试视频](https://www.codefather.cn/mockInterview)
- [1 对 1 模拟面试](https://ai.mianshiya.com/)
- [面试题讲解视频](https://space.bilibili.com/3546383483144655)



## 其他资源

### 知识总结

- ⭐ [编程导航](https://www.codefather.cn/)：学习路线、项目教程、面试题、编程资源一站式平台
- [区块链开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990756125376557057)：完整的区块链路线
- [智能合约开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990756156976443394)：完整的智能合约路线

### Web3 资源

- [ethers.js 官网](https://ethers.org/)：ethers.js 官方网站
- [web3.js 官网](https://web3js.readthedocs.io/)：web3.js 官方文档
- [登链社区](https://learnblockchain.cn/)：中文区块链社区

### 技术博客

- [Ethereum Foundation Blog](https://blog.ethereum.org/)：以太坊 Web3 技术
- [ConsenSys Blog](https://consensys.io/blog)：Web3 开发实践
- [IPFS Blog](https://blog.ipfs.tech/)：去中心化存储
- [Polygon Blog](https://polygon.technology/blog)：Web3 基础设施



## 尾声

Web3 是下一代互联网的愿景，代表了去中心化、用户主权的未来。Web3 开发让前端工程师也能参加区块链革命，开发去中心化应用。

学习 Web3 开发要先打好前端基础，然后学习 ethers.js、钱包集成、智能合约交互等 Web3 特性。多做实战项目，开发 DApp，积累 Web3 开发经验。

再次提醒，Web3 领域的安全风险不容忽视，要保护用户私钥、验证交易参数、防范钓鱼攻击。安全意识和用户保护是 Web3 开发者的重要责任。

**面向薪资编程的前提是保证合法合规哦！**

![](https://pic.yupi.icu/1/xiongmaotouthumb.jpeg)




## 程序员必备资源

1）程序员学习交流圈：[极客教程、实战项目、求职宝典](https://www.codefather.cn)

2）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

3）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

4）AI 知识资源大全：[前沿技术、最新 AI 资讯、提示词大全](https://ai.codefather.cn)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)
