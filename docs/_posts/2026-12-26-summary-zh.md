---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 10 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [Freenet 1.0 发布](#item-tech-news-1) ⭐️ 8.0/10
2. [Firefox 桌面正式版全面启用 Happy Eyeballs v3](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Freenet 1.0 发布](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

去中心化抗审查网络项目 Freenet 的创始人 Ian Clarke 于 2026 年 12 月 25 日发布了 Freenet 1.0。该版本使用 Rust 语言进行了完全重写，并结合了 WebAssembly 合约与点对点状态架构，旨在让开发者无需中央服务器即可构建实时的交互式网页应用。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 早期的同名去中心化项目由 Ian Clarke 于 2000 年代初创建，其旧有的 Java 代码库后来更名为 Hyphanet，而该项目后续演进出的新架构则转向了 Rust 重写。

**「影响」** 部分早期用户在测试时发现该软件在卸载过程中较为繁琐，不仅后台服务难以彻底关闭，还会残留由 root 拥有的符号链接，需要手动清理。

**「社区讨论」** Hacker News 上的评论者指出，内容消费者与内容创作者的匿名性需求大不相同，同时也有讨论认为该项目在强匿名性与可用性之间仍面临挑战。

**标签**: `#networking`, `#rust`, `#open source`, `#decentralization`, `#security`

---

<a id="item-tech-news-2"></a>
### [Firefox 桌面正式版全面启用 Happy Eyeballs v3](https://datatracker.ietf.org/meeting/125/materials/slides-125-happy-hev3-in-firefox-00) ⭐️ 7.0/10

Mozilla 工程师宣布，自 2026 年 3 月的 IETF 125 会议以来，Happy Eyeballs v3 已在所有 Firefox 桌面正式版中启用。基于 A/B 测试数据，该功能在各个百分位上均提升了首次内容绘制（FCP）性能，其中中位数提升 2.4%（减少 16 毫秒），P99 分位提升 2.6%（减少 231 毫秒）。此外，它会尝试所有已知的连接选项并优先选择最快者，从而增强了浏览器的整体连接鲁棒性。

hackernews · doodlesdev · 12月26日 06:49 · [社区讨论](https://news.ycombinator.com/item?id=51058181)

**「背景」** Happy Eyeballs（又称快速回退）是 IETF 发布的一项算法，旨在通过同时尝试 IPv4 和 IPv6 连接来改善双栈应用的响应速度，并减轻 IPv6 网络故障或配置错误对用户造成的影响。

**「影响」** Firefox 桌面版用户在访问支持双栈的网络服务时将获得更低的延迟和更高的连接成功率，尤其是在 IPv6 环境不稳定的情况下体验改善更为明显。

**「社区讨论」** 评论区对此技术的原理进行了科普，Mozilla 的作者也出面解答了关于该功能在浏览器正式版中的部署进展及性能提升的数据细节。

**标签**: `#networking`, `#firefox`, `#ipv6`, `#performance`

---
{% endraw %}
