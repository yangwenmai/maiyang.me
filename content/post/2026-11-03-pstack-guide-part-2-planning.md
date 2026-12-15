---
title: 'pstack 完全指南（二）：怎么监督一个比你聪明的人'
keywords: pstack, Lauren Tan, poteto, poteto-mode, teach, how, why, recall, architect, prototype, Diátaxis, technical-writing, playbook
date: 2026-11-03T11:30:00+08:00
lastmod: 2026-11-03T16:30:00+08:00
draft: true
description: 'Lauren Tan（@poteto）《The Complete Guide to pstack》第二篇的中文全译。验证跑通之后，下一个问题是到底该做什么：她怎么用 pstack 做调研、规划、原型和架构。'
categories: [AI]
genre: notes
tags: ["AI", "pstack", "Lauren Tan", "Agent Skills", "Cursor"]
comments: true
author: MaiYang
---

> 本文译自 Lauren Tan（[@poteto](https://x.com/poteto)）的 [The Complete Guide to pstack Pt. 2](https://x.com/poteto/status/2097732320606507506)，原文发于 2026 年 9 月 10 日。文中的「我」是原作者，示例和提示词保持原文（提示词附中文），原文配图没有搬运。
>
> 第一篇：[pstack 完全指南（一）：验证就是你需要的一切](/post/2026-11-03-pstack-guide-part-1-verification/)。
>
> 我另外用自己的 iOS 应用 CastMind 对照这一篇写了一个版本：[pstack 指南（二）CastMind 实践版](/post/2026-11-03-pstack-guide-part-2-castmind/)。

在[上一篇](/post/2026-11-03-pstack-guide-part-1-verification/)里，我讲了为什么验证是我用 agent 做一切事情的地基，以及怎么开始做你自己的验证 skill。核心一课是：如果 agent 没法验证自己的活，别的都无从谈起。你依然是瓶颈，一整天都会耗在给 agent 当保姆上。

但验证跑通之后，下一个问题是：你到底怎么搞清楚该做什么？

这篇我会带你看我怎么用 [pstack](https://x.ai/bot/plugin/9717366) 做调研、规划、原型和架构。就是这套工作流，让我每个月往生产环境合几千个 PR，同时让代码质量保持在极高的水平。

（原文配图说明：8 月以 2462 个合进生产环境的 PR 收尾。）

## 监督一个比你聪明的人，是门手艺

回到 2024 年那会儿，要改系统里的任何东西，你得先读够它的代码，在脑子里建起一个 mental model，搞清楚发生了什么。看代码库的大小和复杂度，这可能要花几个小时，甚至几天、几个月。

改动小的话，也许只要局部理解一个小子系统就够了。但如果你在重构核心，可能就得对整个东西怎么运作都有 mental model，才能把重构做对、做得有效。

agent 显然拆掉了这道门槛。不管你对代码了解多少，只要给 agent 写提示词，它就能很轻松地改系统。但要让代码质量和用户体验保持高水平，依然很难，尤其当你不是那个知道该看什么、该问什么的领域专家时。

尽管前沿模型已经很强，我还是经常看到两种失败模式：

1. 它们没法完全理解你的意图，因为任务描述不足，或者描述得不好。
2. 它们缺少足够的上下文，不知道怎么把活做对。

这两个问题是相关的。用好 agent，归根结底看你能不能用高质量的上下文，把 agent 的上下文窗口「预热」好。不这么做你当然也能写出能跑的代码，但我发现，当我花功夫把 agent 做好活需要的一切都给到它时，结果和质量都好得多。

## 用它自己的话说

前沿模型是非常强的程序员。用旧模型时，我可能会非常具体地写清楚要它做什么，近乎微观管理；但最新的模型写代码已经比你我都强。所以我要找一个微妙的平衡：告诉 agent 我想达成什么，同时给它自由，用我可能没想到的方式去解决。

这就是监督一个比你聪明的人的手艺：代码库不是你自己写的，人也已经没法把整个代码库的 mental model 装进脑子里。

我喜欢用的一个技巧是间接提示。我不直接告诉 agent 我想要什么，而是试着把它从 agent 那里引出来，让它用自己的话说。

比如有人在 Slack 里报了一个问题，我常常会先让 agent 读完这个讨论串，用它自己的话把问题复述一遍，然后再做别的。我可能会这么写：

> /poteto-mode read this slack thread. restate in your own words and in plain english what you think the underlying issue is
>
> （/poteto-mode 读一下这个 Slack 讨论串。用你自己的话、用大白话复述一遍，你认为根本问题是什么）

这样做有三个好处。

第一，它逼着 agent 把一段嘈杂的对话，压缩成一份结构化的问题陈述。

第二，它让我能立刻发现误解。如果 agent 盯上了讨论串里一条转移注意力的假线索，我可以在它开始写代码之前就快速纠正。

第三，我没有先把自己的假设和猜测说出来。它们可能是错的，也可能限制 agent 本来能做到的事。不说，就不会把它带上错路。

## 建立 mental model

让 agent 用你能理解的方式复述，是和比你聪明的人共事的重要一环。这就是 [/teach](https://github.com/cursor/plugins/blob/main/pstack/skills/teach/SKILL.md) 的灵感来源：一个帮 agent 用直观的方式给你讲明白东西的 skill。每当我需要确认 agent 在做的事对我来说讲得通，我就用它。

在底层，/teach 会调用 [/how](https://github.com/cursor/plugins/blob/main/pstack/skills/how/SKILL.md) 和 [/why](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md)。

/how 追踪运行时的机制。你问 /how 时，agent 会先评估这个子系统的复杂度。如果子系统跨了多个目录或服务，它会在 Grok 这类又快又省的模型上，并行起多个探索 agent。

> /how is virtualization implemented?
>
> （/how 虚拟化是怎么实现的？）

/why 调查动机和意图。代码告诉你发生了什么，却很少告诉你为什么有人这么写。运行 /why 时，pstack 会并行查询多个来源的历史证据：Git 历史和 PR review 评论、Linear 工单、Notion 设计文档、Slack 对话、Datadog 监控、Sentry 报错、代码沿革，以及分析数仓里的事件。

> /why are we still stuck an old version of node.js?
>
> （/why 我们为什么还卡在一个老版本的 Node.js 上？）

我想让 agent 复述某件事、好让我更理解和信任它的活时，就用 /teach：

> /teach me why you implemented it this way and not <other way>. what were the tradeoffs you made and why?
>
> （/teach 给我讲讲，你为什么这么实现，而不是 <另一种方式>？你做了哪些取舍，为什么？）

实践中我还发现，/teach 做的调研不只对人有用，对 agent 也有用。即使是最新的前沿模型（这也取决于 harness 的质量），总体上它们还是常常很自信地陈述一些事，却没有数据支撑，也没真去读那些建立 mental model 必须读的代码。所以，「教你它要做什么、为什么这么做」这个动作，最后也帮到了 agent。

## 从历史里学

我很多项目会跨好几个对话。几个月前，我在修大家在 Cursor 里报上来的虚拟化 bug 和性能问题。我意识到，每次开新对话，都得基本从头再来，重新建立 agent 之前解决类似问题时已经有过的上下文。

我意识到，过去的对话记录往往是上下文的金矿。pstack 自带 [/recall](https://github.com/cursor/plugins/blob/main/pstack/skills/recall/SKILL.md) skill，从聊天历史里拉出你最近的上下文。这样即使是全新的 agent，也能拿到回到正轨所需的上下文。

> /recall the work i did yesterday on virtualization and then read this bug report on slack
>
> （/recall 我昨天在虚拟化上做的工作，然后读一下 Slack 上这条 bug 报告）

用 /teach、/recall、/how 和 /why，是我让自己对代码库的 mental model 保持最新的办法，压缩成我容易理解、容易记住的形式。而且，它对 agent 也有帮助！

## 倒着做

理解了问题之后，你怎么描述解决方案？

在我看来，大多数带 plan mode 的 harness，都倾向于把实现细节写得过多，把其他所有东西写得过少。所以在 pstack 里，我半开玩笑地写了一句 [「I don't believe in planning」](https://github.com/cursor/plugins/blob/main/pstack/README.md#why-are-there-no-planning-skills)（我不相信规划）。实际上我是做规划的，只是我用代码来做规划。

对某些类型的活，比如写别人要用的共享代码或包，我非常信奉 readme 驱动开发。如果你不熟悉：这是以前挺流行的一种开发方法，先把 readme 写出来。它逼你戴上开发者体验的帽子，先给一个假想的用户描述 API，再倒推出实现和架构。

比如我在做 Dune（我们内部做桌面应用的客户端框架）时，先给它写了一份教程，好弄明白用它做一个应用是什么感觉。至少我试过。让 agent 写出任何好的、可读的东西都非常费劲，所以我得先花点时间磨刀，做了 [/technical-writing](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md) 这个 skill。

没有 /technical-writing 时写出的第一版 readme 读起来很痛苦，因为它把不同的目标混在了一起：同一份文档里，它既想当教程，又想当操作指南、架构解释和 API 参考，还是用那种常见的 AI slop 和[矫揉造作的文风](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#writing-density)写的。

/technical-writing 用 [Diátaxis 框架](https://diataxis.fr/)，把文档分成四种不同的模式：

1. **教程（Tutorial）**：边做边学。一堂课，带新手一步步做出一个看得见的东西。
2. **操作指南（How-to guide）**：给有经验的用户，解决一个具体的真实问题的步骤。
3. **参考（Reference）**：干巴巴的、完整的、权威的技术描述，讲机制、API 和配置项。
4. **解释（Explanation）**：高层次的讨论，讲清楚背景、设计选择和取舍。

它还用了 [/unslop](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md)，所以产出的文档很好读。

用这种方式写计划很有帮助，因为它也给了 agent 一个具体的靶子，可以拿来核对自己的活。当然，你也更容易看懂 agent 到底要做什么。

pstack 的很多 skill 会在设计阶段叠加起作用。比如：

> (1) /recall my work fixing virtualization bugs and perf issues from the past 7 days. use /how and /why to understand how our current virtualization implementation works.
>
> (2) then use /poteto-mode planning and /technical-writing to come up with a new virtualization engine that categorically eliminates flickering and jittering. let's start by writing a tutorial on how i would use this new package to virtualize a React app
>
> (3) after you write the plan, /teach me and prove to me why this new approach is superior to our current engine

中文意思：

> (1) /recall 我过去 7 天修虚拟化 bug 和性能问题的工作。用 /how 和 /why 搞清楚我们现在的虚拟化是怎么实现的。
>
> (2) 然后用 /poteto-mode 的规划方式加 /technical-writing，设计一个新的虚拟化引擎，从根上消灭闪烁和抖动。先写一份教程：我会怎么用这个新包，把一个 React 应用虚拟化。
>
> (3) 计划写完之后，/teach 我，并向我证明这个新方案为什么比现在的引擎好。

这里的技巧，本质上是把有分量的上下文引出来，让 agent 能像你一样看到问题的全貌，而不只是一个小切片：

1. 提示词的第一部分，调回我应用里虚拟化是怎么实现的，过去和现在的相关上下文。
2. 第二部分引导 agent 用这些上下文（比如它以前修过的 bug），想出一个能彻底消灭这些问题的新设计。
3. 最后一部分是让 agent 向你证明这个新包更好。这时候，像[验证 skill](/post/2026-11-03-pstack-guide-part-1-verification/) 这样的高质量工具就很重要了。

## 量一百次，切一次

规划时，我最常看到的两个错误是：

1. 接受 agent 给的第一个设计。
2. 没有实证，就把计划过度打磨。

人写代码的年代，我们常常围绕设计文档协作。这些文档讲高层架构、考虑过的备选方案、取舍，以及不寻常的实现说明。定下设计之前，这种文档改好几轮是很常见的。

有了 agent，我们可以省掉写设计文档的仪式。但我常看到一个错误：agent 给回来的第一个东西，就直接接受了。用 pstack，我们可以借助并行 agent，把「量两次，切一次」推到极致。

做法是用[原型 playbook](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/prototype.md)。

在 pstack 里，playbook 不是 skill，而是 /poteto-mode 内部的参考文件。根据你在做的任务类型，这些 playbook 会按需加载（为了省 token）。这 23 本 playbook（截至 0.15.0 版本），每本都装着一套我做某类任务时用的工作流。

和 skill 不同，playbook 由 agent 作为 /poteto-mode 的一部分自动使用。比如：

> /poteto-mode prototype a few options for the new dropdown menu（给新的下拉菜单做几版原型）
>
> /poteto-mode fix this bug（修这个 bug）
>
> /poteto-mode eval this skill change（评估这次 skill 改动）

原型是我最喜欢的 pstack playbook 之一。它让你对同一个目标有很多次尝试，并帮 agent 推理出最好的选项。这不只对视觉原型有用，给功能、bug 修复做不同方案的原型也一样有用。

> /poteto-mode prototype a few options for <feature request>. use /control-app and take videos/screenshots for me to review and choose from
>
> （/poteto-mode 给 <功能需求> 做几版原型。用 /control-app 录视频、截图，给我看过之后选）

（注：/control-app 是我们在[第一篇](/post/2026-11-03-pstack-guide-part-1-verification/)里做的验证 skill。）

做视觉改动的原型时，agent 会在你的应用里，或者一个临时目录里，搭一次性的草稿。如果要测试一个 UI 交互，它会把两三个变体放到一个简单的切换器后面。然后它用 /control-app 驱动这个交互，给每个变体截图，并测量实际的耗时或布局。

原型就是规划，只不过用的是代码。它给 agent 探索问题空间的自由，也给它机会拿出你自己想不到的东西。有了原型，agent 能用实证回答自己的问题，而不是等我来拍板。

## 给更大的改动做架构

作为 agent 时代的工程师，把时间花在架构、选对数据结构、想清楚我做的系统怎么协同工作上，更加重要。实现细节交给我的 agent 去填。

pstack 自带的另一个好用的 skill 是 [/architect](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md)。它把设计拆成几个界限分明、有纪律的阶段：

1. **把问题落地。** agent 对受影响的系统跑 /how 和 /why，对现有的归属关系和约束建立准确的 mental model。
2. **画草图。** agent 进入一个架构竞技场（arena）。它并行起多个独立的候选 runner，通常跨不同的模型家族。每个 runner 都拿到上一步的简报，起草一整套设计：调用方的用法草图、核心类型定义、公开函数签名，以及一段简洁的理由。草图通常只画类型签名，签名从我们希望调用点长什么样推导出来。每个 runner 都必须评估接口深度，检查在较弱模型上的失败模式，并对照我们的设计红旗清单筛一遍。
3. **交叉评审并合成。** 一个交叉评审 agent，用和主 agent 不同的模型，按一份严格的评分标准评估这些候选方案。
4. **照着草图实现。** agent 把草图里的占位函数体换成真实逻辑。如果实现过程中发现某个函数需要意料之外的参数或额外状态，它会把这个出入摆出来。
5. **设计错了就扔掉。** 如果实现中发现草图是错的，agent 会全部扔掉，从头再来。

这么做的意义，是给 agent 一个自成一体的小循环。它能把来自不同模型家族、互相竞争的多个设计，合成一个最优方案；同时保持严谨，如果实证表明它想出的架构是错的，也不怕把设计扔掉。如果同一个变通写法出现在互不相关的调用点上，或者类型需要 `any`、强制类型转换这类逃生舱，那就是架构错了的实证。

> /architect this new <feature request>（/architect 这个新的 <功能需求>）

这里的大教训是：用 /poteto-mode 的原型和 /architect，拿代码做规划，有效得多。

这也是为什么我从不费劲去对抽象的计划做对抗式评审。agent 会开始臆想理论上的风险，发明复杂的边界情况，去防那些永远不会发生的问题。计划还抽象的时候别过度打磨：让 agent 通过做原型、验证自己的活，自己回答那些悬而未决的问题。

## 好吧，但我就是想要一份计划文档

pstack 虽然不带规划 skill，但确实带了一本[多阶段计划 playbook](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md)。我一般在 agent 拿出一个我满意的设计之后用它，用来生成一份战术执行计划。

> /poteto-mode turn this design into a plan（把这个设计变成一份计划）

计划里的每一项任务，都围绕证据和验证来组织。这本 playbook 告诉 agent，光有测试不算充分的验证。只有真把代码跑起来、确认它能用，才算验证过。

每份计划都会被一个自动脚本检查，校验结构和格式。批准之后，计划逐项执行。每个 PR 都小、自成一体、容易 review。

对于真正大的项目（比如可能要花我一整周的那种），我有时会把计划临时提交进代码库，好让其他 agent 知道有哪些进行中的工作。但做完之后我一般会删掉，免得代码库留在一种让人困惑的状态里。我不觉得永久保留计划有什么价值。

## 实际工作流长什么样

为了看清这些部分怎么拼在一起，我们来看几个具体的例子，看这些工作流的提示词怎么写。

### 例子 1：调查一个说不清的 bug

线上出了问题，根因还不清楚时：

> /poteto-mode investigate why background workers periodically fail with timeout errors. give me a breakdown of what we know, what data you used, and your best hypotheses.
>
> （/poteto-mode 查一下后台 worker 为什么会周期性地超时失败。给我拆开讲：我们知道什么、你用了哪些数据、你最可能的几个猜测。）

agent 会探索代码，并行查看指标和历史 commit，给出它对问题出在哪里的最佳推测。

### 例子 2：设计一个新的服务边界

要引入一个其他模块会依赖的新子系统时：

> /poteto-mode we need to add rate limiting for external webhooks. /architect this first, and answer any open questions with prototypes. let me review before proceeding.
>
> （/poteto-mode 我们要给外部 webhook 加限流。先 /architect，悬而未决的问题用原型回答。我 review 之后再继续。）

agent 会先把现有的 webhook 架构摸清楚，跨多个模型起互相竞争的设计 runner，用一次性的原型做基准测试，最后产出一个干净、验证过的接口。

### 例子 3：执行一次跨多个 PR 的迁移

要做一次横跨很多文件的复杂重构时：

> /poteto-mode create a plan to migrate our entire UI library to StyleX. break the migration into small, verifiable PRs. each PR must have its visual regression tests and live verification steps. i want the final result to be 100% identical compared to the original - bugs included
>
> （/poteto-mode 做一份计划，把整个 UI 库迁到 StyleX。把迁移拆成小的、可验证的 PR。每个 PR 都要有视觉回归测试和实机验证步骤。最终结果要和原来 100% 一致，连 bug 也要一致。）

agent 会把活拆成独立的步骤，写一份可审计的清单，把每个单元都准备到能被安全地构建、验证、合入。

### 例子 4：修大家在 Slack 上报的问题

如果你在我们的问题和反馈频道里见过我，多半见过这几句经典：

> *# thread already has sufficient context*（讨论串里上下文已经够了）
>
> /poteto-mode do it（做吧）
>
> /poteto-mode repro this with /control-app. if it repros on main, fix it and show me a video as proof
>
> （/poteto-mode 用 /control-app 复现一下。如果在 main 上能复现，就修掉，给我一段视频作为证据）

这里讲到的很多 skill，/poteto-mode 已经会自动用上了。所以绝大多数时候，你只管用 /poteto-mode，然后该干嘛干嘛！

## 规划这门手艺

Plan Mode 常被用来说服你自己：agent 会做对的事。但现实是，抽象的计划只会给你一种在推进的错觉。一份又长又啰嗦的计划，看起来像你和 agent 都很有产出，但它多半缺乏实质。

pstack 给你的工具，能把彻底的调查、实证和严格的验证结合起来。这样做规划，用 agent 做工程就不再像赌博。它会变得可预期、可重复。

感谢阅读，第三部分见！
