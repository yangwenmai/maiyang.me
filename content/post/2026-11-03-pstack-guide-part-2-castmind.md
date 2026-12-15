---
title: 'pstack 指南（二）CastMind 实践版：两版原型、一个上线 67 分钟就撤掉的按钮、一份分 5 步的计划'
keywords: pstack, Lauren Tan, poteto, CastMind, ContextEcho, poteto-mode, prototype, architect, teach, how, why, recall, plan, iOS
date: 2026-11-03T12:30:00+08:00
lastmod: 2026-11-03T16:30:00+08:00
draft: true
description: '按 Lauren Tan《The Complete Guide to pstack》第二篇的框架，把例子换成 CastMind 10 月那一轮详情页改版：先在模拟器里做 A、B 两版原型再定，一个「懂」按钮做了 67 分钟又撤掉，整件事拆成 5 步、每步开一个新对话。'
categories: [AI]
genre: notes
tags: ["AI", "pstack", "CastMind", "Agent Skills", "iOS"]
comments: true
author: MaiYang
---

> 章节和观点来自 Lauren Tan（[@poteto](https://x.com/poteto)）的 [The Complete Guide to pstack Pt. 2](https://x.com/poteto/status/2097732320606507506)，全文翻译见[这一篇](/post/2026-11-03-pstack-guide-part-2-planning/)。
>
> 这一版里，引号和引用块里是她的意思，例子全换成了我自己的 iOS 应用 CastMind（原名 ContextEcho）。commit、计划和截图都来自 CastMind 仓库；标了「模板」的提示词是我按项目改写的写法，不是当时的原话。
>
> 第一篇：[pstack 指南（一）CastMind 实践版](/post/2026-11-03-pstack-guide-part-1-castmind/)。

## 先说结论

Lauren 这一篇讲的是：验证跑通之后，怎么搞清楚该做什么。她的答案是用代码做规划：先让 agent 复述问题，再做原型、做架构竞技场，最后才写计划。

我拿 CastMind 10 月中旬那一轮改版对了一遍。三件事对得上：

- 详情页先在模拟器里做了 A、B 两版原型，看截图再定；
- 一个「懂」按钮做出来 67 分钟后又撤掉了，撤的理由是实测出来的；
- 整件事拆成了 5 步，每一步单独开一个对话执行。

有一件事我和她反着来：她做完就删计划，我留着。

## 监督一个比你聪明的人，是门手艺

Lauren 说，前沿模型已经很强，但她还是经常看到两种失败：

1. 没完全理解你的意图，因为任务说得不够或说得不好；
2. 缺上下文，不知道怎么把活做对。

两件事是相关的。用好 agent，归根结底看你能不能用高质量的上下文把它的上下文窗口「预热」好。

CastMind 里对付第一种失败，我靠的是一条常驻规则。`.cursor/rules/mode-playbooks.mdc` 规定，不管什么模式，回答前先过一遍几个问题，第一个是：

> 这次变更的用户价值是什么？（一句话说不清就不做）

后面还有：影响面多大、有没有更小的做法、失败路径想好了没、要不要动 `project.yml`。这些问题逼着 agent 在动手前先把意图说出来，说不清的我当场就能拦。

## 用它自己的话说

Lauren 的技巧是间接提示：不直接说自己要什么，而是让 agent 读完讨论，用它自己的话、用大白话复述根本问题是什么。

她说这样有三个好处：逼 agent 把嘈杂的对话压成结构化的问题；误解能当场发现；也不会用自己可能错的假设把 agent 带偏。

放到 CastMind 上，用户反馈多半是一句话加一张截图。这类我会这么写（模板）：

> /poteto-mode 读一下这条反馈和截图。先别改代码，用大白话复述：你认为用户在哪个页面、做了什么、期待什么、实际看到了什么。

## 建立 mental model

Lauren 用 `/teach` 让 agent 用直观的方式把东西讲给她听，`/teach` 底下调 `/how` 和 `/why`：

- `/how` 追运行时机制，子系统跨多个目录时会并行起探索 agent；
- `/why` 查动机，并行翻 Git 历史、PR 评论、工单、设计文档、聊天记录、监控和报错。

她的原话是：代码告诉你发生了什么，却很少告诉你为什么有人这么写。

CastMind 里有一个很好的 `/why` 题目：

> /why 产品都改名叫 CastMind 了，Bundle ID 为什么还是 `com.contextecho.app`？URL scheme 为什么还在收 `contextecho://`？

答案在仓库里有据可查。`.cursor/plans/castmind-rename.plan.md` 里有一张「不改清单」，写着每一项为什么不改，比如 `contextecho://`，「已发出的合集二维码依赖它」。

`/why` 要找的，正是这种写下来的理由。没写下来的，它只能去猜。

`/how` 的题目也现成（模板）：

> /how 暂停之后再按播放，为什么是从这一句的句首开始，而不是从停下的那一秒？

这个行为是真的：从暂停处所在那句话的句首开始播；停了超过 4 小时，再往前退一句。读代码能看到怎么做的，但为什么是 4 小时，我得问自己当时怎么想的。

## 从历史里学

Lauren 说她很多项目跨好几个对话。每开一个新对话，都得从头建立上下文，所以 pstack 带了 `/recall`，从聊天历史里把最近的上下文拉回来。

我在 CastMind 上走的是另一条路：不指望 agent 去翻历史，先把上下文落成文件。

`AGENTS.md` 第 3 节叫「何时开新对话（context 经济学）」，里面写着：

- 每个独立任务开新对话，不要在一个对话里串着做 3 件无关的事；
- plan 阶段产出 `.plan.md` 后开新对话执行，让 agent 只读 plan 加必要的文件；
- 上下文用到 70% 时，agent 要主动建议做完这一步就开新对话。

10 月 15 日那份改版计划，顶上第一行就是「每一步单独开 chat 执行，按顺序做」。新对话不用回忆上一个对话聊了什么，读 plan 就够了。

`/recall` 和这个不冲突。plan 里写的是结论，对话里有过程。哪天我想知道「当时为什么否掉了某个方案」，就该轮到 `/recall` 上场了。

## 倒着做

Lauren 说，大多数带 plan mode 的工具，都把实现细节写得太多，别的写得太少。所以她在 pstack 的 README 里半开玩笑写了一句「I don't believe in planning」。她其实做规划，只是用代码做。

写别人要用的包时，她信 readme 驱动开发：先写教程，从使用者的角度倒推 API 和架构。为了让 agent 写出能读的文档，她做了 `/technical-writing`，用 Diátaxis 框架把文档分成四种：

1. 教程：带新手一步步做出一个看得见的东西；
2. 操作指南：给有经验的人解决一个具体问题；
3. 参考：完整、权威、干巴巴的技术描述；
4. 解释：讲背景、设计选择和取舍。

CastMind 的 `docs/` 也分了类，但分的维度不一样。Diátaxis 按读者要干什么分；我按这份东西和代码是什么关系分：

- `spec/`：已上线的行为，必须和代码一致，顶上带 `Status` 和 `Last-synced-with-code`；
- `vision/`：还没落地的意图，允许超前于代码，必须标 `Status: vision`；
- `arch/`：某一次的架构审查快照，不算契约；
- `posts/`、`talks/`：复盘和演讲素材，不算事实来源。

`AGENTS.md` 里还有一句：过时文档直接从工作树删掉，git 历史里有，「不要再建 `docs/archive/` 或 `docs/v1/` 给 agent 扫」。分开放、标清楚谁说了算、过时的直接删，都是为了让 agent 别把旧意图当成现在的行为。

两种分法我觉得可以叠着用。`spec/` 本身就是 Diátaxis 里的「参考」，`vision/` 更接近「解释」。

## 量一百次，切一次

Lauren 说，规划时最常见的两个错：

1. 接受 agent 给的第一个设计；
2. 没有实证，就把计划过度打磨。

她的办法是 `/poteto-mode` 里的原型 playbook：让 agent 在应用里搭两三个一次性的变体，用验证 skill 驱动、截图、测量，再拿给她选。她的原话是：原型就是规划，只不过用的是代码。

CastMind 10 月 15 日那份计划的第 3 步，写的就是这件事：

> 先在模拟器做两版原型：A 连续滚动（播放区下直接是逐字稿 / 章节 / 简介）；B 播放区下分段「逐字稿 · 章节 · 简介」。看截图再定。

两版截图在 `verify-castmind` 的 `artifacts/` 里，18:13 拍的 A，18:17 拍的 B：

![CastMind 详情页原型 A：播放区下面直接接逐字稿，连续滚动](https://raw.githubusercontent.com/yangwenmai/maiyang.me/master/blog/pstack-guide-part-2-castmind-1.jpg)

![CastMind 详情页原型 B：播放区下面是分段标签，逐字稿是其中一段](https://raw.githubusercontent.com/yangwenmai/maiyang.me/master/blog/pstack-guide-part-2-castmind-2.jpg)

最后上线的是 B。下面这张是现在 `with-transcript` 这个 fixture 的截图，分段变成了 Transcript · Chapters · Show notes：

![CastMind 详情页现在的样子：记下和笔记是两个胶囊按钮，下面是逐字稿、章节、简介三个分段](https://raw.githubusercontent.com/yangwenmai/maiyang.me/master/blog/pstack-guide-part-2-castmind-3.jpg)

两版原型里，还藏着一个计划里没写到的问题。

你看 B 那张图：「Note this」「Notes · 2」是两行纯文字，紧贴在分段标签上面，看起来就像第二排分段标签。第二天上午 10:13，它们被改成了两个等宽的胶囊按钮（「make Note this / Notes capsules under the scrubber」）。

Feature Map 里现在专门有一条：那里如果又变回纯文字，就是回归，「because it reads as a second row of segment tabs」。

> **这个问题只有在截图里才看得出来。计划第 3 步里，一个字都没提它。**

（第三张截图上还盖着一张「No sound yet」卡片。那是播放器发现一直没出声时的提示，fixture 截图把它也拍进来了。截图只证明界面出来了，这张卡为什么在这里出现，我没去查。）

## 给更大的改动做架构

Lauren 说，agent 时代的工程师更该把时间花在架构、数据结构、系统怎么协同上，实现细节交给 agent。

pstack 的 `/architect` 把设计拆成五个阶段：

1. 把问题落地：先跑 `/how` 和 `/why`，摸清现有的归属和约束；
2. 画草图：并行起多个候选 runner，最好跨不同模型家族，每个都只画类型签名和调用方的用法；
3. 交叉评审：换一个模型，按严格的评分标准比这些方案；
4. 照着草图实现：发现函数需要意料之外的参数或状态，就把出入摆出来；
5. 设计错了就扔掉，从头再来。

她说，同一个变通写法出现在互不相关的调用点上，或者类型需要 `any`、强制转换这类逃生舱，就是架构错了的实证。

`/architect` 的完整五步，我在 CastMind 上还没跑过。但第 5 步「错了就扔」，10 月 15 日晚上实打实发生过一次。

20:20，我们提交了「understand the current line and show where playback stopped」：详情页的当前句旁边多了一个「懂」按钮，点一下解释这句话。

21:27，提交 `2a8a90c`：「remove the Understand button from the current line」。前后 67 分钟。

计划文件里记下了撤掉的原因：中文单集点它，只能得到「没有要译的英文」；双语已经打开、或者这句已经翻过的时候，点了屏幕上什么都不变。

计划里还加了一句：

> 不要再按本计划旧稿把「懂」加回来。

代码里看不到一个被删掉的按钮。不写下来，下一个只读旧计划的 agent，会很认真地把它再做一遍。

Lauren 还说，她从不对抽象的计划做对抗式评审，因为 agent 会臆想出一堆永远不会发生的风险。「懂」这个按钮就是反过来的例子：写在计划里的时候，没人看出问题；做出来、拿中文单集点了几下，问题就摆在那儿了。

## 好吧，但我就是想要一份计划文档

pstack 不带规划 skill，但带了一本多阶段计划 playbook。Lauren 一般在设计定下来之后用它，每一项任务都围绕证据和验证来写，光有测试不算验证，跑起来确认能用才算。每个 PR 都小、自成一体、好 review。大项目她会临时把计划提交进仓库，做完就删，她「不觉得永久保留计划有什么价值」。

CastMind 那份改版计划叫「收听页 · 播客详情 · 逐字稿 体验重做」，分 5 步：

1. 收听行修复：节目名单独一行，时长只显示折算后的用时，封面改用节目封面；
2. 详情页减法：删掉单集内的听感设置，「我的拆解」改名「笔记」；
3. 详情页统一表面，逐字稿升为主体：就是上面 A、B 两版原型那一步；
4. 逐字稿兑现价值：接上、听、听完、跨集；
5. 收听信息架构：「想听 / 不听」、筛选、下线「接着听」。

她要求每一项任务都写清楚怎么证明做到了。我这份计划里，每一步都写着这一步要同步哪份 `spec/` 文档。证明「做到了」，还是靠我在真机上看。

计划顶上有一段进度，写着哪几步做完了、哪些当时漏做、哪个做过又撤了，最后一句是「代码与本计划冲突时以代码和 `docs/spec/` 为准」。

删不删计划，是我和 Lauren 不一样的地方。CastMind 的 `.cursor/plans/` 下面现在有 23 份计划，一份都没删。

留着的好处，上面已经看到了：那句「不要再把『懂』加回来」，只有计划里有。

她担心的事也是真的：计划会过时，agent 读到旧的那份就可能被带偏。这份改版计划顶上自己就写着「代码与本计划冲突时以代码和 `docs/spec/` 为准」。靠这一句兜底够不够，我没把握。

## 实际工作流长什么样

Lauren 最后给了几个提示词例子。我按 CastMind 的真实场景各改了一个，都是模板。

### 例子 1：调查一个说不清的 bug

> /poteto-mode 有人说点了播放十几秒都没声音。先别改代码，给我拆开讲：我们知道什么、你看了哪些代码和日志、你最可能的几个猜测。

CastMind 10 月 16 日加过一个兜底：播放后 10 秒没声音，转圈换成重试箭头，详情页弹出「声音还没出来」的卡片，迷你播放器显示「网络不稳，还没连上」。但兜底不等于找到了根因。

### 例子 2：设计一个新的服务边界

> /poteto-mode 「想听」之后要顺便准备逐字稿：节目源有稿就取，没有就下载再本机转写，多集排队、可停止、切到后台也要继续跑。先 /architect，悬而未决的问题用原型回答，我 review 之后再继续。

这件事 10 月 16 日已经做了：一次只转一集，接 iOS 26 的后台任务，实时活动里显示「正在准备逐字稿 · 第 N/M 集」。当时没走 `/architect`，「一次一集，不做并发设置」是在计划里直接拍板的。

### 例子 3：执行一次跨多个 commit 的迁移

Lauren 的例子是把整个 UI 库迁到 StyleX，要求「100% 一致，连 bug 也要一致」。我这边最像的，是 ContextEcho 改名 CastMind。

那次是 10 月 9 日。15:45 先打了一个 tag `pre-castmind-rename` 当回退锚点，然后 16:52 到 17:10 之间提交了 7 个分层 commit：愿景文档、规则、App 显示名、版本号、spec、App Store 文案、落地页，一层一个。

范围只限用户看得见的那一层，计划里那张「不改清单」就是我的「连 bug 也要一致」。写成提示词，大概是这样（模板）：

> /poteto-mode 把产品对外名从 ContextEcho 改成 CastMind。只改用户看得见的层，Bundle ID、URL scheme、target、类型名一律不动，先列一张不改清单给我确认。按层提交，每层一个 commit，动手前先打一个回退 tag。

### 例子 4：日常那几句

Lauren 在反馈频道里的经典是「/poteto-mode do it」和「用 /control-app 复现，在 main 上能复现就修，给我视频作证据」。

我这边的复现，暂时只能落在 fixture 上（模板）：

> /poteto-mode 用 verify-castmind 开 x-video 这个状态截一张图，看 X 视频页顶部是不是 16:9 的画面。如果退回成方形封面，就修，修完再截一张。

这个判断标准是 Feature Map 里现成的：头部出现方形封面，说明页面退回成了播客布局。

## 写在最后

Lauren 这一篇的结尾说，Plan Mode 常被用来说服自己 agent 会做对，可抽象的计划只给你一种在推进的错觉。pstack 要做的，是把调查、实证和验证接在一起，让用 agent 做工程不再像赌博。

对照完 CastMind，我留下三句：

1. **原型截图会告诉你计划里没写的东西。** 「Note this」长得像第二排分段标签，是看图看出来的；
2. **撤掉的东西要写下来。** 代码里看不到一个被删掉的按钮，计划里那一句「不要再加回来」才拦得住下一个 agent；
3. **计划可以留，但要写清楚谁说了算。** 我留了 23 份，靠「冲突以代码为准」兜底，够不够还不知道。

`/architect` 的竞技场和 `/recall`，我都还没在 CastMind 上正经跑过。

你要是也在 iOS 上用 pstack，计划是留还是删，欢迎来吐槽我~
