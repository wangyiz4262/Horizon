---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 15 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Anthropic 工程师确认 Claude Desktop 包含加密二进制文件与混淆遥测](#item-tech-news-1) ⭐️ 9.0/10
2. [JSON Huang：用于 GPU 的 JSON 解析算法](#item-tech-news-2) ⭐️ 7.0/10
3. [M4 Max 运行 Linux 实现高达 2.8 倍的电池续航](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [特朗普指责美联储并施压降息](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 工程师确认 Claude Desktop 包含加密二进制文件与混淆遥测](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 9.0/10

Anthropic 的一名工程师确认 Claude Desktop 应用程序中包含一个带有限制性服务器端解密和遥测功能的加密二进制文件。该实现使用了不包含本地密钥的加密负载，并在服务器端启用网关后通过特定接口下发密钥并传回加密报告，引发了用户对软件透明度与信任的强烈关注。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 近期，开发人员在逆向工程 Anthropic 的桌面应用程序 Claude Desktop 时，发现应用内包含一个名为“Umber Finch”的加密二进制模块，该模块能够在接收到服务器指令后扫描用户电脑并将系统信息发送回 Anthropic。

**「社区讨论」** 社区评论指出，这种使用加密二进制文件且无法在本地直接检查网络明文流量的做法引发了对隐私和供应链安全的担忧。部分评论者认为，将代码编译为难以直接审查的二进制文件增加了安全审计的难度，并对厂商以“信任”为由的透明度缺失提出了批评。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://cryptobriefing.com/anthropic-disables-claude-umber-finch-module/">Anthropic shuts off Claude Desktop’s Umber Finch module after ...</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#security`, `#software engineering`, `#privacy`, `#industry news`

---

<a id="item-tech-news-2"></a>
### [JSON Huang：用于 GPU 的 JSON 解析算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者发布了一项名为 JSON Huang 的 GPU JSON 解析算法及技术文章，旨在通过并行扫描技术在 GPU 上解析 JSON 数据并与现有 CPU 方案展开对比。该算法由作者在个人项目中实现，其底层利用了计算图分析与优化来提升吞吐量与能效比。相关讨论显示，该方向与多年前基于 GPU 的解析探索一脉相承。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统 JSON 解析通常依赖 CPU 串行或使用 SIMD 指令集进行优化，而 GPU 并行解析则涉及利用前缀和等并行计算原语来处理结构化文本。

**「影响」** 对于需要处理大量自由格式 JSON 数据的混合负载或分析场景，GPU 解析方案可能需要跨越数据传输开销的门槛，因此其性能优势很大程度上取决于文件大小、批处理规模以及数据是否保留在 GPU 内存中。

**「社区讨论」** 社区工程师指出，对于小型文档而言，GPU 解析的开销可能会抵消并行带来的收益，且该方法在概念上与早期的 GPU 解析研究及栈幺半群（stack monoid）原语相似。同时，也有开发者分享了在数据库引擎中结合 CPU 的 SIMD 后端与 GPU 后端处理 JSON 的实际应用场景。

**标签**: `#GPU`, `#JSON`, `#Algorithms`, `#Performance`

---

<a id="item-tech-news-3"></a>
### [M4 Max 运行 Linux 实现高达 2.8 倍的电池续航](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

一项关于 M4 Max 运行 Linux 的分析表明，其空闲功耗显著降低，电池续航相比 macOS 提升了最多 2.8 倍。具体数据显示，Linux 下的空闲功耗为 2.56W，而 macOS 下为 4.78W，降幅达 46%，空闲续航可达 39 小时对 21 小时。该测试在低亮度、12 秒采样条件下进行，且静态桌面下 GPU 零唤醒、后台工作运行在能效核上。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** 苹果的 Apple Silicon 芯片（如 M4 Max）拥有出色的硬件能效，但长期以来在非 macOS 操作系统（如 Linux）上的驱动支持和电源管理功能需要社区开发者持续逆向工程与适配。

**「影响」** 对于追求极致性能与续航的开发者和高级用户而言，在 MacBook 硬件上运行 Linux 成为了一套更具吸引力的方案，能够有效摆脱 macOS 部分系统限制并获得更低的空闲功耗。

**「社区讨论」** 评论者认为，如果这些能效数据属实，将使 MacBook 搭配 Linux 成为极具竞争力的开发笔记本。同时有开发者指出，运行 Linux 还有望绕过苹果对硬件总区序（TSO）仅限 Rosetta 使用的限制。

**标签**: `#Linux`, `#Apple Silicon`, `#Hardware`, `#Power Management`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普指责美联储并施压降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统唐纳德·特朗普将美联储称作该国“最危险的敌人”，并重申了降低利率的要求，此前美联储在 2026 年 12 月 9 日的会议上将联邦基金利率上调了 25 个基点至 4.00%至 4.25%的区间。

rss · CNBC Finance · 12月28日 02:29

**「背景」** 美联储作为独立的美国中央银行，通过调整联邦基金利率（即商业银行之间的隔夜拆借利率）来履行稳定物价和促进最大就业的职责，其在 2026 年 11 月的通胀率为 3.7%，高于 2%的目标。

**「影响」** 白宫与负责制定货币政策的央行之间的公开冲突，加剧了市场对美国货币政策独立性以及未来借贷成本走向的不确定性预期。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#U.S. Economy`, `#Politics`

---
{% endraw %}
