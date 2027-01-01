---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 23 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Rust 工具 nv-uefi-unlocker 声称经 UEFI 绕过链解锁 NVIDIA 显卡限制功能](#item-tech-news-1) ⭐️ 8.0/10
2. [River AI 发布 2.66T 参数开放权重基座模型 River-1-Base](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 发布：1.8 万亿参数循环 Transformer，训练细节罕见公开](#item-tech-news-3) ⭐️ 8.0/10
4. [unkernel：把真实 Linux 内核编译为 WebAssembly](#item-tech-news-4) ⭐️ 8.0/10
5. [agent-sprite-forge：用 AI 代理技能生成 2D 游戏美术与浏览器小游戏](#item-tech-news-5) ⭐️ 7.0/10
6. [Matt Pocock 开源个人 AI 编码代理技能集，登 GitHub 热门榜](#item-tech-news-6) ⭐️ 7.0/10
7. [开源 AI 渗透测试工具 Shannon 星标破 5.6 万，登上 GitHub 趋势榜](#item-tech-news-7) ⭐️ 7.0/10
8. [开源文档解析工具 MinerU 登上 GitHub 趋势榜](#item-tech-news-8) ⭐️ 7.0/10
9. [开源编排引擎 Hatchet 登上 GitHub 每日趋势榜](#item-tech-news-9) ⭐️ 7.0/10
10. [字节跳动开源 Agent 框架 deer-flow 登 GitHub 趋势榜,星标超 8.8 万](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenBMB 全模态模型 MiniCPM-o 登上 GitHub 趋势榜](#item-tech-news-11) ⭐️ 7.0/10
12. [Bryan Cantrill 发文探讨 AI 时代哪些职业得以存续](#item-tech-news-12) ⭐️ 7.0/10
13. [AI 审计科学论文引争议：诚实错误还是造假？](#item-tech-news-13) ⭐️ 7.0/10
14. [Claude Desktop 被指将明文聊天标题发送给第三方公司 Sift](#item-tech-news-14) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Rust 工具 nv-uefi-unlocker 声称经 UEFI 绕过链解锁 NVIDIA 显卡限制功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

GitHub 每日趋势榜上的 Rust 开源项目 physicsdolphin/nv-uefi-unlocker 声称能以 UEFI 预驱动的形式解锁 NVIDIA GeForce 显卡被固件限制的功能,包括 SS、Resizable BAR\(rebar\)与被屏蔽的 GPC/TPC 计算单元等,覆盖大多数 RTX 20/30/40 与 GTX 16 系列显卡,并支持 Windows、Linux、Hackintosh 及所有可 EFI 引导的系统。其技术路线是一条 Falcon 安全启动绕过链:SEC2 清除器 → FWSEC/WPR2 → 签名 Booter → 通用任意 PLM 攻击 falcgen-payload。该项目目前已获得 7,926 颗星,其中 1,774 颗来自单日,显示社区关注度极高。需要强调的是,上述解锁能力与效果均为仓库作者自行报告,目前没有独立测试或第三方确认。

github · physicsdolphin · 1月1日 03:40
{: .source-line}

**「技术背景」** NVIDIA 消费级显卡上的 ReBAR、GPC/TPC 等功能开关由 SEC2、FWSEC、签名 Booter 等签名固件环节执行,因此解锁需要绕过 Falcon 安全启动机制,而不是改一下驱动设置就能完成。该工具以 UEFI 预驱动形式在系统引导阶段运行;据项目相关介绍,使用者需要从自定义 EFI 介质引导、保持 Secure Boot 关闭或改用自签名证书,并且每次冷启动后都要重新执行一次解锁。项目当前最新稳定版为 v2.2.1,v2.3.0-rc6 之后的预发布版本已将 Turing 架构的整组 GPC 解锁纳入主线,由 gpc\_unlock 负责整行 GPC/PES 锁存、tpc\_unlock 独立控制 TPC 层。

**「潜在影响」** 对在 Windows 或 Linux 上运行 AI 工作负载的 GeForce 用户而言,该项目的宣传视频声称 NVIDIA 在 GTX 16/RTX 20/30/40 上人为限制了 FP32 累加 Tensor 算力,而此工具可在不刷写 VBIOS 的情况下释放最高 2.6 倍的 Tensor 性能——这一数字来自作者侧宣传,未经独立测试。项目安全文档另称其 V67 四次写入 payload 已通过回读校验,并在大多数 RTX 20/30/40 系列上完成验证;由于上述结果均出自作者一方,实际收益与风险需使用者自行评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li><a href="https://hotrepo.ai/physicsdolphin/nv-uefi-unlocker">physicsdolphin/nv-uefi-unlocker: Unlock GeForce tensor ...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/releases">Releases · physicsdolphin/nv-uefi-unlocker · GitHub</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/SECURITY.en.md">nv - uefi - unlocker / SECURITY .en.md at main...</a></li>
<li><a href="https://www.youtube.com/watch?v=aQ--epfzB2E">nv - uefi - unlocker : Free 2.6x NVIDIA RTX Unlock [2026] - YouTube</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#gpu`, `#uefi`, `#firmware-security`, `#rust`
{: .tag-line}

---

<a id="item-tech-news-2"></a>
### [River AI 发布 2.66T 参数开放权重基座模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布在 Hugging Face 上以开放权重形式发布基座模型 River-1-Base，声称其参数量达 2.66 万亿，并采用一条特殊许可条款：下游模型必须在名称中保留“River”。公司还提出一项交换方案，用户分享自己的模型使用轨迹（traces）即可免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash。该发布在 Hacker News 上引发热烈讨论（656 分、161 条评论），River AI 首席执行官 ibab 亲自参与答疑。不过，参数量与模型能力目前均来自公司自述，尚无独立评测或基准数据加以验证。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)
{: .source-line}

**「背景」** River-1-Base 是预训练基座检查点而非指令微调或对话模型，官方 Hugging Face 页面明确提示需自行微调后才能用于典型应用。据该页面，模型采用混合专家（MoE）架构，总参数 2.66T、每 token 激活 52.8B（稀疏度 50.4 倍），原生上下文长度 100 万 token，训练数据约 15.42T token，侧重代码、数学、科学与长文档；River AI 还称模型由四人团队在约 60 天内训练完成。权重于 2026 年 12 月 31 日发布，可下载、微调并在 River AI 云服务之外运行。

**「影响」** 考虑采用该模型的团队应先独立核实其规模与能力：Wikipedia 的开放权重条目显示，截至 2026 年 8 月，最大的开放权重模型包括 Moonshot AI 的 Kimi K3（2.8T）、阿里巴巴的 Qwen3.8（2.4T）和 DeepSeek 的 V4（1.6T），因此即便 2.66T 属实，“最大开放权重模型”的说法也未必成立。此外，许可证要求下游模型名称中保留“River”，基于它微调的产品无法完全改名，企业在品牌与合规层面需要先评估这一约束。

**「社区讨论」** River AI 首席执行官 ibab 在评论区开设问答。评论者态度分化：knhash 认为可以有意识地选择分享哪些模型轨迹来换取免费使用 Kimi 3.1 Pro 与 DeepSeek V4.1 Flash，是可接受的交易；potsandpans 则调侃应趁早下载权重，以免日后需要提交生物特征数据；nxtfari 赞赏保留“River”命名的条款能防止下游产品改名后来源无从追溯；simonw 则质疑 2.66T 是否真为现有最大的开放权重模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>
<li><a href="https://www.unite.ai/river-ai-says-four-person-team-built-river-1-base-in-roughly-60-days/">River AI Says Four-Person Team Built River-1-Base in Roughly ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#large-language-models`, `#model-licensing`, `#data-privacy`, `#AI-industry`
{: .tag-line}

---

<a id="item-tech-news-3"></a>
### [Grok 5 发布：1.8 万亿参数循环 Transformer，训练细节罕见公开](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

2026 年 12 月 31 日，SpaceX Super Intelligence（原 SpaceXSI，今年 10 月 12 日在服务条款中更名）发布 Grok 5，官方称其为 1.8 万亿参数的循环 transformer 模型，在 100 万亿 token 上训练，是首个采用其新 C++训练栈的模型，动用 22 万块 NVIDIA GPU、历时 11 天，训练期间 GB300 NVL72 机柜的中位功耗达到额定 136 千瓦的 86%。第三方 Artificial Analysis 给其打 60 分，与 Gemini 4 Neon 持平、略低于 OpenAI 和 Anthropic 的最强模型，但比 SpaceX 上一代最强的 Grok 4.7 高出 25 分；官方还宣称其在真实的 SpaceX 和 Tesla 工程基准上超过所有公开可用模型。同日，前 xAI 联合创始人 Igor Babuschkin 创办的 River 发布开放权重模型 River-1-Base（2.66 万亿总参数、528 亿激活参数、100 万上下文），由 4 人团队约 60 天完成，整个训练消耗约 138 万 GB300 GPU 小时、按每小时 5.45 美元的市场价计约合 750 万美元。上述训练与基准细节主要来自公告转述，所链接域名并非明显的官方厂商域名，真实性暂无法独立核实。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)
{: .source-line}

**「背景」** 循环 transformer（looped transformer）是当前前沿模型的重要架构路线：据 wccftech 报道，业界普遍认为 OpenAI 以 GPT-6 Astra 开启了前沿循环 transformer 浪潮，此后各代迭代均沿用这一设计。Grok 5 正是在该路线上把参数规模推至 1.8 万亿，并罕见地公开了训练 token 量、GPU 规模与功耗利用率等细节。

**「影响」** 对开发者而言，River-1-Base 已按开放权重许可在 Hugging Face 发布（约 5.32 TB），River 官方页面确认同时提供开放权重与 River API；但许可证要求任何下游模型名称中明确包含“River”，基于它微调或再分发的团队需注意这一命名约束。此外，该模型目前仅为 base 预训练版本，希望直接用于指令或对话场景的用户需等待 instruct 微调变体或其上线 OpenRouter。

**「社区讨论」** 评论中，GodelNumbering 注意到公告的训练速度图表显示 Grok 5（1.8 万亿参数）比 8 个月前的 Grok 4.5（1.5 万亿参数）训练快约 20 倍，认为这意味着任何拥有足够资源的公司都能更快地从零训练前沿模型。z3z1ma 则主张，在用户极易更换供应商的情况下，“坚决抵御严重危害而不拒绝网络安全、机器学习等正当工作”的安全姿态才是厂商真正的护城河。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/elon-musk-teases-1-8t-parameter-looped-grok-model-as-bill-ackman-says-he-wouldnt-bet-against-elon-on-any-aspect-of-his-business/">Elon Musk Teases 1 . 8 T- Parameter Looped Grok Model As Bill...</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>

</ul>
</details>

**标签**: `#artificial-intelligence`, `#large-language-models`, `#frontier-models`, `#machine-learning`, `#model-release`
{: .tag-line}

---

<a id="item-tech-news-4"></a>
### [unkernel：把真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

Simon Willison 介绍了 unkernel：一个由 Nitro、H3 和 UnJS 背后开发者 Pooya Parsa 打造的新项目，它把真实的 Linux 内核编译为 WebAssembly，系统调用由以原生 WASM 形式运行的内核直接处理，而不是像 v86 那样模拟整台计算机。该项目于 11 月发布，目前已可在浏览器中实际运行 Linux。配套的 unkernel-rs 提供 Rust 和 Python 包，通过 Wasmtime 运行 Linux 7.x 微型虚拟机；Willison 用一行 uv 命令实测，内核返回了 "Linux unkernel 7.3.4+ … aarch64 Linux" 的 uname 输出。他还提到 Steve Faulkner 的 computerplease 项目已借助 unkernel 在 Cloudflare Durable Objects 中运行成本极低的完整 Linux 机器，并认为它有望成为服务端代码的健壮沙箱。

rss · Simon Willison · 12月31日 23:47
{: .source-line}

**「背景：与 v86 的区别」** 此前在浏览器里运行 Linux 的代表性方案是 v86，Willison 本人曾试用过：它通过模拟整台计算机的硬件来引导系统，因此开销大、速度受限。unkernel 换了一条路径——内核本身被编译为 WASM 模块，系统调用无需经过硬件模拟层即可被直接处理，从而实现更小、更快的 Linux 运行机制。

**「实际影响」** unkernel 已可立即试用：npm 包内置 unkernel.wasm，下载过程中即可流式编译，并自动选择 Node 或浏览器入口 \[tool-2-3\]；第三方实测显示，在 Node 24（Apple M3 Pro）上不到一秒即可启动 Alpine Linux \[tool-2-2\]。同一内核 WASM 模块也开始被其他运行时复用，例如 unkernel\_beam 项目展示了从 Erlang 启动它 \[tool-2-1\]。对希望为服务端代码提供沙箱隔离的开发者，可以通过 uv 一行命令（uv run --with unkernel-rs …）直接体验基于 Wasmtime 的 Linux 7.x 微型虚拟机。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/benoitc/unkernel_beam">GitHub - benoitc/ unkernel _beam: Boot unkernel , Linux compiled to...</a></li>
<li><a href="https://techaiwire.com/articles/unkernel-linux-kernel-webassembly-hands-on-test/">Unkernel: Linux kernel in WebAssembly, tested on Node 24</a></li>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux-kernel`, `#virtualization`, `#sandboxing`, `#wasmtime`
{: .tag-line}

---

<a id="item-tech-news-5"></a>
### [agent-sprite-forge：用 AI 代理技能生成 2D 游戏美术与浏览器小游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

Python 开源仓库 0x0funky/agent-sprite-forge 登上 GitHub 每日趋势榜：它提供一组 AI 代理技能，可将自然语言请求转换为 2D 游戏美术，包括角色、动作、地图，以及现在可直接在浏览器中游玩的完整游戏。该仓库目前累计 16,050 颗星，今日新增 1,260 颗，社区关注度上升明显。项目以"技能"（skills）形式分发，定位是让 AI 编码代理获得生成 2D 美术与小游戏的能力；不过目前的热度数据本身尚不能证明其技术深度或生产环境成熟度。

github · 0x0funky · 1月1日 03:40
{: .source-line}

**「背景」** 这里的"技能"指可安装到 Claude Code、Codex、Grok 和 Antigravity 等 AI 编码代理中的扩展包，用于让代理获得额外的生成能力。该项目在 skills.sh 上列有 5 个技能，包括 generate2dsprite、generate2dmap 和 video2dsprite，可通过 \`npx skills add 0x0funky/agent-sprite-forge\` 安装。其发布说明描述的工作流是：用户确认一张生成的角色静帧后，工具会将其扩展为游戏所需的各个动作，逐一对齐、循环或重新计时并完成导出。

**「实际影响」** 对使用 Claude Code、Codex 或 Grok 的独立游戏与 game jam 开发者而言，该项目意味着可以从一张静帧得到成套、风格一致的可动画 2D 角色、特效与地图，而无需逐帧手绘。需要注意兼容性：这些技能是为特定代理设计的，仓库页面列明支持 Claude Code、Codex、Grok 和 Antigravity，使用其他代理工具的开发者可能无法直接套用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn...</a></li>
<li><a href="https://www.skills.sh/0x0funky/agent-sprite-forge">0x0funky/agent-sprite-forge — Agent skills</a></li>
<li><a href="https://github.com/0x0funky/agent-sprite-forge/releases">Releases · 0x0funky/agent-sprite-forge · GitHub</a></li>
<li><a href="https://www.morelime2.com/use-cases/agent-sprite-forge">Agent Sprite Forge : What It Does, Setup &amp; Verdict</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#generative-ai`, `#game-development`, `#open-source`, `#python`
{: .tag-line}

---

<a id="item-tech-news-6"></a>
### [Matt Pocock 开源个人 AI 编码代理技能集，登 GitHub 热门榜](https://github.com/mattpocock/skills) ⭐️ 7.0/10

知名开发者教育者 Matt Pocock 的开源仓库 mattpocock/skills 登上 GitHub 每日热门榜：仓库主打“Skills for Real Engineers”，内容直接来自他个人 .agents 目录、供 AI 编码代理在真实软件工程中使用的“技能”配置文件，以 Shell 编写。截至目前该仓库累计获得 363,698 颗星，单日新增 1,489 颗。这是已经可以直接取用的资源集合，而非新框架或工具的发布公告；其热度反映的是为 AI 代理整理指令与工作流这一实践的流行，本身并不构成技术突破。

github · mattpocock · 1月1日 03:40
{: .source-line}

**「背景」** 所谓“代理技能”，指为 AI 编码代理预先整理的指令与工作流文件；作者 Matt Pocock 是知名的 TypeScript 教育者，此前以 Total TypeScript 等教学内容为人所知。他在仓库中说明，这些是“每天用来做真实工程——而非 vibe coding”的个人配置，并批评 GSD、BMAD、Spec-Kit 等试图接管整个开发流程的方法“夺走你的控制权，让流程中的 bug 难以排查”。仓库现有 58 个技能，包括让代理在动手构建前先提出澄清问题的 grill-me，以及 grill-with-docs、improve-codebase-architecture 等，可通过 \`npx skills add mattpocock/skills\` 安装到 Claude Code、Cursor 等代理中。

**「影响」** 对正在配置 AI 编码代理的工程师而言，这类技能文件遵循 Anthropic 设计的 SKILL.md 格式：每个技能是一个包含 SKILL.md 指令文件、可选可执行脚本和按需加载参考资料的文件夹。同类精选集合也在同步涌现，例如 addyosmani/agent-skills 提供 26 个可移植的 SKILL.md 工作流，称其可用于各种集成，动机是 AI 代理默认走最短路径、容易跳过规范、测试与安全审查——工程师因此可以直接采用社区维护的技能文件，而不必从零编写自己的代理指令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/mattpocock/skills">GitHub - mattpocock/skills: Skills for Real Engineers ...</a></li>
<li><a href="https://github.com/mattpocock">mattpocock (Matt Pocock) · GitHub mattpocock/skills — Agent skills mattpocock — Agent skills mattpocock/skills Agent Skills on GitHub | SkillsMP mattpocock’s gists · GitHub skills by mattpocock | AskOpenSource</a></li>
<li><a href="https://www.skills.sh/mattpocock/skills">mattpocock/skills — Agent skills</a></li>
<li><a href="https://github.com/addyosmani/agent-skills">addyosmani/ agent - skills : Production-grade engineering skills for AI ...</a></li>
<li><a href="https://medium.com/@denodell/the-great-agent-skills-land-grab-48f705bdd49e">The Great Agent Skills Land Grab. Like many developers... | Medium</a></li>

</ul>
</details>

**标签**: `#ai-coding-agents`, `#developer-tools`, `#prompt-engineering`, `#open-source`, `#developer-productivity`
{: .tag-line}

---

<a id="item-tech-news-7"></a>
### [开源 AI 渗透测试工具 Shannon 星标破 5.6 万，登上 GitHub 趋势榜](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ/shannon 是一个以 TypeScript 编写的开源 AI 渗透测试工具，现已登上 GitHub 每日趋势榜，星标数约 56,047，今日新增 207 个。据仓库自述，它通过分析项目源代码识别攻击向量，并对 Web 应用和 API 执行真实漏洞利用，以在漏洞进入生产环境前加以证实。上述核心能力为项目方自行描述，目前尚无独立的技术评测或采用规模数据；其星标规模与趋势榜位置反映出社区关注度较高，但实际效果仍待验证。

github · KeygraphHQ · 1月1日 03:40
{: .source-line}

**「背景」** Shannon 由 Keygraph 团队开发，定位为面向 Web 应用及其底层 API 的自主式 AI 渗透测试工具，其做法是将源代码分析与对运行中应用的实际利用执行相结合。Keygraph 同时运营一个面向企业的持续代理式渗透测试平台，Shannon 是与之对应的开源项目。

**「影响」** 据 gopher.security 的报道，Shannon 在 OWASP crAPI 测试中识别出超过 15 个高危及严重漏洞，并在 XBOW 基准上取得 96.15% 的成功率，不过这些数字来自基准测试结果，尚非独立验证。由于该工具会执行真实漏洞利用，安全团队和开发者在采用时应将其限制在隔离的测试或预发布环境中运行，避免直接指向生产系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ/shannon: Shannon is an AI pentester for ...</a></li>
<li><a href="https://github.com/KeygraphHQ">Keygraph · GitHub</a></li>
<li><a href="https://www.gopher.security/news/shannon-autonomous-ai-tool-for-effective-penetration-testing">Shannon : Autonomous AI Tool for Effective Penetration Testing</a></li>

</ul>
</details>

**标签**: `#security`, `#AI agents`, `#penetration-testing`, `#open-source`, `#developer-tools`
{: .tag-line}

---

<a id="item-tech-news-8"></a>
### [开源文档解析工具 MinerU 登上 GitHub 趋势榜](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

开源 Python 工具 MinerU 登上 2027 年 1 月 1 日的 GitHub 每日趋势榜，单日新增 968 颗星，总星数达到 90,664。该工具将 PDF、Office 文档等复杂文件转换为面向大语言模型的 Markdown 或 JSON，供 RAG 与智能体（agentic）工作流直接使用。需要指出的是，这次上榜反映的是既有项目的持续热度，而非新版本发布——MinerU 已是文档解析领域较为成熟的工具，而非新发布的产品。

github · opendatalab · 1月1日 03:40
{: .source-line}

**「背景」** 构建 RAG 或智能体应用时，PDF 等复杂版式文档无法直接作为大语言模型的输入，需要先经过解析和结构化处理，MinerU 正是完成这一前置环节的工具。它支持解析 PDF、OFD、Microsoft Office、WPS Office、OpenDocument、Apple iWork、LaTeX、EPUB 及网页文档，可对扫描件和文档图像执行 OCR，并输出 Markdown 或结构化 JSON。项目维护活跃，最新版本 4.4.5 于 2026 年 12 月 12 日发布，2026 年内累计发布了 73 个版本。

**「影响」** 对需要为 RAG 或智能体流水线处理文档的开发团队而言，MinerU 已是与 Docling、Marker 并列的主要开源 PDF 解析选项之一，第三方评测通常围绕表格、公式、扫描件、多栏排版、中日韩文字处理，以及许可证和显存占用等维度对三者进行比较。选型时可直接参考 OmniDocBench（覆盖 1651 页 PDF、10 种文档类型、5 种版式和 5 种语言）等公开基准，并结合许可证与硬件条件做取舍；MinerU 官方的 MinerU2.5-Pro-2605-1.2B 模型在 5 个表格基准的评测中领先，较第二名高出 1.39 分，其在 OmniDocBench 上的表格 TEDS 较原版 MinerU 提升 5.54 分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/opendatalab/MinerU">opendatalab / MinerU : Transforms complex documents like PDFs and...</a></li>
<li><a href="https://shadowgraph.io/opendatalab/MinerU">opendatalab / MinerU : Transforms complex… — Shadowgraph</a></li>
<li><a href="https://www.youtube.com/watch?v=8RxT5jTcemY">Docling vs Marker vs MinerU : The Real Open-Source PDF Parser ...</a></li>
<li><a href="https://github.com/opendatalab/OmniDocBench">GitHub - opendatalab/ OmniDocBench : [CVPR 2025]...</a></li>
<li><a href="https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B">opendatalab/ MinerU 2.5-Pro-2605-1.2B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#document-parsing`, `#llm-tools`, `#open-source`, `#pdf-conversion`, `#agentic-workflows`
{: .tag-line}

---

<a id="item-tech-news-9"></a>
### [开源编排引擎 Hatchet 登上 GitHub 每日趋势榜](https://github.com/hatchet-dev/hatchet) ⭐️ 7.0/10

用 Go 编写的开源编排引擎 Hatchet\(hatchet-dev/hatchet\)登上 GitHub 每日趋势榜,项目定位为面向后台任务、AI 代理和持久化工作流\(durable workflows\)的编排引擎。截至榜单统计,该仓库累计获得 8,804 颗星,单日新增 35 颗星。此次榜单信息仅包含项目描述、编程语言和星数,未附带版本发布、基准测试或其他技术细节,项目的实际能力仍需以其官方文档和代码为准。

github · hatchet-dev · 1月1日 03:40
{: .source-line}

**「背景」** 持久化工作流引擎负责在任务失败或进程重启后恢复执行状态,是运行后台任务和编排 AI 代理时常用的一类基础设施。据 Hatchet 官方仓库与官网介绍,该平台支持以 Python、TypeScript、Go 和 Ruby 编写的应用,既可通过托管服务 Hatchet Cloud 使用,也支持自行部署;第三方收录站点则将其列为采用 MIT 许可证的开源项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/hatchet-dev/hatchet">GitHub - hatchet - dev / hatchet : 🪓 An orchestration engine for...</a></li>
<li><a href="https://agentrank.store/agents/hatchet/">hatchet : Open-Source AI Agent Framework, Stars &amp; Alternatives</a></li>

</ul>
</details>

**标签**: `#task-orchestration`, `#durable-workflows`, `#ai-agents`, `#go`, `#open-source`
{: .tag-line}

---

<a id="item-tech-news-10"></a>
### [字节跳动开源 Agent 框架 deer-flow 登 GitHub 趋势榜,星标超 8.8 万](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

字节跳动开源的 deer-flow 正在 GitHub 趋势榜上持续走高,累计星标已达 88,353,单日新增 376。该项目以 Python 编写,定位为长时程“SuperAgent”框架\(harness\),可执行研究、编码与内容创作任务,依托沙箱、记忆、工具、技能、子代理和消息网关处理耗时从几分钟到数小时不等的任务。需要指出的是,本次榜单信息仅包含项目描述与星标数据,未附带版本发布说明、基准测试或技术深挖,上述能力描述来自项目自身的简介。

github · bytedance · 1月1日 03:40
{: .source-line}

**「背景」** 据项目页面介绍,deer-flow 构建在 LangGraph 与 LangChain 之上,开箱即用地提供文件系统、记忆、技能和沙箱感知执行,并能规划、派生子代理来完成复杂的多步骤任务。一篇第三方分析称,该项目最初是一个深度研究\(deep research\)框架,后来演化为通用的 Agent 运行时。

**「影响」** 由于 deer-flow 完全开源且以 Python 实现,构建 Agent 系统的团队可以直接克隆仓库进行自托管或二次开发,把其中的沙箱、记忆和子代理机制作为参考实现;但本次榜单未附带发布说明或性能数据,实际能力需以仓库文档为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/bytedance/deer-flow">GitHub - bytedance/deer-flow: An open-source long-horizon ...</a></li>
<li><a href="https://oss.vstorm.co/blog/bytedance-deer-flow-open-source-superagent-harness/">ByteDance Deer - Flow : Open - Source SuperAgent Harness</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#open-source`, `#llm`, `#python`, `#bytedance`
{: .tag-line}

---

<a id="item-tech-news-11"></a>
### [OpenBMB 全模态模型 MiniCPM-o 登上 GitHub 趋势榜](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 7.0/10

OpenBMB 的开源项目 MiniCPM-o 近期登上 GitHub 每日趋势榜，目前累计获得 28,093 颗星，单日新增 213 颗星。该项目以 Python 编写，定位为全模态（omni-modal）模型，按其官方描述可在"看、听、说"的同时进行思考和行动，整合视觉、语音、推理与行动能力。需要说明的是，趋势页本身仅提供项目简介和星标数据，未附带基准测试或技术细节，模型的具体性能仍需以官方文档和独立评测为准。

github · OpenBMB · 1月1日 03:40
{: .source-line}

**「背景」** MiniCPM-o 隶属 OpenBMB 的小型多模态模型系列：前作 MiniCPM-V 主打在本地设备上"看、听并交互"，官方宣称其 9B 参数版本的视觉能力接近 Gemini 2.5 Flash、视觉理解超越 GPT-4o 与 Gemini 2.0 Pro（均为厂商口径，而非独立评测结果）。系列中的 MiniCPM-o 2.6 曾以"视觉、语音对标 GPT-4o"为定位，采用由 ChatTTS 初始化的轻量自回归语音解码器来联合建模语音嵌入、文本与音频 token。后续的 MiniCPM-o 4.5 则面向实时全双工全模态交互方向迭代。

**「影响」** 由于 MiniCPM-o 以开源 Python 项目形式发布，开发者可以克隆仓库获取代码，在本地部署或针对自有场景微调，而不必依赖闭源 API。有意采用者在选型前应查阅仓库文档，确认运行所需的硬件条件与许可条款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/OpenBMB/MiniCPM-V">GitHub - OpenBMB / MiniCPM -V: See, hear, and interact on your local...</a></li>
<li><a href="https://openbmb.vercel.app/minicpm-o-2-6-en">MiniCPM - o 2.6: A GPT - 4 o Level MLLM for Vision , Speech , and...</a></li>
<li><a href="https://huggingface.co/openbmb/MiniCPM-o-5_5">openbmb / MiniCPM - o -5_5 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#multimodal AI`, `#open source`, `#large language models`, `#speech`, `#computer vision`
{: .tag-line}

---

<a id="item-tech-news-12"></a>
### [Bryan Cantrill 发文探讨 AI 时代哪些职业得以存续](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

系统软件工程师 Bryan Cantrill 于 2026 年 12 月 31 日在其个人博客发表评论文章《What Do People Do All Day?》,探讨在技术与 AI 重塑工作的过程中,哪些职业会消失、哪些会存续。在文中讨论的五个职业里,他称房地产经纪人可能是“最令人意外的幸存者”:尽管其房源信息垄断早在数十年前就被打破,这一职业仍因信息之外的作用\(如可信赖的人类专家居中协调交易\)而延续。这是一篇个人评论,并非产品发布或实测数据;据 Hacker News 页面统计,该文获得 255 分和 217 条评论,引发了关于自动化对就业影响的活跃讨论。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)
{: .source-line}

**「背景」** 文章标题化用 Richard Scarry 的经典儿童绘本《What Do People Do All Day?》,该书以图文形式向几代读者展示各种职业的日常运作。作者 Bryan Cantrill 以系统软件领域的工作闻名,本文是他发表于个人博客的一篇评论性文章。

**「社区讨论」** 评论区的分歧集中在文章的论证力度:有读者表示喜欢该文,但认为它“提出了问题却没有回答”,并对房地产经纪人一例的处理提出异议;另一位读者则认为“所有工作都会被淘汰”并不可信,但“未来五年内约四分之一的计算机相关岗位消失”的说法更为可信。这些均为评论者的个人判断,而非已验证的预测。

**标签**: `#future-of-work`, `#artificial-intelligence`, `#tech-industry`, `#essay`, `#labor-market`
{: .tag-line}

---

<a id="item-tech-news-13"></a>
### [AI 审计科学论文引争议：诚实错误还是造假？](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《科学》杂志（Science）发文审视了一种正在兴起的做法：用 AI 系统审计已发表的科学论文，自动标记潜在的错误与造假。文章指出，这类自动化审查带来一系列未解问题，包括标记结果的准确性、被质疑作者能否获得正当程序，以及自动化审查的能力边界。对研究者、期刊和科研诚信机构而言，论文发表后的部分审查工作正交给算法，而其准确性与公正性仍是争论焦点，“诚实错误”与蓄意造假之间如何界定是核心问题之一。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)
{: .source-line}

**「背景」** 长期以来，已发表论文的错误与造假主要依靠同行评审、读者事后质疑和撤稿机制来处理，过程缓慢且依赖人工。据外部报道，2026 年 12 月，初创公司 Blacklight Science 发布了一项覆盖超过 100 万篇科学论文的 AI 审计结果，用于检测潜在造假——此类大规模自动化审查正是本文讨论的背景。

**「影响」** 对投稿作者而言，AI 筛查已进入实际出版流程：据 Retraction Watch 2024 年 3 月报道，数百本 Wiley 期刊中多达七分之一的投稿显示出论文工厂活动的迹象，Wiley 的论文工厂检测服务定位为用 AI 工具辅助人工诚信审查；另有行业观察称，多家期刊已在同行评审前用 AI 预筛投稿。在标记准确性与申诉规则尚不明确的情况下，作者为方法学决策保留可核查的依据、准备回应算法标记，正成为实际需要。

**「社区讨论」** 评论区的核心分歧在于 AI 审查的定位：hodgehog11 认为 AI 审计应作为专家核查错误的辅助工具，因为严格的检查器往往分不清方法论选择、诚实的叙事性写作与真正的错误；rogerrogerr 则称这可能是“迄今所见 AI 做过的最积极的事”，并把不可靠结果归因于“不发表就出局”的激励扭曲。另有评论者转述一位《柳叶刀》前主编“约半数已发表论文不可靠”的估计，还有人回忆 2000 至 2010 年代计算机体系结构领域普遍存在未经验证的模拟器结果、业界开会时干脆跳过实验部分——这些均属个人观点或经验之谈，而非已核实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.naturalnews.com/2026-12-29-ai-is-dismantling-science-journal-fraud.html">AI Is Dismantling Science Journal Fraud — And the Establishment...</a></li>
<li><a href="https://manusights.com/blog/journals-using-ai-submission-screening">Journals Using AI Submission Screening (2026)</a></li>
<li><a href="https://retractionwatch.com/2024/03/14/up-to-one-in-seven-of-submissions-to-hundreds-of-wiley-journals-show-signs-of-paper-mill-activity/">Up to one in seven submissions to hundreds of Wiley journals ...</a></li>

</ul>
</details>

**标签**: `#AI applications`, `#scientific integrity`, `#peer review`, `#reproducibility`, `#research fraud`
{: .tag-line}

---

<a id="item-tech-news-14"></a>
### [Claude Desktop 被指将明文聊天标题发送给第三方公司 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一位研究者（David Bellamy）通过分析自己 Mac 的本地缓存声称，Claude Desktop 在数百次后台请求中，经由 Anthropic 子域名 s-cdn.anthropic.com 将其 Claude 账户 ID、详细的硬件指纹、具体聊天 URL 以及私人对话的明文标题（包括涉及个人健康查询的内容）发送给了第三方欺诈检测公司 Sift，而该子域名被指伪装成 Anthropic 自有资源以掩盖真实流向。据 Tom's Hardware 的报道，相关遥测据称对企业客户没有任何豁免。目前这些证据主要来自这位研究者的单一分析及媒体对其发现的转述，所提供的材料中未包含 Anthropic 的官方回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)
{: .source-line}

**「背景」** Sift 是一家面向企业客户的第三方欺诈检测服务商，商家利用设备指纹和风险信号来识别可疑账户或交易。理解这则新闻的背景概念是“伪装子域名”：相关请求虽然发往 Anthropic 自有的 s-cdn.anthropic.com，但据称实际数据接收方是外部的 Sift，用户难以从域名本身判断数据的真实流向。

**「影响与应对」** 关注此问题的用户可查阅 Anthropic 的官方文档，其中列出了 Claude Desktop 的遥测内容，并说明如何关闭遥测及其他连接。另据 ZeroHedge 援引开发者 Priyesh 的测试，较新版本的 Claude 已不再向 Sift 发送聊天标题，但账户 ID 和设备信息仍会被上报，因此用户应更新客户端并检查遥测设置，而仍运行旧版本的企业环境可能继续暴露对话标题等元数据。

**「社区讨论」** 最有用的补充来自一位自称曾在 Sift 工作的评论者（dmarcantonio），他解释 Sift 属于欺诈预防服务——付费客户设定欺诈标记阈值，触发后进行额外的身份验证——并提到公司已弃用“Sift Science”这一旧名，以此说明其性质不同于广告追踪。其他评论者则表达了强烈不满，例如 r\_lee 质疑明文发送包含个人健康查询的私人对话标题如何能被辩护，并猜测 Claude Code 的二进制文件中可能存在类似遥测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude .ai Documentation</a></li>
<li><a href="https://www.zerohedge.com/ai/ai-spyware-fiasco-explodes-anthropic-sued-over-claudes-secret-scanner-and-now-chatgpt-caught">AI Spyware Fiasco Explodes: Anthropic Sued Over Claude &#x27;s Secret...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#claude`, `#security`, `#ai-industry`
{: .tag-line}

---
{% endraw %}
