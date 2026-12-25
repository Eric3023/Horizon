---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 68 条内容中筛选出 13 条重要资讯。

---

1. [anacron 软件包发现严重后门](#item-1) ⭐️ 9.0/10
2. [iOS 零点击 AirDrop 链式漏洞](#item-2) ⭐️ 9.0/10
3. [英伟达转型成为前沿 AI 模型公司](#item-3) ⭐️ 9.0/10
4. [新型血液检测一小时诊断四种疾病](#item-4) ⭐️ 9.0/10
5. [基于 Arm 的 Hackintosh 搭载 AMD RDNA3 GPU 的 Metal 驱动程序](#item-5) ⭐️ 7.0/10
6. [荷兰法院下令 Meta 停止销售智能眼镜](#item-6) ⭐️ 7.0/10
7. [亚马逊对孕妇工人的处理引发争议](#item-7) ⭐️ 7.0/10
8. [使用 dbshare.town 共享 SQLite 数据库](#item-8) ⭐️ 7.0/10
9. [圣诞夜国际空间站太空行走因连接器问题受阻](#item-9) ⭐️ 7.0/10
10. [中美将贸易休战延长六个月](#item-10) ⭐️ 7.0/10
11. [外国投资者持有法国 60%的债务](#item-11) ⭐️ 7.0/10
12. [国际空间站宇航员执行紧急太空行走](#item-12) ⭐️ 7.0/10
13. [伊朗否认美国关于油轮在霍尔木兹海峡遭水雷袭击的说法](#item-13) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [anacron 软件包发现严重后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

在 anacron 软件包中发现了一个严重后门，影响版本 2.3-46 至 2.3-53，可能影响多个 Linux 发行版。 这一发现具有重要意义，因为它对 Linux 系统构成了严重的安全风险，可能使攻击者获得对受影响系统的未授权访问和控制。 后门很复杂，有多个组件，需要攻击者对/tmp 有写入权限才能执行有效载荷。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: Anacron 是一种用于在 Linux 系统上执行周期性任务的程序，类似于 cron，但设计用于不总是运行的系统。后门是系统中允许未授权访问的隐藏入口点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>
<li><a href="https://www.malwarebytes.com/backdoor">Backdoor What is a Backdoor Attack? How They Work & How to ... What Is a Backdoor? Types, Detection & Prevention What is a Backdoor Attack? - GeeksforGeeks What is a Backdoor Attack? | JFrog Backdoor Attacks Explained: Definition & Prevention - Rapid7 What Is a Backdoor Attack? | CrowdStrike</a></li>
<li><a href="https://phoenixnap.com/kb/linux-security">Linux Security Stats, Tools, and Best Practices | phoenixNAP</a></li>

</ul>
</details>

**社区讨论**: 社区讨论突出了对 Debian 用户的影响、后门的不寻常情况以及开源软件开发中需要更好的安全实践的担忧。

**标签**: `#Security Vulnerability`, `#Linux`, `#Open Source`, `#Software Security`, `#Cybersecurity`

---

<a id="item-2"></a>
## [iOS 零点击 AirDrop 链式漏洞](https://calif.io/research/airdrop) ⭐️ 9.0/10

安全研究人员发现 iOS 中存在一个零点击 AirDrop 链式漏洞，攻击者无需用户交互即可远程接管 iPhone。 这个漏洞对用户隐私和设备安全构成了重大威胁，因为它可以被用来窃取敏感信息或控制设备。 该漏洞由一个 TLS 漏洞链式触发，可以绕过“仅限联系人”模式，可能影响大量 iOS 用户。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**背景**: AirDrop 是 iOS 中的一个功能，允许用户在本地 Wi-Fi 网络上共享文件。它使用 TLS 加密来保护数据传输。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-25-airdrop-zero-click-tls-chain/">How a TLS Flaw Unlocked a Zero-Click iOS AirDrop Attack Chain</a></li>
<li><a href="https://cybersecuritynews.com/zero-click-airdrop-attack/">Zero-Click AirDrop Attack Lets Hackers Take Over iPhones Even ...</a></li>
<li><a href="https://securityonline.info/airdrop-zero-click-exploit-cve-2026-114015/">AirDrop Zero-Click Exploit Demo Takes Over iPhone</a></li>

</ul>
</details>

**社区讨论**: 社区讨论突出了 iOS 易受此类攻击的担忧以及改进安全措施的需求。

**标签**: `#iOS Security`, `#AirDrop`, `#Vulnerability`, `#Exploit`, `#Security Research`

---

<a id="item-3"></a>
## [英伟达转型成为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 9.0/10

英伟达宣布战略转型，成为前沿 AI 模型公司，从产品销售转向芯片订阅模式，这是由黄仁勋透露的。 这一举措标志着 AI 行业的重大转变，可能改变 AI 硬件和软件开发格局，影响消费者和企业。 订阅模式涉及租赁芯片而不是销售，旨在提供持续的收入并确保持续访问最新的技术。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**背景**: 英伟达一直是 AI 硬件市场的领军者，以其 GPU 而闻名。前沿 AI 模型是推动 AI 能力边界的尖端 AI 模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/glossary/frontier-models/">What Are Frontier AI Models and How They Work - NVIDIA</a></li>
<li><a href="https://www.microsoft.com/en-us/ai/ai-101/what-is-a-frontier-model">What is a frontier model in AI? - Microsoft AI</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-a-frontier-model">What is a Frontier Model? - Stanford HAI</a></li>

</ul>
</details>

**社区讨论**: 社区讨论突出了与现有客户潜在冲突的担忧以及人才在 AI 行业中的重要性。

**标签**: `#Nvidia`, `#AI Industry`, `#Market Strategy`, `#Technology News`, `#AI Hardware`

---

<a id="item-4"></a>
## [新型血液检测一小时诊断四种疾病](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 9.0/10

一项突破性技术能够通过一滴血液在一小时内诊断包括癌症、阿尔茨海默病、帕金森病和多发硬化症在内的四种致命疾病。 这项技术有可能彻底改变疾病诊断，提供更快、更准确的结果，从而可能导致更早的干预和更好的患者预后。 该测试利用“Janus”微珠与血液中的外泌体结合，然后使用红外光谱分析以检测与疾病相关的特定生物标志物。

hackernews · giuliomagnifico · 12月24日 10:20 · [社区讨论](https://news.ycombinator.com/item?id=51035653)

**背景**: 疾病诊断领域随着纳米技术和光谱学等技术的进步而不断发展，这些技术能够对生物样本进行更精确和快速的分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.labmanager.com/one-drop-of-blood-many-diagnoses-infrared-spectroscopy-for-screening-health-32555">One Drop of Blood, Many Diagnoses: Infrared Spectroscopy for ...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论突出了人们对测试准确性的担忧，以及它可能颠覆现有诊断方法的潜力，一些用户质疑阿尔茨海默病等疾病的根本原因。

**标签**: `#Medical Technology`, `#Disease Diagnosis`, `#Health Innovation`, `#Blood Tests`, `#Research Breakthrough`

---

<a id="item-5"></a>
## [基于 Arm 的 Hackintosh 搭载 AMD RDNA3 GPU 的 Metal 驱动程序](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

发布了一份详细的指南，介绍了如何设置基于 Arm 的 Hackintosh，并使用专为 AMD RDNA3 GPU 设计的 Metal 驱动程序，为在非苹果硬件上运行 macOS 提供了一种新的方法。 这一进展对 Hackintosh 社区来说意义重大，因为它扩大了 macOS 与更广泛硬件的兼容性，可能为用户提供更多样化和经济实惠的解决方案。 指南中包含了 Metal 驱动程序的实现技术细节以及 AMD RDNA3 GPU 的具体要求，以确保在 Hackintosh 系统上获得最佳性能。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**背景**: Arm Hackintosh 是指使用 ARM 架构构建的计算机，可以运行 macOS，而 AMD RDNA3 GPU 是一款高性能的图形处理单元，专为游戏和专业应用设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=SitcZJtrxw4">End of Hackintosh ? Apple Silicon - Switch to ARM ! - YouTube</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro's lost potential</a></li>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>

</ul>
</details>

**社区讨论**: 社区评论反映了人们对这一技术成就的兴奋和赞赏，一些用户表达了对构建 Hackintosh 系统所面临的挑战的怀旧之情，以及随之而来的社区感。

**标签**: `#Hackintosh`, `#AMD RDNA3`, `#Metal Driver`, `#Arm`, `#Technical Guide`

---

<a id="item-6"></a>
## [荷兰法院下令 Meta 停止销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院因 Meta 智能眼镜引发的隐私担忧，下令停止其在荷兰的销售。 这一裁决凸显了科技公司面临的在创新与隐私法规之间平衡的挑战，并突显了公众对监控技术的日益担忧。 所涉及的智能眼镜内置摄像头和麦克风，可以记录和传输数据，引发了关于监控和数据保护的担忧。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: 智能眼镜是一种可穿戴技术，将智能手机的功能与传统眼镜结合在一起，通常具有抬头显示和捕捉图像和视频的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Smartglasses">Smartglasses - Wikipedia</a></li>
<li><a href="https://www.atlanticcouncil.org/dispatches/smart-glasses-are-the-blind-spot-in-us-privacy-law/">Smart glasses are the blind spot in US privacy law</a></li>
<li><a href="https://www.cnn.com/2026/11/12/tech/google-glasses-privacy-concerns">Google knows smart glasses have a privacy problem. Here ... - CNN</a></li>
<li><a href="https://www.edpb.europa.eu/news/edpb-publishes-statement-on-the-data-protection-challenges-of-smart-glasses_en">EDPB publishes statement on the data protection challenges of ...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论反映了人们对隐私和监控的担忧，一些人质疑禁止智能眼镜的广泛影响，而另一些人则支持法院的决定以保护个人隐私。

**标签**: `#Legal`, `#Meta`, `#Smart Glasses`, `#Privacy`, `#Technology`

---

<a id="item-7"></a>
## [亚马逊对孕妇工人的处理引发争议](https://rewirenewsgroup.com/2026/12/23/amazon-pregnant-workers-lawsuit/) ⭐️ 7.0/10

亚马逊因要求孕妇工人进行提举、搬运和劳累工作而面临诉讼，凸显了该公司对孕妇的处理方式，并引发了关于职场伦理和法律义务的讨论。 此案引发了关于职场中孕妇待遇的伦理和法律问题的关键讨论，不仅影响了亚马逊的员工，也影响了关于怀孕和就业权利的更广泛讨论。 诉讼声称亚马逊未能为孕妇提供合理的便利，如休息室休息和需要时坐下的选项，导致健康风险和歧视。

hackernews · DeepLogin · 12月24日 21:58 · [社区讨论](https://news.ycombinator.com/item?id=51043296)

**背景**: 《孕妇工作公平法》要求雇主对待受怀孕、分娩或相关医疗状况影响的工人与能力或无法工作相似的其他工人同等对待。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eeoc.gov/wysk/what-you-should-know-about-pregnant-workers-fairness-act">What You Should Know About the Pregnant Workers Fairness Act</a></li>
<li><a href="https://www.devinemillimet.com/recognizing-the-intersection-between-leave-and-reasonable-accommodation-obligations-for-pregnant-employees/">Recognizing the Intersection between Leave and Reasonable...</a></li>
<li><a href="https://www.tiktok.com/discover/what-are-pregnancy-work-restrictions">What Are Pregnancy Work Restrictions | TikTok</a></li>

</ul>
</details>

**社区讨论**: 社区评论反映了人们对亚马逊管理实践的担忧以及对政府和雇主在支持孕妇工人中所起作用的意见。

**标签**: `#workplace-ethics`, `#pregnancy-in-the-workplace`, `#legal-issues`, `#Amazon`, `#employee-relations`

---

<a id="item-8"></a>
## [使用 dbshare.town 共享 SQLite 数据库](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 7.0/10

由 Alex Garcia 创建的 dbshare.town 项目允许用户使用 AT 协议（Bluesky 也使用此协议）共享 SQLite 数据库。该服务与 Datasette Lite 集成，实现无需在 dbshare.town 服务器上托管文件即可轻松共享数据库。 这一发展对于使用 SQLite 和 Datasette 的开发者来说具有重要意义，因为它提供了一种安全高效地共享数据库的新方法。它也可能影响数据库共享和协作工具的更广泛生态系统。 与 Datasette Lite 的集成是一个显著特点，因为它允许在浏览器中直接探索和发布 SQLite 数据库。使用 AT 协议确保共享的数据库不会存储在 dbshare.town 的服务器上，增强了隐私和安全。

rss · Simon Willison · 12月24日 22:58

**背景**: SQLite 是一种轻量级数据库引擎，常用于移动和桌面应用程序。Datasette 是一个开源的数据探索和发布工具，通常与 SQLite 数据库一起使用。AT 协议是一个用于构建社交应用的开放源代码框架，允许互操作性和用户数据可移植性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol - Wikipedia</a></li>
<li><a href="https://atproto.com/guides/the-at-stack">The AT Stack - AT Protocol</a></li>
<li><a href="https://atproto.com/guides/overview">Protocol Overview - AT Protocol</a></li>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://qmetrics.net/datasette">Datasette : Explore and publish SQLite data as websites and APIs</a></li>
<li><a href="https://simonwillison.net/2026/Dec/9/dbshare-town/">dbshare . town publishes SQLite databases via AT Protocol and Bluesky</a></li>
<li><a href="https://ai-engineering.ikangai.com/articles/how-dbshare-town-stores-sqlite-databases-on-your-own-pds-and-what-its-scopes-all/">How dbshare . town stores SQLite databases on your own PDS, and...</a></li>
<li><a href="https://eng-atlas.dev/articles/11812">How dbshare . town Publishes SQLite Databases via AT Protocol...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论强调了开发者之间改进协作和数据共享的潜力。一些用户对使用 AT 协议的安全性表示了担忧，而其他人则赞扬了不在集中式服务器上存储数据的隐私优势。

**标签**: `#sqlite`, `#datasette`, `#datasette-lite`, `#database-sharing`, `#at-protocol`

---

<a id="item-9"></a>
## [圣诞夜国际空间站太空行走因连接器问题受阻](https://www.bbc.co.uk/news/articles/c6999rjzyrnlo?at_medium=RSS&at_campaign=rss) ⭐️ 7.0/10

在圣诞夜，国际空间站（ISS）的一次太空行走因冷却泵氨管上的连接器出现技术问题而中断。 这次中断凸显了维护国际空间站所面临的挑战，以及可靠系统对于太空任务的安全和功能的重要性。 这个“挑剔”的连接器阻止了宇航员断开四条氨管中的一条，而这四条氨管是外部主动热控制系统（EATCS）的一部分，该系统负责冷却空间站的太阳能板。

rss · BBC World News · 12月24日 20:54

**背景**: EATCS 是国际空间站的关键组件，旨在排除空间站系统产生的多余热量。氨因其高热导率和不可燃性而被用作冷却剂。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/External_Active_Thermal_Control_System">External Active Thermal Control System - Wikipedia</a></li>
<li><a href="https://www.space.com/21059-space-station-cooling-system-explained-infographic.html">International Space Station's Cooling System: How It Works ...</a></li>
<li><a href="https://sciencesensei.com/nasa-troubleshooting-space-station-thermal-system-issue/">ISS Cooling Loop B Shut Down — How Ammonia Keeps the Station ...</a></li>

</ul>
</details>

**标签**: `#Space Exploration`, `#International Space Station`, `#Astronauts`, `#Technical Challenges`, `#Spacewalk`

---

<a id="item-10"></a>
## [中美将贸易休战延长六个月](https://www.bbc.co.uk/news/articles/cwr55m6j35r9o?at_medium=RSS&at_campaign=rss) ⭐️ 7.0/10

美国和中国已同意将他们的贸易休战延长六个月，同时讨论加强美国对芯片的限制。 此次延长对全球贸易和技术具有重要意义，特别是对可能影响科技行业和国际关系的芯片限制产生影响。 此次延长发生在美国考虑对人工智能芯片出口实施更严格限制之际，这一举措受到了北京的批评。

rss · BBC World News · 12月24日 14:25

**背景**: 贸易休战是各国之间暂时停止贸易争端的协议。芯片限制是指对微芯片出口的限制，这是现代技术中至关重要的组件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://echosource.net/ai-chip-restrictions-explained/">AI Chip Restrictions : Essential 2026 Global Tech Guide</a></li>
<li><a href="https://www.aivasu.com/blog/us-ai-chip-restrictions-in-2026-what-india-s-technology-industry-needs-to-know">US AI Chip Restrictions 2026: What India Needs to Know</a></li>
<li><a href="https://aiunderstanding.org/learn/ai-export-controls-and-chip-restrictions">AI Export Controls and Chip Restrictions | AI Understanding</a></li>

</ul>
</details>

**社区讨论**: 社区讨论可能会集中在延长贸易休战对全球科技供应链的影响以及芯片限制的潜在长期影响。

**标签**: `#Trade Relations`, `#Technology Policy`, `#International Trade`, `#Chip Industry`, `#US-China Relations`

---

<a id="item-11"></a>
## [外国投资者持有法国 60%的债务](https://www.lemonde.fr/en/politics/article/2026/12/25/foreign-investors-now-hold-60-of-france-s-debt_6812335_5.html) ⭐️ 7.0/10

根据法国财政部债务管理机构的统计，目前外国投资者持有法国 60%的公共债务，这一比例自 2016 年以来未曾出现过。 这一变化突显了法国对外国投资的日益依赖，以及这可能对其金融稳定和经济政策产生的影响。 法国财政部债务管理机构负责管理国家的债务和金融风险，这一变化表明法国债务持有者的构成发生了重大变化。

rss · Le Monde English · 12月24日 23:59

**背景**: 公共债务是指政府的财务负债，通常以债券和其他证券的形式存在。它是衡量政府为运营和投资而借款的指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Government_debt">Government debt - Wikipedia</a></li>
<li><a href="https://www.aljazeera.com/news/2025/5/20/the-us-has-36-trillion-in-debt-what-does-that-mean-and-who-owns-it">The US has $36 trillion in debt . What does that mean, and... | Al Jazeera</a></li>
<li><a href="https://www.aft.gouv.fr/en/risk-management-organisation">Organisation | Agence France Trésor The French Treasury - Direction générale du Trésor Direction générale du Trésor - Wikipedia What Is the Agence France Trésor (AFT)? Our departments - Direction générale du Trésor Agence France Trésor — Wikipédia</a></li>

</ul>
</details>

**社区讨论**: 社区讨论突出了与高外国债务水平相关的潜在风险，以及需要采取平衡的经济政策。

**标签**: `#Economics`, `#Investment`, `#France`, `#Debt`, `#Finance`

---

<a id="item-12"></a>
## [国际空间站宇航员执行紧急太空行走](https://www.lemonde.fr/en/science/article/2026/12/24/iss-astronauts-take-christmas-eve-spacewalk-to-replace-failed-cooling-pump_6812269_10.html) ⭐️ 7.0/10

宇航员 Joshua Kutryk 和 Anil Menon 在国际空间站上执行太空行走，更换了故障的冷却泵，确保了空间站的安全和运行完整性。 这次太空行走对于维护国际空间站的运行状态至关重要，并突显了进行空间维护所需的技术专长。 宇航员更换了故障的氨冷却泵，这是空间站外部冷却回路的一部分，第二个回路正在正常运行。

rss · Le Monde English · 12月24日 22:27

**背景**: 国际空间站依赖氨冷却系统来调节温度，太空行走虽然罕见但对于维护任务至关重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Maintenance_of_the_International_Space_Station">Maintenance of the International Space Station - Wikipedia</a></li>
<li><a href="https://www.space.com/21059-space-station-cooling-system-explained-infographic.html">International Space Station's Cooling System : How It Works... | Space</a></li>
<li><a href="https://www.cbsnews.com/news/christmas-eve-spacewalk-space-station-cooling-system-repair/">NASA plans Christmas Eve spacewalk to repair critical space station...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论突出了宇航员的勇敢和太空探索的重要性，一些人表达了对空间站系统可靠性的担忧。

**标签**: `#Space Exploration`, `#ISS`, `#Spacewalk`, `#Astronauts`, `#Space Technology`

---

<a id="item-13"></a>
## [伊朗否认美国关于油轮在霍尔木兹海峡遭水雷袭击的说法](https://www.aljazeera.com/news/liveblog/2026/12/25/iran-war-live-us-says-iran-lying-about-tankers-hitting-mines-in-hormuz?traffic_source=rss) ⭐️ 7.0/10

伊朗报告称，在过去两天内，14 艘油轮在霍尔木兹海峡附近遭遇水雷袭击，而美国对此表示怀疑，称这些说法是假的。 这一事件可能加剧美国与伊朗之间的紧张关系，影响全球海上安全，并可能导致更广泛的地缘政治后果。 这一事件突显了该地区海军水雷的潜在威胁以及保持安全海上航线的重要性。

rss · Al Jazeera English · 12月25日 00:00

**背景**: 霍尔木兹海峡是全球海上贸易的重要水道，约有三分之一的世界石油通过该海峡。在该地区使用海军水雷对海上交通构成重大风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Strait_of_Hormuz">Strait of Hormuz - Wikipedia</a></li>
<li><a href="https://www.nytimes.com/2026/03/12/world/middleeast/strait-of-hormuz-iran-blockade-explained.html">What Is the Strait of Hormuz and Why Is Iran Blocking It ?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Naval_mine">Naval mine - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区讨论意见不一，一些人表达了对紧张局势升级的担忧，而另一些人则质疑报道的可信度。

**标签**: `#Geopolitics`, `#Maritime Security`, `#Iran`, `#Strait of Hormuz`, `#US-Iran Relations`

---