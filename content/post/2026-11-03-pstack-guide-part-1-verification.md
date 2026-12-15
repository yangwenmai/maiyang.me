---
title: 'pstack 完全指南（一）：验证就是你需要的一切'
keywords: pstack, Lauren Tan, poteto, verification, 验证 skill, Feature Map, Cloud Agents, poteto-mode, Cursor, Grok Bot, Build the Lever
date: 2026-11-03T11:00:00+08:00
lastmod: 2026-11-03T16:30:00+08:00
draft: true
description: 'Lauren Tan（@poteto）《The Complete Guide to pstack》第一篇的中文全译。她说工具箱里最关键的是一个高质量的验证 skill：让 agent 自己验证自己的活。'
categories: [AI]
genre: notes
tags: ["AI", "pstack", "Lauren Tan", "Agent Skills", "Cursor"]
comments: true
author: MaiYang
---

> 本文译自 Lauren Tan（[@poteto](https://x.com/poteto)）的 [The Complete Guide to pstack Pt. 1](https://x.com/poteto/status/2094457600259842065)，原文发于 2026 年 9 月 1 日。文中的「我」是原作者，示例和代码保持原文，原文配图没有搬运。
>
> 第二篇：[pstack 完全指南（二）：怎么监督一个比你聪明的人](/post/2026-11-03-pstack-guide-part-2-planning/)。
>
> 我另外用自己的 iOS 应用 CastMind 对照这一篇写了一个版本：[pstack 指南（一）CastMind 实践版](/post/2026-11-03-pstack-guide-part-1-castmind/)。

这个系列里，我会讲我怎么用 [pstack](https://x.ai/bot/plugin/9717366)。它是我个人做严谨工程的一套 skills。靠它，我每个月能有把握地往生产环境合 2000 个 PR。

我以前从不在意自己写了多少行代码、合了多少个 PR。没有 agent 的年代，没人在乎这个，也确实不该在乎：产出多不等于质量高，也不等于用户能看到什么结果。它就是个虚荣指标。

但做 pstack 的过程中我发现，量是重要的。前提是有了 agent 之后，你还能守住甚至提高产品质量。

举个例子。大约两个月前我开始做 Grok [@Bot](https://x.com/Bot)，那时它还很早期，代码库很新，但已经在长。之后团队越来越大，现在每天有几百个 PR 合进 Grok Bot 的代码库。靠 pstack，我一边不停地看代码、重构、加新的 lint 和检查，一边做功能，让所有人的代码质量都保持在高水平。

> 原文这里嵌了她之前的两条帖子：[every team needs a gardener](https://x.com/poteto/status/2090546476464451907)（每个团队都需要一个园丁）和 [organic architecture](https://x.com/poteto/status/2078527882499150286)。

给 Grok Bot 当「园丁」和维护者，这件事只有靠 pstack 才做得到。原型做出来之后，我们早期势头很猛，很多人加入团队。我抓住了一个关键窗口：在代码库一边被搭建、一边被扩展、还不能停机的情况下，把整个代码库重构成一个地基扎实的样子。不管多少工程师（更重要的是，多少非工程师）往里贡献，它都能保持高质量、能扩展。

这些活要求我在 Grok Bot 还在建的时候，就去重构和改进它的地基。只有地基跟得上贡献的速度，这件事才做得成。

（原文配图说明：Grok Bot 是市面上最高效、性能最好的 AI 桌面应用之一。）

证据就是 Grok Bot 本身。接下来几周，我会把用 pstack 构建和维护一个高质量应用需要知道的东西，全部讲给你。

## 第一部分：验证就是你需要的一切

工具箱里最关键的 skill，是一个高质量的验证 skill。它重要到我更愿意把它当成关键基础设施，而不「只是」一个 skill。好的验证 skill 会放大整个团队的产出，包括非工程师。做得好，整个团队的产出能翻 100 到 1000 倍。

如果你不熟悉这个词：*验证*（verification）指的是 agent 能验证自己的活。它能一直做下去，直到把任务做成，因为它自己就能把这一圈跑完，不用你在中间当瓶颈。想知道我怎么给 Cursor 做出第一个验证 skill，可以看我之前那篇 [*Loops You Can Trust*](https://x.com/poteto/status/2069824386283319343)。

## 一起来做一个验证 skill

先装好 pstack，然后运行 [/create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)。

我也推荐把 [Dr Eggbot](https://x.ai/bot/93gOz3op1UQdBdbekQFLK) 加进你的 bot 阵容。它是我做的、专门帮你做出高质量 bot 的 bot，随 pstack 一起发布。它会教写代码的 bot 怎么用 pstack，也能用同样的严谨程度做出不写代码的 bot。

你可以让 Dr Eggbot 帮你建一个工程师 bot，再让这个 bot 运行 /create-verification-skill，并设一个每天跑一次 /maintain-verification-skill 的日常任务。

趁它在跑，我们来看看这个 skill 做了什么，以及它是怎么帮你做出一个高质量验证 skill 的。

我把我们做 Grok Bot 和 Cursor 时用的所有验证 skill，提炼成了这一个，算是一个元 skill（meta-skill）。它教你的 agent 怎么给你自己的应用做一个高质量的验证 skill。

技术栈的选择在这里就很重要了。比如你用 Electron 或者做 Web 应用，就能用上 JS 生态里丰富的调试工具。像 [Chrome DevTools Protocol（CDP）](https://chromedevtools.github.io/devtools-protocol/)，能让你用上浏览器开发者工具里的同一套能力。如果做 iOS 应用，就用模拟器。

理想情况下，你要能和应用交互、调试它、抓性能 trace，以及用上你平时手写这个应用时会用的所有调试和开发工具。如果你没有一个功能丰富的运行时可用，可能就得让 agent 帮你造工具（比如用 lldb，或者写一个在开发环境里作为 sidecar 运行的包），或者就用你手上现有的。

我个人觉得 agent 的自我验证重要到这个程度：我真心建议你自己造一套丰富的调试工具，甚至换一个技术栈，来换取不公平的优势和极高的生产力。

前面说过，让 agent 能验证自己的活，组织里每个人就都能贡献，并确认自己的改动真的能用。你的技术栈越难调试、越难控制，就越难高效地用 agent。

### 让它可复现

pstack 有一条原则叫 [「Build the Lever」](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-build-the-lever/SKILL.md)（造杠杆）。放在做 skill 这件事上，意思是我们更愿意给 agent 工具，而不只是 markdown。

对验证 skill 来说，就是写一个小 CLI，把应用的交互和调试脚本化，做成一个对 agent 友好的小工具。这样 agent 完成任务时消耗的 token 更少（跑一条 CLI 命令，而不是写一个一次性脚本去点某个东西），你的验证 skill 也更可复现、更可测试。

下面是一个假设的例子，agent 可能会给一个 Electron 应用写出这样一个 CLI：

```shell
# 健康检查
node .cursor/skills/verify-atlas/control-atlas.mjs doctor

# 打开一个空白对话并发送消息
node .cursor/skills/verify-atlas/control-atlas.mjs new-session
node .cursor/skills/verify-atlas/control-atlas.mjs send "list open tasks in this project"

# 走键盘路径
node .cursor/skills/verify-atlas/control-atlas.mjs press "Meta+KeyN"

# 当前界面的无障碍树快照
node .cursor/skills/verify-atlas/control-atlas.mjs snapshot

# 截图留证
node .cursor/skills/verify-atlas/control-atlas.mjs screenshot /tmp/atlas-proof.png

# 等流式输出和布局稳定下来
node .cursor/skills/verify-atlas/control-atlas.mjs wait-settle

# 只在本次会话里切换一个功能开关
node .cursor/skills/verify-atlas/control-atlas.mjs feature-flag rooms_v2 on
```

现在，所有 agent 都能用这个 CLI 快速地在应用里导航和调试。你也该开始考虑开发这个应用时的开发体验了：

- 给开发数据库灌种子数据；
- 怎么处理登录、测试用户，以及对测试 / 预发环境的 API 调用；
- 怎么用一致的方式安装并拉起开发环境。

这些事你自己写代码时多半也得考虑。所以把它当成 agent 在你的应用上做开发的主力工具。好好维护，好好测试！

还可以考虑加的命令，比如：

```markdown
- **Inspection:** `info`, `snapshot`, `screenshot`, `components`
- **Navigation:** `home`, `new-session`, `select-project`, `select-runtime`, `scroll`
- **Interaction:** `send`, `click`, `click-xy`, `aria-click`, `type`, `press`, `eval`, `upload-image`, `add-context`, `feature-flag`
- **Performance:** `trace`, `profile`, `record`, `perf-metrics`, `wait-settle`
- **Streaming:** `console`, `network-log`, `network-summary`
- **Health & cleanup:** `doctor`, `cleanup`, `watch --restart`
```

有了这套基本配置，你应该已经能看到 agent 明显变强了。它们应该能轻松地在应用里到处走、到处调试。

我建议先花时间把这个 CLI 打磨好、不出错，再去做更高级的事。你还要考虑（或者让 agent 去考虑）怎么设计一个对 agent 友好的 CLI。网上有很多资料可以丢给 agent，我看重的几个关键特性是：

- API 容易组合，参考 John Ousterhout 的深模块（deep modules）理念；
- 任何可能有破坏性副作用的命令，都要有 `--dry-run` 选项；
- 用子命令逐步披露功能，而不是一次全摊开；
- 错误信息要非常具体，并告诉 agent 应该改做什么；
- 详细的 `--help` 文本；
- 输出用机器可读的格式（比如 JSON）。

### 用 Cloud Agents 并行提速，别用 worktree

用验证 skill 顺利合了几个 PR 之后，你可能会开始想，能不能再多并行一些。既然 agent 现在拿到你的提示词，基本能自己推到可合并的状态，那你是不是就腾出手来跑更多 agent 了？

你的第一反应会是加 worktree 支持：agent 用 git 建一份被跟踪的仓库副本，在里面改动，和主 checkout 隔离开。理论上，这样你就能同时跑多个 agent，它们的改动不会互相覆盖。

我不推荐这么做。首先，它很占你机器的存储空间和资源。看仓库多大、机器多强，你也许能用 worktree 同时跑到 10 个 agent。但有一个好得多的办法！

Cursor 的 [cloud agents](https://cursor.com/docs/cloud-agent) 是跑在云上、跑在 Cursor 基础设施上的 agent。它们有一台真正的电脑，能装依赖、跑你的应用、录视频截图，像真实用户一样和你的应用交互。

如果你在上一步已经把开发体验做得足够好，配置 cloud agents 应该不会太费劲。你第一次配置云端环境时，我们会派一个 agent 帮你配好、跑通。第一次构建之后，我们会做一个 [snapshot](https://cursor.com/docs/cloud-agent/builds)，之后的 cloud agent 每次都能很快启动。

我强烈建议花时间把 cloud agents 配起来，它能让并行带来的生产力大幅提升。后面的文章我会讲我怎么在云上并行跑几百个子 agent！但现在，先把环境配好，配到你开始有信心把所有 agent 都放到云上跑的程度。

### 用 Feature Map 让 agent 保持聪明

应用越来越复杂，agent 需要更多指引，才能找到功能、和功能交互。为此我想出了一个东西，叫 Feature Map（功能地图）。顾名思义，它是一张容易搜索的地图，列出应用里所有的功能、每个功能做什么，以及从用户视角怎么走到它那里。

这是我给一个叫 Atlas 的虚构应用准备的[示例 Feature Map](https://github.com/poteto/verification-skill-example/blob/main/.cursor/skills/verify-atlas/references/features/README.md)。它就是几个 markdown 文件，在验证 skill 的 SKILL.md 里被引用。

这个文件放哪儿都行，不过 /create-verification-skill 会自动建一个 `references/features` 目录，旁边放一个 README.md。这个 readme 就是地图本身：所有主要功能的高层概览，附上指向具体细节的链接。单个功能大概长这样：

```markdown
# Preferences

Full-screen preferences overlay and its tab set.

## Sub-features

- settings-overlay: full-screen overlay opened from the gear or Cmd/Ctrl+,
- settings-nav: left nav of tabs (General, Appearance, Models, Plan & Usage, ...).
- settings-search: in-overlay search (Cmd/Ctrl+K while settings is open).
- theme-picker: quick theme control on Appearance.

## How to get to it (user POV)

Click the gear next to the account avatar, or press Cmd/Ctrl+,. Pick a tab from
the left nav. Type in the preferences search box to jump. Escape or the close
control dismisses.

## Driving it with control-atlas

    node .cursor/skills/verify-atlas/control-atlas.mjs press "Meta+Comma"
    node .cursor/skills/verify-atlas/control-atlas.mjs snapshot
    node .cursor/skills/verify-atlas/control-atlas.mjs press "Escape"

- Overlay root: look for a dialog/region named Preferences in the a11y tree.
- Tabs: click by visible name. Plan & Usage may be absent for some account states.
- While settings is open, Cmd/Ctrl+K is preferences search, not the global
  palette (see `multi-surface-journeys.md`).

## Gotchas

- Closing settings mid-suite can leave focus nowhere useful. `new-session` or
  `home` recovers.
- Some tabs are entitlement-gated. Skip with an explicit account reason.
```

不用担心要自己写这些！运行 /create-verification-skill 时，agent 会自动把你的应用走一遍，把所有功能编成目录，替你生成这些参考文件。

Feature Map 加上 CLI，是 pstack 的验证 skill 好用的主要原因之一。agent 现在掌握了每一个功能的上下文，也知道怎么走到那里。这省下了它上下文窗口里宝贵的 token，也让它确切地知道每个功能是干什么的、怎么到达。

你可以把 Feature Map 看成一种「物化的记忆」（materialized memory）。用 agent 有一阵子的话，你多半熟悉记忆这个概念：它通常存成简单的 markdown 文件（比如一个 Obsidian 库），也可能是更复杂的东西，比如向量数据库。

我个人认为，代码库就是记忆的终极形态。代码是你和团队做过的所有决策的投影，是「发生过什么、东西实际怎么运作」的事实来源。Feature Map 只是它更紧凑的形式，为省 token 而设计。又因为它只是 skill 里的 markdown，所有往代码库贡献的人，都能从这份共享记忆里受益。

所以维护验证 skill 非常重要。我建议每天至少跑一次 /maintain-verification-skill，确保 agent 掌握的应用操控细节永远是最新的。你可能还会发现，验证 skill 用得越多，agent 在你的应用上干活时会顺手更新它们。/maintain-verification-skill 负责补上漏掉的部分。

## 怎么用你的验证 skill

作为参考，这是给一个虚构应用做的示例验证 skill：<https://github.com/poteto/verification-skill-example>。再提醒一次，运行 /create-verification-skill 就能做一个，里面带一个基础 CLI 和 Feature Map。

下面是我平时怎么配合 pstack 用它。

首先当然是用 /poteto-mode 开头写提示词。如果你是在 Cursor 里用 pstack，补全 /poteto-mode 时可以按 Opt + Enter 而不只是 Enter。这会把这个 skill 加成一个 [Custom Mode](https://cursor.com/changelog/08-19-26#custom-modes)，把它钉住，agent 每一轮都会收到使用这个 skill 的提醒。

在 Grok Bot 里，先装 [pstack 插件](https://x.ai/bot/plugin/9717366)，再输入 /poteto-mode。

### 例子：做新功能

做新功能时，我一般把验证 skill 和 /poteto-mode 一起用，让 agent 验证自己的活。比如我会这么写：

> /poteto-mode build <功能描述，以及任何有用的上下文>。use /control-app to verify your changes and show me a video and screenshots as proof
>
> （/poteto-mode 做 <功能描述，以及任何有用的上下文>。用 /control-app 验证你的改动，给我一段视频和截图作为证据）

/control-app 就是 /create-verification-skill 生成的那个 skill。在 Grok Bot 里，我会这么写：

> spawn a cloud agent to use /poteto-mode to build <功能描述，以及任何有用的上下文>. use /control-app to verify your changes and show me a video and screenshots as proof
>
> （起一个 cloud agent，用 /poteto-mode 做 <功能描述>。用 /control-app 验证改动，给我视频和截图作为证据）

区别不大：在 Grok Bot 里，你让 bot 去起一个 cloud agent，而不是它自己干活。我更喜欢这么做，主要是因为 bot 能腾出手干别的，它的上下文窗口也保持干净。从这个意义上说，我更把我的 bot 当成协调者，由它去管理和监督 cloud agents。

用 cloud agents 还意味着你能用上 Cursor 里的全部模型，而且它们各自有独立的机器，你的 bot 的电脑可以空出来干别的。

### 例子：性能优化

> spawn a cloud agent to use /poteto-mode to improve the initial loading time of our app. first use /control-app to take a trace of the status quo, and identify opportunities for improvement. then do a targeted fix and use /control-app + a [/swarm](https://github.com/cursor/plugins/blob/main/pstack/skills/swarm/SKILL.md) to confirm the win
>
> （起一个 cloud agent，用 /poteto-mode 改善应用的首次加载时间。先用 /control-app 抓一份现状的 trace，找出可以改进的地方。然后做一个有针对性的修复，用 /control-app 加一个 /swarm 确认确实变快了）

/swarm 是和验证 skill 搭配最好的 skill 之一。它会扇出任意数量的 cloud agent 去跑你的验证 skill。这样你就能用足够大的样本量确认性能收益，或者对应用做 fuzz 测试，确保没有改坏、没有回归。

### 例子：自动复现用户反馈

验证 skill 调到满意之后，可以把它放进 Grok Bot 的 routines，或者 [Cursor Automations](https://cursor.com/docs/cloud-agent/automations)。routines 和 automations 能让你定时跑任务，或者在某个事件发生时触发。

比如，你把用户反馈接进了 Slack，或者有自己的内部反馈频道，就可以让 bot 监听每一条反馈，自动起一个 cloud agent 去复现。如果你的验证 skill 和 Feature Map 足够好，你甚至可以决定连修复也自动化。

我前面说验证是工具箱里最重要的 skill 之一，是有原因的。它给你打下地基，新的 skill 和 routine 都能往上搭。最重要的是，团队里每个人都受益。

## 投资你的验证 skill

做好验证 skill 之后，用 /maintain-verification-skill 让它保持锋利。持续改进 CLI，像投资关键基础设施一样投资这个 skill。你甚至可以给它排 oncall 轮值：要让团队生产力翻 100 到 1000 倍，它就是这么重要。

这个 skill 是 pstack 指南后面要讲的很多 skill 的地基，和它们都能很好地组合。

- pstack：<https://x.ai/bot/plugin/9717366>（[GitHub](https://github.com/cursor/plugins/tree/main/pstack)）
- Dr Eggbot：<https://x.ai/bot/93gOz3op1UQdBdbekQFLK>

我推荐把 Dr Eggbot 加进你的 bot 阵容，它是我做的、帮你做出高质量 bot 的 bot。Dr Eggbot 随 pstack 一起发布。它会教写代码的 bot 怎么用 pstack，也能用同样的严谨程度做出不写代码的 bot。

你可以让 Dr Eggbot 帮你建一个工程师 bot，再让这个 bot 运行 /create-verification-skill，并设一个每天跑一次 /maintain-verification-skill 的日常任务。

感谢阅读，第二部分见！
