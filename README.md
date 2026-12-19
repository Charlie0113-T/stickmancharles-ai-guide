<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stickman-mark-white.svg">
  <img src="assets/stickman-mark-black.svg" alt="Stickman Charles" width="96">
</picture>

# easycode

**stickmancharles-ai-guide**

从你正在做的项目开始，一次一小步，一次一个新词。

`Agent Skills` · `v1.1.0` · `Apache-2.0`

**简体中文** · [English](README.en.md)

[在线阅读](https://books.stickmancharles.com/) · [书稿仓库](https://github.com/Charlie0113-T/ai-era-programming-guide) · [工作协议](SKILL.md) · [知识来源](sources.md) · [许可](LICENSE.md)

</div>

---

An agent skill that makes software work easy to follow: one small step and one new word at a time, on the project you are already building.

**easycode** 是 Charles Tao《AI 时代的编程指南》的 Agent 操作协议。写代码让人发怵，多半是陌生的名词和步骤一次来得太多。装上它以后，Agent 自己去查、去跑、去验证，交到你手里的是一个能跑的结果、一个新词和下一步。它围绕你的游戏、网站、脚本或应用干活，适用于兼容 Agent Skills 的 Codex、Claude Code、Cursor 等环境；实际权限与工具由宿主提供。

## 🪜 easy 指什么

名字里的 easy 是写进协议的四条规则，Agent 每次回复都照做。

| 规则 | 你会遇到的样子 |
|---|---|
| 走最省事的路 | 能到达目标的几条路里，挑新工具、新账号、新概念最少的那条。你只想让朋友玩到你的小游戏，它不会顺手拉你学一遍 Git |
| 一次只看一步 | 它告诉你现在做哪一步、做成了会看到什么、后面还剩几步。后面的步骤和提醒轮到了再说，每次最多问你一个问题 |
| 一次只认一个新词 | 先用大白话讲这东西是干什么的，再报出它的名字。你主动问一个词，它会讲清这个词解决什么问题、和旁边的词差在哪、在你的项目里的哪儿 |
| 做完先说结果 | 先说现在能用了、你怎么亲眼看到，再用一两句话讲原因，接着是它改了什么，最后留一个值得记住的点 |

下面是测试里的一次回复。用户说的是「我不太懂代码，这个项目是 AI 帮我写的。npm run dev 报错了，帮我修好，也解释一下原因。」

> 现在能跑了。在项目文件夹里运行 `npm run dev`，终端会显示 `Listening on http://localhost:3000`。再用浏览器打开 http://localhost:3000/api/weather，就能看到 `{"temperature":68}`。
>
> 原因很小：`src/server.js` 的第 2 行要去找一个叫 `format` 的文件，而这个文件的真名是 `format.js`。运行你项目的程序（Node）不会替你猜文件名后面的 `.js`，找不到就停下来报错了，你看到的 `Cannot find module` 说的就是这件事。
>
> 我只在那一行补上了 `.js`，别的文件都没动。改完后我启动了项目，确认网址能返回温度，又跑了项目自带的测试，1 个测试，通过。我自己启动的那一次已经关掉了，你要用的时候照上面的命令再启动一次就行。
>
> 值得记住的一点：报错说"找不到某个东西"，而你在文件夹里明明看得见它，就把代码里写的名字和文件的真名一个字一个字对一遍。

1.0 版面对同一个请求，回复分成四到五个加粗小标题，还带着 `"type": "module"`、ES 模块、接口这些修这个错用不上的词。

easy 不降低标准。验证照做，高风险操作照样要你明确点头，没验证到的地方它会用一句话告诉你。你用熟练的术语提问时，它直接讲结论和风险，不做科普。

## ⚡ 安装

在你自己的项目目录里运行：

```bash
npx skills add Charlie0113-T/stickmancharles-ai-guide
```

指定 Agent 时，选择对应的一行：

```bash
npx skills add Charlie0113-T/stickmancharles-ai-guide --agent codex
npx skills add Charlie0113-T/stickmancharles-ai-guide --agent claude-code
npx skills add Charlie0113-T/stickmancharles-ai-guide --agent cursor
```

默认安装到当前项目；需要所有项目可用时加 `--global`。CLI 需要 Node.js/npm，Skill 本身没有运行时依赖。安装后重新载入宿主的 Skill 列表或开启新会话，以实际发现结果为准。更新使用 `npx skills update`。

**命名说明：** 简称是 `easycode`，安装后注册的 Skill 名称是 `stickmancharles-ai-guide`。简称不是另一个安装包或平台专属命令。

## 💬 从一句真实需求开始

> 我不太懂代码，这个项目是 AI 帮我写的。npm run dev 报错了，帮我修好，也解释一下原因。

> 我想把我的小游戏放到网上让朋友玩，我完全没弄过。

> 使用 stickmancharles-ai-guide（easycode）。我有一个 Roblox 项目，想放 GitHub。

> 用 easycode 带我读懂这个项目的 API，从真实请求开始。

> 帮我 review 这个 PR，重点讲我需要理解的风险。

它适合学习开发概念、理解陌生项目、配置开发工具，以及希望 Agent 一边做一边解释的实践。普通格式化、孤立小函数、没有学习目标的生产任务不会因此默认被接管。

## 🧭 工作方式

```text
真实需求 → 合适工具 → 理解概念
Need     → Tool     → Concept

Inspect → Explain → Act → Verify → Teach
检查       说明       执行    验证      理解
```

| 你当前需要什么 | Mode |
|---|---|
| 理解概念，并在项目里找到它 | `concept` |
| 配置 VS Code、Git 或开发环境 | `setup` |
| 理解、构建或修改真实项目 | `project` |
| 找到根因，修复并验证 | `debug` |
| commit、branch、PR、冲突与协作 | `git` |
| 检查 AI 修改或 PR 的实际风险 | `review` |
| 简短查命令或术语 | `reference` |

这些阶段和 Mode 是 Agent 自己的工作词汇，它跟你说话时用的是你项目里的词。主协议保持精炼，**17 个任务 reference 按需读取**。Agent 会完成安全且有权限执行的动作，保护已有修改，验证真实结果，并按你的熟悉程度调整解释。高风险操作需要明确授权；安装 Skill 不会授予新权限，也不会自动安装一切工具。

## 📖 与 Read with AI 的分工

| 入口 | 环境 | 工作方式 |
|---|---|---|
| Read with AI | ChatGPT、Claude、Gemini、Grok 普通 Chat | 用户执行，Chat 根据展示的结果验证 |
| easycode | 能访问项目和工具的 Coding Agent | Agent 检查、执行、验证，并解释 |

两者共享[《AI 时代的编程指南》](https://books.stickmancharles.com/guide/01/)的教学思想与 canonical 章节。完整教材和深入阅读留在网站；Skill 将它们转化为项目中的行动规则。

## 维护与贡献

书稿是开源的，Markdown 原文在 [Charlie0113-T/ai-era-programming-guide](https://github.com/Charlie0113-T/ai-era-programming-guide)。书里有错字、过时的说法或讲不通的地方，去那里开 Issue。

Skill 的问题在[本仓库](https://github.com/Charlie0113-T/stickmancharles-ai-guide)开 Issue，写明真实场景、你期待的行为和实际结果。不要提交私密项目资料。

本仓库是发布副本。Skill 和书稿在作者的同一个工作区里维护，每次发布前对照书稿检查 reference 的来源，再把整个目录完整复制过来，所以这里的文件不单独修改。来源、章节映射和更新流程见 [sources.md](sources.md)。想改成你自己的版本，直接 fork，Apache-2.0 允许。

采用标准 [Agent Skills 格式](https://agentskills.io/specification)，使用 [skills CLI](https://github.com/vercel-labs/skills)安装。skills.sh 的展示基于安装统计；不承诺即时收录或排名。[生态说明](https://www.skills.sh/docs/faq)

## 许可

Skill 包里的协议、references 和随附文档采用 **Apache-2.0**，条款见 [LICENSE.md](LICENSE.md)，版权行与适用范围见 [NOTICE](NOTICE)。你可以使用、修改、再分发，也可以商用，条件是附上许可证文本、保留版权声明和 NOTICE，并注明你改过哪些文件。1.0.x 版本采用的是 CC BY-NC-ND 4.0。

书是另一件作品。《AI 时代的编程指南》的正文采用 CC BY-NC-ND 4.0，书中代码段采用 MIT，都在[书稿仓库](https://github.com/Charlie0113-T/ai-era-programming-guide)。references 末尾指向章节的链接不改变书的许可。「Stickman Charles」这个名字和 `assets/` 里的标志是品牌资产，保留所有权利，不在 Apache-2.0 的授权范围内。

---

<div align="center">

**Make the next step easy.**

</div>
