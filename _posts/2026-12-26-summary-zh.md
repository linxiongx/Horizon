---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 48 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Future AGI：开源 LLM 与 AI 智能体评测观测平台](#item-tech-news-1) ⭐️ 7.0/10
2. [开发者自述构建 Ruby 编译器](#item-tech-news-2) ⭐️ 7.0/10
3. [《The Grug Brained Developer》旧文重登 Hacker News](#item-tech-news-3) ⭐️ 7.0/10
4. [Freenet 1.0 发布：匿名 P2P 网络的 Rust 重写版](#item-tech-news-4) ⭐️ 7.0/10
5. [John Baez 开始发布“后千禧年问题”候选](#item-tech-news-5) ⭐️ 7.0/10
6. [朝鲜黑客利用美国 AI 工具窃取逾 1,400 人文件](#item-tech-news-6) ⭐️ 7.0/10
7. [蚂蚁百灵开源 Ling-3.3-flash，支持 1M 上下文](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Future AGI：开源 LLM 与 AI 智能体评测观测平台](https://github.com/future-agi/future-agi) ⭐️ 7.0/10

Future AGI 项目登上 GitHub 每日趋势榜，面向需要评测和观测 LLM 与 AI 智能体应用的开发者；仓库以 Python 编写，采用 Apache 2.0 许可并支持自托管。项目描述称其覆盖追踪、评测、模拟、数据集、网关和防护栏（guardrails），仓库页面显示总星标数为 6,143，单日新增 1,180。当前材料未给出具体版本、发布时间、部署要求或独立性能测试结果。

github · future-agi · 12月26日 12:25

**「背景」** LLM 与 AI 智能体应用通常包含模型调用、工具调用和多步推理，只看最终输出难以判断问题出在提示词、检索还是工具执行环节。将执行轨迹记录、评测和模拟测试纳入同一套工具链，便于开发者在迭代时比较改动效果并定位失败原因。

**「影响」** 按其仓库描述，平台采用 Apache 2.0 许可并支持自托管，因此希望把评测数据和执行轨迹保留在自有基础设施内的团队可以自行部署其追踪、评测与防护栏等组件；但现有列表未说明部署依赖、支持的模型或框架兼容性，选型前仍需核对仓库文档。

**标签**: `#LLM evaluation`, `#AI agents`, `#observability`, `#open source`, `#Python`

---

<a id="item-tech-news-2"></a>
### [开发者自述构建 Ruby 编译器](https://mpov.timmorgan.org/i-built-a-ruby-compiler-part-2/) ⭐️ 7.0/10

一位开发者发表了《I Built a Ruby Compiler》系列的第二篇文章，讲述自己构建 Ruby 编译器的过程，并反思 AI 辅助编码如何改变其工作方式和对“手写代码”的自我认同。可见材料没有给出编译器支持的 Ruby 版本、目标平台、架构、性能基准或下载地址，因此目前无法判断它相对现有 Ruby 实现的完成度与优劣。对读者而言，这篇文章更像个人工程经历与职业反思，而不是一项已发布或经过独立验证的编译器成果。

hackernews · azhenley · 12月25日 20:05 · [社区讨论](https://news.ycombinator.com/item?id=51053272)

**「背景」** 这是该系列的第二篇，承接作者此前对同一项目的记录；材料未提供第一篇内容，因此无法还原本轮新增的技术进展。对于 Ruby 这类通常由解释器或 JIT 执行的动态语言，一个自制编译器的价值取决于它兼容哪些语言特性、如何生成代码，以及能否在可复现的基准测试中与现有实现比较。

**「社区讨论」** 有评论者向作者道贺，并分享自己也在适应 AI 编码：一名用户称不再手写代码后自己构建的项目反而更好，另一名用户称这一年“令人谦卑”；也有人特别认同作者关于“曾经手写代码”的感慨。另有评论者希望看到该项目与 TruffleRuby 的基准测试，显示性能对比仍被视为评估此类项目的关键问题。

**标签**: `#Ruby`, `#compiler construction`, `#programming languages`, `#AI-assisted development`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [《The Grug Brained Developer》旧文重登 Hacker News](https://grugbrain.dev/) ⭐️ 7.0/10

2022 年发表的软件工程讽刺文《The Grug Brained Developer》近日重新出现在 Hacker News 上，获得 680 分和 210 条评论。文章用刻意笨拙的“原始人开发者”口吻总结多年编程经验，核心主张是复杂度“非常、非常糟糕”，并建议写显式代码、重视测试、避免过早抽象。此次传播并非新版本或新研究，而是旧文重提；对需要长期维护代码的开发者，它仍是一组可操作的复杂度控制启发。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** “Grug”是文章虚构的原始人开发者形象；官网介绍称，他并不聪明，只是在多年编程中积累了一些经验，并把这些经验整理成一页简短、易读且有趣的材料。这种自嘲式包装承载的是严肃的工程取舍，因此文章长期被用作讨论抽象、测试和代码维护的入口，而不是新的研究或规范。

**「影响」** 对正在维护长期代码库的团队，文章可转化为一条具体的评审标准：若新增抽象不能让几年后的维护者在缺少原作者解释时更容易读懂和修改，就应优先保留显式代码；当性能不要求毫秒级优化时，这种取舍尤其适用。

**「社区讨论」** 评论区围绕“复杂度到底指什么”出现分歧：vnorilo 认为许多意大利面式代码恰恰来自过多简单增量和过少抽象、架构，而非抽象过度；sean\_the\_geek 则强调始终写显式和简单的代码，并建议初级工程师设想五年后接手者如何调试和维护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>

</ul>
</details>

**标签**: `#software-complexity`, `#software-engineering`, `#programming-practices`, `#maintainability`, `#satire`

---

<a id="item-tech-news-4"></a>
### [Freenet 1.0 发布：匿名 P2P 网络的 Rust 重写版](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 项目发布 1.0 版本，这是对长期运行的去中心化匿名网络 Freenet 的一次彻底 Rust 语言重写。社区讨论指出，它与 2000 年代初的同名网络出自同一作者 Ian Clarke：旧版几年前更名为 Hyphanet，另一个名为 Locutus 的项目则改用 Freenet 这一名称，两者实现的功能大致相同，旧版使用 Java，新版使用 Rust。目前可见的材料未包含发布公告中的具体技术细节，也没有给出独立的匿名性或性能验证结果。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 最初是 Ian Clarke 在 2000 年代初发起的抗审查、去中心化匿名网络项目，长期以 Java 实现并沿用旧名。据评论者梳理，该项目几年前改名为 Hyphanet，而 Freenet 这一名称后来由 Locutus 项目接手，1.0 版本正是这一新代码库的重写成果。

**「实际影响」** 一位在 macOS 上试用该版本的用户报告，执行 \`freenet service uninstall\` 后服务仍在运行，关闭 macOS 应用也没能停止它，最终还需要手动删除由 root 拥有的符号链接。对于重视本机控制权的用户，这意味着安装前应预期可能需要手动清理残留的服务与链接。

**「社区讨论」** 评论者对匿名性的价值看法不一：有人认为如果 Freenet 不能提供强匿名性，相对于它所运行的现有互联网就几乎没有独特卖点；也有人反驳说，这类讨论把内容消费者的匿名性、内容创作者的匿名性、隐私以及可持久化的假名身份混为一谈。

**标签**: `#decentralized networks`, `#anonymity and privacy`, `#peer-to-peer`, `#Rust`, `#open source`

---

<a id="item-tech-news-5"></a>
### [John Baez 开始发布“后千禧年问题”候选](https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/) ⭐️ 7.0/10

John Baez 的《Post-Millennium Problem 1》发布，在 AI 推动数学研究快速进展的背景下提出所谓“后千禧年问题”的构想，讨论数学界应如何设定新的问题议程。文章属于问题提出与评论，不是新的证明或突破。

hackernews · lokicik · 12月25日 14:11 · [社区讨论](https://news.ycombinator.com/item?id=51049767)

**「背景」** Baez 在 12 月 21 日的预告中表示，将从 12 月 25 日起每天发布一个“后千禧年问题”，共七个；每个问题都会先陈述原有千禧年问题、说明其进展，再解释对应的新问题。首篇候选把大黎曼猜想与 Langlands 互反性结合起来，试图把黎曼猜想推广到更广泛的数学对象；Baez 称首篇会先给出粗略、启发式的说明，让非数学家也能理解。

**「社区讨论」** 有评论者质疑“后千禧年问题”的框架，认为如果千禧年问题正被 AI 快速攻克，继承者更应是尽管有 AI 仍令人束手无策的问题，而不是近期已解问题的延伸；也有人赞赏 Baez 在大量新结果冲击下转向提出新问题、新猜想。另有评论者认为首篇问题不够难，甚至可能在 2027 年触手可及，但未展开论证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/">Post-Millennium Problem 1 | Azimuth</a></li>
<li><a href="https://johncarlosbaez.wordpress.com/2026/12/21/post-millennium-problems">Post -Millennium Problems | Azimuth</a></li>
<li><a href="https://hn.today/s/post-millennium-problem-1">Post-Millennium Problem 1 - hn.today</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#Millennium Prize Problems`, `#open problems`, `#LLM reasoning`, `#mathematical research`

---

<a id="item-tech-news-6"></a>
### [朝鲜黑客利用美国 AI 工具窃取逾 1,400 人文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

《华尔街日报》调查称，朝鲜黑客使用美国 AI 工具开发恶意软件，相关服务器保存了从超过 1,400 名受害者处窃取的文件；在今年 10 月币安 60 亿美元失窃案发生前，该团伙已入侵至少 5 名币安员工电脑，其中包括 2 名高管。报道还称，黑客的 Claude 聊天标题显示其试图窃取密码和键盘输入，常见手法是以虚假视频通话偷录受害者、诱导对方“更新”应用以植入恶意软件并盗取加密货币，再用录像诱骗下一名受害者。目前披露内容来自对该调查的转述，未提供具体技术细节或原始证据。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 据此前报道，朝鲜黑客曾通过虚假招聘面试诱骗币安工程师安装恶意软件，并从币安热钱包盗走 XRP、Solana、Optimism、比特币和以太坊；另有报道称，名为“FaceStealer”的社会工程活动利用预录受害者影像和 AI 生成人物搭建远程会议，窃取约 4 亿美元加密货币。这些报道与本次调查所描述的虚假视频通话、诱导“更新”应用等手法相呼应，同属针对加密货币行业人员的社会工程攻击路径。

**「影响」** 对受害者和币安相关员工而言，直接影响是文件已被窃取并存放于攻击者服务器，至少 5 名员工（含 2 名高管）的电脑也曾被入侵；相关个人和机构应假定敏感数据可能已暴露，并审查通过视频通话或“更新”提示安装软件的流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.bloomingbit.io/feed/news/123641">North Korean Hackers Plant Malware at Binance Through Fake Job...</a></li>
<li><a href="https://sircompare.com/en-gb/news/us-seizes-1-2bn-of-frozen-binance-hack-funds-what-we-know">US seizes $ 1 .2bn of frozen Binance hack funds: what we know</a></li>
<li><a href="https://asiatimes.com/2026/11/north-korean-hackers-perfected-a-playbook-for-the-binance-heist/">North Korean hackers perfected a playbook for the Binance heist</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#AI滥用`, `#朝鲜黑客`, `#加密货币`, `#恶意软件`

---

<a id="item-tech-news-7"></a>
### [蚂蚁百灵开源 Ling-3.3-flash，支持 1M 上下文](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

12 月 26 日，蚂蚁百灵发布并开源 Ling-3.3-flash，支持 1M Token 上下文。报道给出的定价为每百万 Token 输入 2.2 元、输出 8.8 元，缓存命中 0.22 元。据第三方机构 Artificial Analysis 的智能指数，该模型得分从上一代的 30 分升至 41 分，在全球开源模型中排第二，并在开源 Flash 模型中居首；这一排名来自报道，尚待独立复测。

telegram · zaihuapd · 12月26日 07:55

**「背景」** 蚂蚁百灵的 Ling 系列是蚂蚁集团对外开源的基础模型体系；公开资料显示，蚂蚁集团在 2025 年 9 月至 10 月曾开源推理模型 Ring-1T-preview 和语言模型 Ling-1T。此次发布的 Ling-3.3-flash 同属该系列，支持 1M Token 上下文。

**「影响」** 根据 Hugging Face 模型页，Ling-3.3-flash 是原生多模态 MoE 模型，总参数 560B、每 Token 激活 25B，并支持文本、图像和视频输入；计划自托管的团队需要按这一规格评估资源，而不能只按文本模型估算。若采用其按 Token 计费的服务，0.22 元/百万 Token 的缓存命中价会影响重复上下文前缀请求的成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/%E8%9A%82%E8%9A%81%E7%99%BE%E7%81%B5%E5%A4%A7%E6%A8%A1%E5%9E%8B/63681947">蚂蚁百灵 大模型_百度百科</a></li>
<li><a href="https://huggingface.co/inclusionAI/Ling-3.3-flash">inclusionAI/ Ling - 3 . 3 - flash · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#long context`, `#AI benchmarks`, `#pricing`

---
{% endraw %}
