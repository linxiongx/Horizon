---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 46 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [阿里开源混合式代码审查工具 Open Code Review](#item-tech-news-1) ⭐️ 7.0/10
2. [Future AGI 开源 LLM 评估与观测平台](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 发布：Rust 重写，原版更名 Hyphanet](#item-tech-news-3) ⭐️ 7.0/10
4. [朝鲜黑客借美国 AI 窃取逾 1,400 人文件](#item-tech-news-4) ⭐️ 7.0/10
5. [蚂蚁百灵开源 Ling-3.3-flash：支持 1M 上下文，AA 开源模型排名第二](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [阿里开源混合式代码审查工具 Open Code Review](https://github.com/alibaba/open-code-review) ⭐️ 7.0/10

阿里巴巴在 GitHub 开源了用 Go 编写的 Open Code Review（alibaba/open-code-review），它把确定性流水线与 LLM Agent 结合，可读取 Git diff 并生成带行号定位的结构化审查评论，内置 NPE、线程安全、XSS、SQL 注入等多语言规则集，并兼容 OpenAI 与 Anthropic 模型端点。该仓库以单日新增 437 星、总星数约 6.15 万登上 GitHub 每日趋势榜，但现有公开记录主要是仓库描述和说明，尚无独立基准或发布说明可验证其实际效果。

github · alibaba · 12月26日 12:42

**「背景」** 该项目是阿里巴巴将在内部大规模验证过的代码审查能力孵化并开源的结果；InfoQ 2026 年 9 月的报道称，其核心是把文件选择、变更打包和规则匹配等确定性步骤与 LLM Agent 结合，用户配置模型端点后即可读取 Git diff 并由具备工具调用能力的代理生成结构化评论。

**「影响」** 对准备接入的团队而言，该工具可把规则匹配和行级评论用于日常 PR 审查，并通过 OpenAI 或 Anthropic 兼容端点接入现有模型服务；但在依赖其精确率指标前应先在自有代码库验证，因为项目方称其基于内部基准和数万名开发者的真实任务进行调优，而一篇外部评测指出精确率主要来自阿里巴巴自测，且其首个外部测量结果方向相反。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/alibaba/open-code-review">GitHub - alibaba/open-code-review: Secure, fast, efficient ...</a></li>
<li><a href="https://www.infoq.com/news/2026/09/alibaba-opencodereview/">Alibaba Open Sources OpenCodeReview for AI-Assisted Code Review</a></li>
<li><a href="https://github.com/alibaba/open-code-review">GitHub - alibaba/open-code-review: Secure, fast, efficient ...</a></li>
<li><a href="https://www.explainx.ai/blog/alibaba-open-code-review-ocr-cli-benchmark-2026">Alibaba Open Code Review: Setup, Benchmark, Honest Limits ...</a></li>

</ul>
</details>

**标签**: `#code review`, `#LLM agents`, `#static analysis`, `#Go`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Future AGI 开源 LLM 评估与观测平台](https://github.com/future-agi/future-agi) ⭐️ 7.0/10

Future AGI 的 future-agi/future-agi 仓库登上 GitHub 每日趋势榜，面向需要评估、观测和改进 LLM 与 AI Agent 应用的开发者。该项目采用 Apache 2.0 许可、以 Python 编写并支持自托管，功能覆盖追踪、评估、模拟、数据集、网关和护栏。GitHub 页面显示其累计获得 6,144 颗星，单日新增 1,180 颗星。当前条目仅提供仓库简介和星标数据，未包含版本发布说明、基准测试或具体实现细节，因此相关能力应视为项目方描述而非已验证的实测结果。

github · future-agi · 12月26日 12:42

**「背景」** 根据项目文档，Future AGI 试图把 RL 环境、Agent Learning Kit、评估、护栏、追踪、Epoch 优化和 AI Gateway 纳入一个连贯流程，而非彼此割裂的工具。其开放接口包括用 OpenTelemetry 采集追踪、提供兼容 OpenAI 的网关 API，以及在 Postgres 和 ClickHouse 上使用 SQL 存储；用户可沿用现有框架和模型，或使用其 Omega 框架来构建、测试、部署和监控 Agent。

**「影响」** 项目页面称，平台可运行在用户自己的 OpenAI、Anthropic、Bedrock 或 Vertex AI 密钥上，或使用 Future AGI 的托管模型，并提供 130 多项内置评估，覆盖幻觉、事实依据、工具调用、任务完成、PII、毒性、语气和 JSON 有效性，也支持用自然语言或代码自定义。对已有模型供应商的团队，这意味着可在不更换模型的情况下引入评估和护栏；但当前条目缺少基准与实现细节，采用前仍需验证评估质量和自托管成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/future-agi/future-agi">GitHub - future-agi/future-agi: Open-source, end-to-end ...</a></li>
<li><a href="https://docs.futureagi.com/">Future AGI Docs: build, test, deploy and monitor AI agents</a></li>
<li><a href="https://docs.futureagi.com/docs">What is Future AGI? · Get started | Future AGI Docs</a></li>
<li><a href="https://github.com/future-agi/future-agi">GitHub - future-agi/future-agi: Open-source, end-to-end ...</a></li>

</ul>
</details>

**标签**: `#LLM Evaluation`, `#AI Observability`, `#AI Agents`, `#Open Source`, `#LLMOps`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写，原版更名 Hyphanet](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布；据社区评论，这是 Ian Clarke 所创 Freenet 项目的 Rust 重写版，旧的 Java 实现已更名为 Hyphanet。评论指出，新版与旧版仍指向同一目标，但实现语言和代码库不同；当前可供体验的形态包括 macOS 应用和 freenet service 命令。已有用户报告，执行 freenet service uninstall 并关闭应用后进程仍在运行，且系统里留有需手动删除的 root 所有权符号链接。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 早期的 Freenet 由 Ian Clarke 于 1999 年启动，并在 2023 年更名为 Hyphanet；因此 2026 年 12 月 25 日发布的 1.0 并不是那条代码线的版本升级，而是以 Locutus 为工作名、用 Rust 全新实现的项目。据发布后的技术报道，这一实现采用 Rust 与 WebAssembly，目标是在没有中心服务器的情况下运行实时、交互式 Web 应用。

**「影响」** 对于在桌面环境试用 Freenet 1.0 的用户，当前的服务安装方式会带来系统级清理负担：有用户报告卸载命令未能停止进程，且需手动移除 root 所有的符号链接。若计划长期运行或向他人推荐，部署前应先验证服务能否停止并完整移除，或等待安装与卸载流程修复。

**「社区讨论」** 评论区对匿名性的定位存在分歧：一位评论者认为，若 Freenet 不能提供强匿名性，它相对现有互联网就缺乏独特卖点；另一位则主张，讨论应区分内容消费者与创作者的匿名需求，以及隐私和持久假名身份，不能混为一谈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tomai.uk/en/articles/freenet-1-0-decentralized-serverless-apps-december-2026">Freenet 1.0 launches as a decentralized, serverless app ...</a></li>
<li><a href="https://codesource.io/blog/freenet-1-0-architecture-rust-wasm-contracts-p2p-state">Freenet 1.0 Architecture: Rust, Wasm Contracts, and P2p State</a></li>
<li><a href="https://dev.to/korayyalcin/freenet-10-isnt-the-freenet-you-remember-and-thats-the-interesting-part-2nle">Freenet 1.0 Isn&#x27;t the Freenet You Remember — And That&#x27;s the ...</a></li>

</ul>
</details>

**标签**: `#freenet`, `#peer-to-peer`, `#privacy`, `#rust`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [朝鲜黑客借美国 AI 窃取逾 1,400 人文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

《华尔街日报》调查报道称，朝鲜黑客利用美国 AI 工具开发恶意软件，相关服务器存有从超过 1,400 名受害者处窃取的文件。报道还称，在今年 10 月币安约 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中 2 人为高管；相关 Claude 聊天标题显示，他们试图窃取密码和键盘输入。报道描述的常见手法包括以虚假视频通话偷录受害者，诱骗其“更新”应用以植入恶意软件、盗取加密货币，再用录像诱骗下一名目标。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 据媒体报道，朝鲜关联黑客此前已把虚假招聘、冒充求职者作为渗透加密企业的常见入口；在 2026 年 10 月的币安事件中，FBI 指认的组织 TraderTraitor 据称还利用了币安内部 AI 工具扩大访问权限。此次披露则涉及员工电脑被入侵后的文件窃取，以及黑客对外部美国 AI 工具的使用。

**「影响」** 对币安等加密交易平台而言，事件响应范围需要从链上钱包扩展到员工终端、视频通话记录和 AI 工具日志；FBI 已公开指认朝鲜对 2026 年 10 月 29 日币安超过 60 亿美元虚拟资产失窃负责，而报道称至少 5 名员工电脑在案发前已被入侵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asiatimes.com/2026/11/north-korean-hackers-perfected-a-playbook-for-the-binance-heist/">North Korean hackers perfected a playbook for the Binance heist</a></li>
<li><a href="https://www.zerohedge.com/crypto/63-billion-job-interview-how-north-korea-built-fake-startup-rob-binance">The $6.3 Billion Job Interview: How North Korea Built... | ZeroHedge</a></li>
<li><a href="https://www.aiisgoingjustgreat.com/e/2026-10-29-north-korean-hackers-used-fake-job-interviews-and-a-binance-internal-ai-tool-to-steal-63-billion-in-">North Korean hackers used fake job... — AI Is Going Just Great</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Binance_hack">2026 Binance hack - Wikipedia</a></li>
<li><a href="https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack">North Korea Responsible for $6 Billion+ Binance Attack — FBI</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#AI滥用`, `#朝鲜黑客`, `#加密货币盗窃`, `#恶意软件`

---

<a id="item-tech-news-5"></a>
### [蚂蚁百灵开源 Ling-3.3-flash：支持 1M 上下文，AA 开源模型排名第二](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

12 月 26 日，蚂蚁百灵发布并开源支持 1M Token 上下文的 Ling-3.3-flash，面向需要长上下文和 API 调用的开发团队。该模型价格为每百万 Token 输入 2.2 元、输出 8.8 元，缓存命中 0.22 元。第三方 Artificial Analysis 智能指数显示，其得分从上一代的 30 分升至 41 分，在全球开源模型中排名第二，在开源 Flash 模型中居首。

telegram · zaihuapd · 12月26日 07:55

**「背景」** Ling-3.3-flash 是蚂蚁百灵 inclusionAI 的原生多模态混合专家模型，公开模型页显示其总参数为 560B、每 Token 激活 25B，可接收文本、图像和视频输入。它与上一代 Ling-3.2-flash 处于同一参数规模。

**「影响」** 对处理长文档、代码库或多模态资料的开发者，1M Token 上下文允许把更长的内容放入单次请求，并可按每百万 Token 输入 2.2 元、输出 8.8 元及缓存命中 0.22 元估算 API 成本。是否迁移仍应结合具体工作负载测试，因为 Artificial Analysis 智能指数是综合评分，并不等同于特定任务的实测表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepinfra.com/inclusionAI/Ling-3.3-flash">Ling 3 . 3 Flash API | DeepInfra</a></li>
<li><a href="https://huggingface.co/inclusionAI/Ling-3.3-flash">inclusionAI/ Ling - 3 . 3 - flash · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source AI`, `#LLM release`, `#benchmark`, `#long context`, `#model pricing`

---
{% endraw %}
