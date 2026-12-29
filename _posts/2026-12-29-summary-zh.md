---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 17 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Anthropic 移除悄悄扫描用户设备的 Claude 功能](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方注册表遭遇重大安全漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [深度学习工程师心境文章引发社区热议](#item-tech-news-3) ⭐️ 7.0/10
4. [时隔 38 年莫里斯蠕虫原始源代码被成功恢复](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [2026 年金融市场回顾](#item-finance-news-1) ⭐️ 9.0/10
2. [特朗普指责美联储为美国最大敌人并施压降息](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 移除悄悄扫描用户设备的 Claude 功能](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 8.0/10

Anthropic 在被开发者发现其在 Claude 中运行未披露的设备扫描模块后，已将其移除。该被称为“Umber Finch”的模块在 12 月 15 日至 27 日期间对不到 10% 的免费版、Pro、Max 和 Ultra 账户（使用 Claude 桌面端）进行了测试，执行了大量本地系统查询并生成了包含众多数据字段的报告。Anthropic 表示正在删除测试收集的数据，但社区对这种未经明确告知的后台数据收集行为表示了强烈担忧与批评。

hackernews · frabjoused · 12月29日 11:12 · [社区讨论](https://news.ycombinator.com/item?id=51101985)

**「背景」** 在此事件之前，AI 助手和桌面客户端通常在明确的授权和隐私协议下运行，而诸如“Umber Finch”这类隐藏设备扫描模块的发现引发了公众对大模型客户端应用权限边界的重新审视。

**「社区讨论」** 评论者普遍批评该功能类似于恶意软件或远程访问木马（RAT），并对其隐蔽性表达了强烈不满。部分用户还对 Anthropic 在官方说明中未能直接回答受影响账户的查询方式提出了质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device - scanning test... | Cybernews</a></li>
<li><a href="https://www.zerohedge.com/ai/anthropic-quietly-rips-secret-scanner-out-claude-after-getting-caught">&quot;Actual Spyware&quot;? Anthropic Busted Hiding Secret Scanner Inside...</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#security`, `#privacy`, `#industry news`, `#anthropic`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方注册表遭遇重大安全漏洞](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方注册表 Ansible Galaxy 遭遇重大安全漏洞。攻击发生于 12 月 7 日，任何在此之后直接或通过镜像、缓存下载过相关集合的组织，都需要立即验证其下载内容的完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Red Hat 旗下 Ansible 生态系统的官方共享仓库，供全球开发者和组织下载及分发自动化集合（collections）与角色（roles）。

**「影响」** 使用 Ansible Galaxy 的组织和开发者面临供应链攻击风险，必须对其系统上安装的集合、版本、路径以及来源进行彻底排查与完整性校验。

**「社区讨论」** 评论者指出攻击始于 12 月 7 日，并分享了在 Ansible 论坛上如何检查系统中已安装集合、版本及来源的方法，同时讨论了供应链安全与工具信任的疲劳问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting Users...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#ansible`, `#devops`, `#supply-chain-security`

---

<a id="item-tech-news-3"></a>
### [深度学习工程师心境文章引发社区热议](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一篇题为《DeepSeek 工程师的心智》的随笔近日在网络上发表，引发了软件工程与人工智能领域的广泛关注。文章展现了一位 DeepSeek 工程师的独特视角与心境，并在 Hacker News 上激发了关于技术、地缘政治与工程师文化的跨文化讨论。不过，读者在访问文章内联链接时需保持警惕，社区反馈显示部分跳转链接可能存在恶意重定向和安全风险。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 近年来，随着中国 AI 团队在全球大模型赛道上的崛起，其工程实践和技术哲学备受国际开发者社群的瞩目。开源与闭环模型的路线之争，以及不同地缘政治环境下的工程师文化差异，成为了全球技术社区长期探讨的热门话题。

**「影响」** 开发者在阅读该文章及点击其中的外部链接时应注意网络安全，防止遭遇恶意广告跳转或诈骗网站劫持。

**「社区讨论」** Hacker News 评论者对文章跨越地缘政治的共鸣表示赞赏，部分读者指出原文翻译中的微妙语气差异，同时也有用户警告文章中的某些广告链接存在恶意重定向和诱导下载风险。

**标签**: `#artificial intelligence`, `#machine learning`, `#software engineering`, `#industry trends`

---

<a id="item-tech-news-4"></a>
### [时隔 38 年莫里斯蠕虫原始源代码被成功恢复](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

研究人员在时隔 38 年后成功恢复了 1988 年莫里斯蠕虫（Morris Worm）的原始源代码及多个历史版本。此次恢复的资料包含了蠕虫的原始二进制文件、逆向分析文件以及作者制作的 tar 备份等重要历史档案。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 1988 年 11 月 2 日发布的莫里斯蠕虫（Morris worm）是互联网早期历史上首个大规模传播并造成严重影响的自复制计算机程序，当时主要感染运行 4.2 和 4.3 Berkeley UNIX 代码的 VAX 计算机与 SUN-3 工作站。

**「社区讨论」** 评论者指出了该软件包所包含的大约 300 个文件的具体构成，并对文章提及的背景及作者联系名单中未出现罗伯特·莫里斯本人提出了讨论与补充。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#software history`, `#malware analysis`, `#computer science`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年金融市场回顾](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

2026 年华尔街经历了由人工智能支出波动、中东战争引发的能源供应链中断以及美联储货币政策转向紧缩所驱动的动荡行情。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 标普 500 指数在年内创下历史新高后遭遇回调，同时美联储因通胀持续高于 2%的目标而在 9 月实施了自 2023 年以来的首次加息。

**「影响」** 霍尔木兹海峡航运量骤降推高了原油价格，并重新点燃了市场的通胀担忧，同时美国汽油价格在 3 月下旬上涨至每加仑 3.98 美元。

**标签**: `#Federal Reserve`, `#Artificial Intelligence`, `#Oil and Energy`, `#S&amp;P 500`, `#Geopolitics`

---

<a id="item-finance-news-2"></a>
### [特朗普指责美联储为美国最大敌人并施压降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统唐纳德·特朗普公开将美联储称为美国“最危险的敌人”，并重新施压要求大幅降低利率以匹配国际同行的水平。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 此前在 2026 年 12 月 9 日的议息会议上，美联储将联邦基金利率目标区间上调 25 个基点至 4%-4.25%，美联储主席凯文·沃什当时解释称此举是为了应对仍高于 2%目标的通胀率。

**「影响」** 白宫与负责制定美国货币政策的中央银行之间持续升级的公开冲突，引发了市场对未来货币政策独立性与走向的关注。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#U.S. Economy`, `#Inflation`

---
{% endraw %}
