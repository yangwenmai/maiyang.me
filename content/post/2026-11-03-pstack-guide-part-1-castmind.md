---
title: 'pstack 指南（一）CastMind 实践版：给一个点不了屏幕的 iOS 应用做验证 skill'
keywords: pstack, Lauren Tan, poteto, CastMind, ContextEcho, verification, 验证 skill, create-verification-skill, Feature Map, iOS Simulator, simctl, Cursor Cloud Agents
date: 2026-11-03T12:00:00+08:00
lastmod: 2026-11-03T16:30:00+08:00
draft: true
description: '按 Lauren Tan《The Complete Guide to pstack》第一篇的框架，把例子换成我自己的 iOS 应用 CastMind：/create-verification-skill 生成的 castmind-sim、14 个启动即到位的 fixture、一份会过时的 Feature Map，以及我为什么 9 天后把它降成了「按需才跑」。'
categories: [AI]
genre: notes
tags: ["AI", "pstack", "CastMind", "Agent Skills", "iOS"]
comments: true
author: MaiYang
---

> 章节和观点来自 Lauren Tan（[@poteto](https://x.com/poteto)）的 [The Complete Guide to pstack Pt. 1](https://x.com/poteto/status/2094457600259842065)，全文翻译见[这一篇](/post/2026-11-03-pstack-guide-part-1-verification/)。
>
> 这一版里，引号和引用块里是她的意思，例子全换成了我自己的 iOS 应用 CastMind（原名 ContextEcho）。文中的命令、commit、文件都来自 CastMind 仓库，数字截至 2026-11-03。
>
> 第二篇：[pstack 指南（二）CastMind 实践版](/post/2026-11-03-pstack-guide-part-2-castmind/)。

## 先交代一下背景

CastMind 是我一个人在做的 iOS 应用，帮你把一个人散在各处的访谈聚齐、听懂、记下来。四个 Tab：收听、节目、学习统计、设置，外加一个迷你播放器。

它 10 月以前叫 ContextEcho。改名是 2026-10-09 拍板的，只改用户看得见的那一层。仓库、scheme、Bundle ID `com.contextecho.app` 都没动。

第一个 commit 是 2026-04-14。到 11 月 2 日，仓库里一共 1159 个 commit，`ContextEcho/` 和 `ContextEchoControls/` 下面有 383 个 Swift 文件。10 月 1 日到现在是 151 个 commit。

Lauren 那篇开头说，她靠 pstack 每个月往生产环境合 2000 个 PR，同时给 Grok Bot 当「园丁」，一边看着每天几百个 PR 流进来，一边重构地基。

我的量和她差着两三个数量级，这没什么好比的。她那段话里我真正想要的是后半句：

> 量是重要的，前提是有了 agent 之后，你还能守住甚至提高质量。

## 验证就是你需要的一切

Lauren 说，工具箱里最关键的是一个高质量的验证 skill。它应该被当成关键基础设施，而不「只是」一个 skill。验证的意思是 agent 能验证自己的活，自己把这一圈跑完，不用你在中间当瓶颈。

在 CastMind 上，那个瓶颈一直就是我。仓库的 `AGENTS.md` 里写得很直白：

> 验证：agent 每次改完跑 `./scripts/verify_build.sh` 与 `./scripts/lint.sh`；界面和交互由用户在 Xcode 里上真机看，agent 在总结里写明「没在设备上看过」。

编译过、lint 过，agent 就停了。剩下的「点进去看对不对」，全靠我拿着手机一个个点。

## 一起来做一个验证 skill

Lauren 的建议是：装好 pstack，跑 `/create-verification-skill`。这是她把做 Grok Bot 和 Cursor 时用的验证 skill 提炼出来的元 skill，它会教你的 agent 给你自己的应用做一个验证 skill。

我是 10 月 12 日上午做的这件事。在 CastMind 里说了一句「帮我把 pstack 插件装到 CastMind 项目上」，跑完 `/setup-pstack`，它最后问要不要生成项目内的验证 skill，我选了生成。

当天 11:20 提交了 `bed05e5`，8 个文件、448 行：

- `SKILL.md`，85 行；
- 一个 213 行的 bash 脚本 `castmind-sim`；
- Feature Map 的 README 加 4 个功能文件，每个 Tab 一个。

commit message 最后一句是：「Other tabs stay explicitly unreachable until the harness can tap.」

这句话把 iOS 的问题说透了。Lauren 在原文里专门讲了技术栈：Electron 和 Web 有 Chrome DevTools Protocol，能用上开发者工具里的整套能力；iOS 就用模拟器。她还说：

> 你的技术栈越难调试、越难控制，就越难高效地用 agent。

iOS 就是那个难控制的栈。`xcrun simctl` 能 build、install、launch、截图，但点不了屏幕，也查不了无障碍树。CastMind 没给 Tab 注册 URL scheme，Tab 按钮用的是 SwiftUI `Label` 的标题，没有 `accessibilityIdentifier`。

所以生成出来的这套东西，能证明的只有一件事：冷启动之后，收听 Tab 出来了。

她说过，为了让 agent 能验证，宁可自己造调试工具，甚至换技术栈。换栈我不会换。能点屏幕的工具（比如 XCUITest）我也还没接，这是我这边欠着的。

### 让它可复现

pstack 有一条原则叫「Build the Lever」：给 agent 工具，不要只给 markdown。对验证 skill 来说，就是写一个小 CLI，把交互和调试脚本化。agent 跑一条命令，比现写一个一次性脚本省 token，结果也能复现。

CastMind 的这根杠杆就是 `castmind-sim`。全部命令是这些：

```shell
# 自检：设备是不是 Booted、App 的数据容器在不在，只读
.cursor/skills/verify-castmind/scripts/castmind-sim doctor

# 建一台专用模拟器 CastMind-Verify，编译、安装、冷启动
.cursor/skills/verify-castmind/scripts/castmind-sim launch

# 直接启动到一个固定的资料库状态，截图留证
.cursor/skills/verify-castmind/scripts/castmind-sim fixture --state with-transcript
.cursor/skills/verify-castmind/scripts/castmind-sim fixture --state no-transcript --no-build

# 截当前画面
.cursor/skills/verify-castmind/scripts/castmind-sim screenshot .cursor/skills/verify-castmind/artifacts/listen-launch/screen.png

# launch + screenshot + doctor，三份证据一起写
.cursor/skills/verify-castmind/scripts/castmind-sim drive-listen

# 够不着的功能，明确失败，退出码 2
.cursor/skills/verify-castmind/scripts/castmind-sim unreachable --feature shows

# 只关这台专用模拟器，不删证据
.cursor/skills/verify-castmind/scripts/castmind-sim cleanup
```

`fixture` 是 10 月 15 日加的，是这套东西里绕开「点不了」的办法。

点不了屏幕，就没法从首页一路点到某个详情页。那就反过来：Debug 包启动时读一个参数 `-CEVerifyFixture <state>`，自己往资料库里写好一份固定数据，直接打开到那个画面。现在 `SKILL.md` 里列了 14 个状态，比如：

- `with-transcript`：一集带 60 句逐字稿、2 条想法、3 个章节和一段简介；
- `resume-paused`：停在 2:05，上次收听是 5 小时前，播放区显示「上次停在：“…”」；
- `transcript-full`：全屏逐字稿，当前句的操作栏是「复制 · 记下 · 改 · 复读」；
- `x-video`：一条 X 视频，页面顶部应该是 16:9 的画面，不能退回成方形封面。

Lauren 列了她看重的 agent 友好 CLI 的几个特性。我拿 `castmind-sim` 逐条对了一下：

- 错误信息告诉 agent 该怎么做：`--state` 写错了，它会打印所有合法状态，退出码 2。做到了；
- 不让并行的 agent 互相踩：它只认自己建的 `CastMind-Verify` 这台设备，从不用 simctl 的 `booted` 别名，有锁文件，第二个实例起不来。做到了；
- 机器可读的输出：`doctor` 打的是 `doctor=ok`、`state=`、`data_container=` 这种键值行，不是 JSON，但够解析；
- 有破坏性副作用的命令要有 `--dry-run`：`SKILL.md` 里直接写着「There is no dry-run mode.」没做到；
- 子命令逐步披露、`--help` 详细：子命令有；`--help` 只有一屏总用法，列了 7 个命令、14 个状态和两个环境变量，子命令没有各自的帮助。算一半。

她还提到开发体验：灌种子数据、测试账号、一致地拉起开发环境。CastMind 没有账号体系，`fixture` 就是我的种子数据。构建统一带 `CE_SKIP_BUILD_BUMP=1` 和 `CODE_SIGNING_ALLOWED=NO`，DerivedData 放在 `~/Library/Caches/castmind-verify/` 下面，不会和我在 Xcode 里的构建打架。

### 用 Cloud Agents 并行提速，别用 worktree

Lauren 不推荐用 worktree 并行：太占本机资源，机器再好也就跑到 10 个左右。她推荐 Cursor 的 cloud agents，每个 agent 有一台真电脑，能装依赖、跑应用、录视频截图，第一次构建后有 snapshot，之后启动很快。

这一条我照做不了。CastMind 的 `AGENTS.md` 里有一节专门写给云端 agent：

> Cursor Cloud Agent 的 VM 是 **Linux x86_64**，因此本仓库的构建 / lint / 运行链路**在云端 VM 上无法搭建**，这不是缺依赖，而是平台不兼容。

`xcodebuild`、模拟器、Xcode 都只能跑在 macOS 上。SwiftUI、SwiftData 这些框架，Linux 版 Swift 工具链里没有。那一节还专门叮嘱了一句：不要尝试 `apt install` Xcode 来「修好」环境，「做不到，纯属浪费」。

所以在我这里，cloud agent 只能做纯文本和逻辑层的活：读代码、凭静态推理改 Swift、改文档。改完要在 PR 里写明「未经 Xcode 构建 / lint 验证」，交回本机复核。

本机这边，`castmind-sim` 的锁文件又决定了同一时间只能有一个验证在跑。Lauren 那句「在云上并行跑几百个子 agent」，前提是你的应用能在 Linux 云机上跑起来。做 iOS 的，先认清这一点。

### 用 Feature Map 让 agent 保持聪明

Lauren 的 Feature Map 是一张容易搜索的地图：应用里有哪些功能、每个做什么、从用户视角怎么走到。她把它叫「物化的记忆」，还说了一句我很认同的话：代码库就是记忆的终极形态，Feature Map 只是它更紧凑、更省 token 的形式。

CastMind 的 Feature Map 在 `.cursor/skills/verify-castmind/features/` 下面：一个 README，加收听、节目、学习统计、设置四个文件。README 里定了格式：每个功能文件一个 H1、一段话，然后恰好四个 H2，分别是 Sub-features、How to get to it (user POV)、Driving it with castmind-sim、Gotchas。

收听这一页大概长这样（节选）：

```markdown
# Listen tab

Opening CastMind shows the 收听 tab. With no library yet, that tab shows the
first-run card instead of continue-listening or the deep-dive shelf.

## Sub-features

- `listen-cold-launch` leaves the app on 收听 after a fresh launch.
- `listen-first-run` shows the first-run card when the simulator has no library.
- `listen-pick` is the 想听 / 不听 swipe on 新一集, the `新一集 / 想听` filter,
  and the `顺便准备逐字稿？` sheet. It needs a library and a swipe, so this
  harness cannot reach it (see Gotchas).

## Gotchas

- `scripts/verify_build.sh` compiles only. It never installs, so it cannot
  prove this tab.
- The fixtures open paused, so a screenshot shows at most the bold current
  phrase. Prove the moving part on a device with audio playing.
```

这份地图里我用得最多的，反而是写着「证明不了」的那些行。节目、学习统计、设置三个 Tab 都只有一个 `unreachable` 命令，README 里还专门加了一句：不许因为收听页截图里露出了 Tab 栏，就说另外三个 Tab 验证过了。

agent 最爱干的事，就是拿一张截图宣布「已验证」。这几行把它堵住了。

记忆这件事，CastMind 本来就有一条规矩。`AGENTS.md` 第一条是「代码为事实，文档为意图」，冲突时以代码为准，`docs/spec/` 每份文件顶上都带 `Last-synced-with-code` 日期。这和她说的「代码库就是记忆」是一回事。

但 Feature Map 也是文档，它会过时。`SKILL.md` 里自己就写了：功能文件和 fixture 不会随每次改动同步，某个状态可能已经和现在的代码对不上，信之前先读对应的 view。

证据就在 `artifacts/` 目录里：现在还躺着 `fixture-understood-line` 和 `fixture-detail-dock` 两份截图，可这两个状态已经不在 `SKILL.md` 的列表里了。「懂」那个按钮做了又撤，第二篇里细讲。

### 我为什么把它降成了「按需才跑」

Lauren 建议每天至少跑一次 `/maintain-verification-skill`，让 agent 掌握的应用细节永远是最新的。

我一开始比她还激进。装完 pstack 当天，我就问 agent：以后功能改版，你会自动一起改验证 skill 吗？接着让它补了一条常驻规则 `verify-sync-gate`，和 harness 同一分钟提交（`a24f038`，「keep the verify map in lockstep with spec updates」）：改了功能规格，就要同步验证地图。

9 天后，10 月 21 日，我把这条规则删了。commit message 是：

> Drop verify-sync-gate. Changes now gate on verify_build.sh and lint; the user checks UI on a device. verify-castmind stays for explicit screenshot requests.

现在 `SKILL.md` 的描述里写着原因：它不是每次改动都该过的关卡，因为它要再做一次完整构建、启一台模拟器，而且点不了屏幕，所以它只能证明「界面出来了」，证明不了「交互是对的」。

> **在 CastMind 上，养这个验证 skill 的成本，已经大过它能证明的东西。所以它现在只在我明确要截图时才跑。**

这和 Lauren 的建议是反着的。差别在于验证 skill 能证明多少东西：她的 Electron 应用有 CDP，能点、能抓 trace、能录视频；CastMind 这边，还缺那根能点屏幕的杠杆。

## 怎么用你的验证 skill

Lauren 的用法是：提示词用 `/poteto-mode` 开头，在 Cursor 里补全时按 Opt + Enter 把它钉成 Custom Mode，然后让 agent 用验证 skill 证明自己的改动。

### 例子：做新功能

她的提示词是「做 <功能>，用 /control-app 验证，给我视频和截图作为证据」。

CastMind 里真实发生过的是 10 月 15 日那一轮收听页和详情页的改版。改版分了 5 步，`artifacts/` 下面留着 `step3-detail/`、`step4a/` 两组截图：有稿、无稿、笔记页、全屏逐字稿、上次停在哪……每个关键状态一张。

放到 CastMind 上，这类提示词我会这么写（按我的项目改写的模板）：

> /poteto-mode 按计划做第 3 步。做完用 verify-castmind 的 fixture 截 with-transcript、no-transcript、notes-page 三个状态给我看。截图证明不了的交互，单独列出来，我上真机看。

最后一句是 iOS 版必须加的。

### 例子：性能优化

她的例子是：先用验证 skill 抓一份现状 trace，做针对性修复，再用 `/swarm` 扇出一批 cloud agent 跑验证，用足够大的样本确认收益。

这一套我现在一步都做不了：`castmind-sim` 没有 trace 命令，cloud agent 在 Linux 上跑不起来，`/swarm` 也就无从谈起。

CastMind 上一次正经的性能审计，是 9 月 17 日那一轮，比装 pstack 还早。方法是把全仓 86 处 `FetchDescriptor` 逐个分型，再查 `body` 和比较器里的关系读取，按 Tab 看首帧和滚动路径。结论第一句是：

> 这一轮的卡顿没有一条是「算法不够快」，全部是「同一件事做了 N 遍」。

那一轮靠的是读代码找重复劳动，不是 trace 加实测。所以我也说不出某一条修完到底快了多少毫秒。这是我在性能上欠的那一步。

### 例子：自动复现用户反馈

她的例子是把验证 skill 放进 Grok Bot 的 routines 或 Cursor Automations，监听反馈频道，每来一条就起一个 cloud agent 去复现，验证 skill 够好的话连修复都自动化。

对 CastMind 来说这一步还早。复现用户反馈，几乎都要点进某个页面、滑一下、播一段，这些 `castmind-sim` 都做不了。

## 投资你的验证 skill

Lauren 的收尾是：持续改进 CLI，像投资关键基础设施一样投资这个 skill，甚至给它排 oncall，因为后面要讲的很多 skill 都搭在它上面。

对照下来，我在 CastMind 上做到的和没做到的，大概是这样：

- 做到了：一根专用的 CLI 杠杆、14 个启动即到位的 fixture、一份写清楚「证明不了什么」的 Feature Map；
- 没做到：能点屏幕、能抓 trace、能在云上并行；
- 反着来的：她每天养，我降成了按需。

## 你明天能怎么用

如果你也做 iOS，我建议先做三件事：

1. **跑一次 `/create-verification-skill`，然后先读它写的「unreachable」。** 它承认够不着的地方，就是你接下来要给它造杠杆的地方；
2. **点不了，就让应用启动即到位。** 在 Debug 包里认一个启动参数，直接写好一份固定数据、打开到目标画面。CastMind 的 14 个 fixture 都是这么来的；
3. **在 `AGENTS.md` 里写清楚云端跑不了。** 一句话就能省掉 cloud agent 一下午的 `apt install`。

## 我不确定的地方

- 接上 XCUITest 这类能点的工具之后，验证 skill 能不能升回「每次改动都跑」，我还没试，不知道；
- 9 月那轮性能审计没有实测数字，收益我说不出来。

你要是在 iOS 上把验证 skill 做到了能点、能抓 trace，欢迎来吐槽我，顺便教教我🤔
