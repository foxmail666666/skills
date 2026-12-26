<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 面向实干工程师的 Skills

[English](./README.md) | 简体中文

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

这是我每天用来做真正工程工作的 agent skills，不是凭感觉写代码的 vibe coding。

开发真正的应用很难。GSD、BMAD 和 Spec-Kit 这类方法试图通过掌控整个流程来提供帮助。但在这样做的同时，它们也夺走了你的控制权，并让流程中的问题难以排查和解决。

这些 skills 的设计目标是小巧、易于适配、可组合。它们适用于任何模型，源于数十年的工程经验。尽管拿去改造，让它们成为你自己的东西。祝使用愉快。

如果你想及时了解这些 skills 的变化，以及我新创建的 skills，可以和大约 60,000 名其他开发者一起订阅我的 newsletter：

[订阅 Newsletter](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒完成设置）

插件会自动更新。[skills.sh](https://skills.sh/mattpocock/skills) 会把可编辑的文件复制到你的项目中，由你手动更新。每个 agent 只选一种安装方式，因为两种都装会让每个 skill 出现两次。

### 1. 获取 skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，只需一次，将以下内容添加到 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中，运行 **Chat: Install Plugin From Source**，并输入 `https://github.com/mattpocock/skills`。它会每天更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>其他任何 agent，或可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

当安装程序询问要选取哪些 skills 时，请包含 `setup-matt-pocock-skills`。要更新，请运行 `npx skills@latest update`；要获取新 skills，请重新运行 `add`。

要按某个 commit 时的原样精确安装单个 skill，请固定安装程序版本并使用完整的 SHA：

```bash
npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

`skills-lock.json` 会记录它来自哪个 commit。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的 agent 中，每个仓库运行一次。它会：

- 询问你想使用哪个 issue tracker（GitHub、GitLab、本地文件，或你描述的任何其他工具）
- 询问你在分诊 tickets 时使用哪些 labels（`/triage` 会用到这些 labels）
- 询问你想把我们创建的文档保存到哪里

### 3. 搞定，你已经准备好了。

## 为什么会有这些 Skills

我创建这些 skills，是为了修复我在使用 Claude Code、Codex 和其他 coding agents 时看到的常见失败模式。

### #1：Agent 没有做我想要的事

> “没有人确切知道自己想要什么”
>
> David Thomas 和 Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**。软件开发中最常见的失败模式是错位。你以为开发者知道你想要什么。等你看到他们做出的东西时，才意识到他们根本没有理解你。

在 AI 时代也一样。你和 agent 之间存在沟通鸿沟。解决办法是进行一场 **追问式访谈**，让 agent 就你正在构建的东西向你提出详细的问题。

**解决办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md)：用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)：与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但增加了更多好东西（见下文）

这是我最受欢迎的 skills。它们能帮助你在开始之前与 agent 对齐，并深入思考你正在做的变更。每次想做变更时都请使用它们。

### #2：Agent 话太多了

> 有了通用语言，开发者之间的对话以及代码的表达都源自同一个领域模型。
>
> Eric Evans，[Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题**：在项目开始时，开发者和他们所服务的人（领域专家）通常说着不同的语言。

我与我的 agents 之间也有同样的张力。Agents 通常被直接丢进一个项目，让它们自己摸索行话。结果它们用 20 个词来表达本可以用 1 个词说清的意思。

**解决办法**是建立一种共享语言。这是一份帮助 agents 解码项目中所用行话的文档。

<details>
<summary>
示例
</summary>

这里有一个[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例（在那个固定的 commit 中仍名为 `CONTEXT.md`，那是在 skills 更改这一约定之前），来自我的 `course-video-manager` 仓库。哪一个更容易读？

- **之前**：“当一节课中的一个课时被设为‘真实’时会出现问题（即被赋予文件系统中的一个位置）”
- **之后**：“物化级联出现了问题”

这种简洁会在一次又一次的会话中持续带来回报。

</details>

这已经内置于 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。这是一场追问式访谈，但它会帮助你与 AI 建立共享语言，并将难以解释的决策记录在 ADR 中。

很难解释这有多强大。这可能是这个仓库中最酷的技巧。试一试，你就知道了。

> [!TIP]
> 共享语言还有许多减少冗长之外的好处：
>
> - **变量、函数和文件都以一致的方式命名**，使用共享语言
> - 因此，**agent 更容易在代码库中导航**
> - agent 还能**在思考上花费更少的 tokens**，因为它可以使用更简洁的语言

### #3：代码跑不通

> “始终迈出小而审慎的步伐。反馈的速度就是你的速度上限。永远不要承担过大的任务。”
>
> David Thomas 和 Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**：假设你和 agent 已经对要构建什么达成了共识。如果 agent 仍然产出垃圾怎么办？

这时你需要关注反馈回路。如果没有关于代码实际运行情况的反馈，agent 就像在盲飞。

**解决办法**：你需要通常那一套反馈回路：静态类型、浏览器访问和自动化测试。

对于自动化测试，红、绿、重构的循环至关重要。Agent 先写一个失败的测试，然后修复测试。这有助于为 agent 提供一致的反馈，让它产出好得多的代码。

我创建了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) skill**，你可以把它放进任何项目。它鼓励红、绿、重构，并为 agent 提供大量关于什么才算好测试、坏测试的指导。

对于调试，我还创建了一个 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** skill，它将最佳调试实践包装成一个有纪律的循环，并按阶段逐一把关。

### #4：我们把东西做成了一团乱麻

> “每天都为系统的设计投入精力。”
>
> Kent Beck，[Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> “最好的模块是深模块。它们通过一个简单的接口提供大量功能。”
>
> John Ousterhout，[A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题**：大多数由 agents 构建的应用都很复杂，而且难以更改。因为 agents 能极大地加快编码速度，它们也加速了软件熵的积累。代码库以前所未有的速度变得越来越复杂。

**解决办法**是采用一种全新的 AI 辅助开发方法：关注代码的设计。

这已经内置于这些 skills 的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 会就你将要涉及哪些模块向你提问，然后再创建 spec

至关重要的是，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会扫描代码库，寻找深化机会，并向你呈现候选方案。我建议每隔几天就在你的代码库上运行一次。它是一次调查，而不是一次救援：对于真正老旧的代码库，它会找到真正的候选方案，但不会替你解开那团乱麻。

### 总结

软件工程基础比以往任何时候都更重要。这些 skills 是我竭尽所能将这些基础浓缩成可重复实践的成果，帮助你交付职业生涯中最好的应用。祝使用愉快。

## 参考

这些 skills 按一个维度划分：谁可以调用它们。**用户调用**的 skills 只有在你输入时才能触达（例如 `/grill-me`）；它们的工作是编排。**模型调用**的 skills 可以由你调用，也可以由 agent 在任务适合时自动触达；它们承载可复用的纪律。用户调用的 skill 可以调用模型调用的 skills，但永远不能调用另一个用户调用的 skill。

### Engineering（工程）

我每天用于代码工作的 skills。

**用户调用**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪个 skill 或流程适合你的情况。它是这个仓库中用户调用 skills 的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：追问式访谈，同时构建你项目的领域模型，磨锐术语，并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让 issues 在分诊角色的状态机中流转。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库，寻找深化机会，以视觉化 HTML 报告呈现，然后就你选中的那个方案进行追问式访谈。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为 engineering skills 配置这个仓库（issue tracker、分诊 labels、领域文档布局）。在使用其他 engineering skills 之前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：将当前对话转化为 spec，并发布到 issue tracker。无需访谈，只综合你已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：将任何计划、spec 或对话拆解成一组曳光弹式 tickets，每个 ticket 都声明其阻塞边，并以文本形式写在本地文件中，或作为真实 tracker 上的原生阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：构建 spec 或一组 tickets 所描述的工作，每次推进一个垂直切片，并以 `/code-review` 收尾，然后再提交。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一条集成分支上实现整个 spec。由实现者 subagents 并行推进任务图中的就绪前沿，最大化并行度，然后以 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：将一大块工作（多于单个 agent 会话所能容纳的量）规划为 issue tracker 上的一张共享决策 ticket 地图，并逐一解决它们，直到通往目的地的道路变得清晰。
- **[retro](./skills/engineering/retro/SKILL.md)**：在一次会话之后，就 agent 的环境提出改进建议（导航、自动化检查、编码标准、工具等），按严重程度从高到低排列。

**模型调用**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一个一次性的原型来回答一个设计问题，可以是单个可分享的 HTML 文件，用于状态或逻辑问题；也可以是多个截然不同的 UI 变体，可通过一条路由切换。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能回归的有纪律诊断循环：构建反馈回路 → 最小化 → 提出假设 → 加装观测 → 修复 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：对照高可信度的一手来源调查一个问题，并将发现捕获为仓库中一份带引用的 Markdown 文件，以后台 agent 的形式运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：测试驱动开发，采用红、绿、重构循环。每次构建一个功能或修复一个 bug，只推进一个垂直切片。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并磨锐项目的领域模型：对照术语表质疑术语，针对边界情况进行压力测试，并就地更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：用于设计深模块的共享纪律和词汇：在一个小接口之后隐藏大量行为，置于一个干净的接缝处，并可通过该接口进行测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：自某个固定点以来对 diff 进行双轴审查：**Standards**（它是否遵循仓库的编码标准，以及 Fowler 异味基线？）和 **Spec**（它是否忠实实现了源头的 issue 或 spec？），由并行的 subagents 运行，这样两者互不污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：Pull request 正文应有的形态：一份摘要，作为让变更变得清晰的最小视觉呈现；变更前后的证据，证明它能工作；以及一次合并危险的判定（单向门还是双向门，再加上影响半径）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成一个交互式 bash 向导，引导人完成只有他们才能执行的步骤：开通基础设施、设置凭据或 CI secrets、在不熟悉的第三方仪表盘中操作，或运行一次性的迁移或切换。

### Productivity（效率）

通用工作流工具，不针对代码。

**用户调用**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：就一个计划或设计接受无情的访谈，直到决策树的每个分支都得到解决。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：将当前对话压缩成一份交接文档，以便另一个 agent 可以继续这项工作。
- **[teach](./skills/productivity/teach/SKILL.md)**：在多个会话中教授用户一个新 skill 或概念，使用当前目录作为有状态的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：将一个你无法独自回答的决策转化为一份 Markdown 问卷，供唯一能回答的人异步填写，或一起填写。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：在某条消息没有传达到位的那一刻触发。Agent 会用你所缺少的背景重新阐述，并使用你的 `GLOSSARY.md` 词汇，以通俗易懂的语言说明。

**模型调用**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：就一个计划、决策或想法无情地访谈用户，直到决策树的每个分支都得到解决。这是 `/grill-me`、`/grill-with-docs`、`/triage`、`/wayfinder` 和 `/improve-codebase-architecture` 背后可复用的访谈原语。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：为 agents 撰写文档：skills、AGENTS.md 和 CLAUDE.md，以及 agent 通过指针触达的任何文档。
