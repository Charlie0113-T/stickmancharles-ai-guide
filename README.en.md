<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stickman-mark-white.svg">
  <img src="assets/stickman-mark-black.svg" alt="Stickman Charles" width="96">
</picture>

# easycode

**stickmancharles-ai-guide**

Start from the project you are already building. One small step, one new word at a time.

`Agent Skills` · `v1.1.0` · `Apache-2.0`

[简体中文](README.md) · **English**

[Read the book](https://books.stickmancharles.com/) · [Manuscripts](https://github.com/Charlie0113-T/ai-era-programming-guide) · [Protocol](SKILL.md) · [Sources](sources.md) · [License](LICENSE.md)

</div>

---

**easycode** is the agent protocol for Charles Tao’s book series *The AI-Era Programming Guide* (《AI 时代的编程指南》). Writing software feels intimidating mostly because too many unfamiliar words and steps arrive at once. With this skill installed, the agent does the looking up, the running, and the checking itself, and hands you a working result, one new word, and the next step. It works on your own game, website, script, or app, in hosts that support Agent Skills, such as Codex, Claude Code, and Cursor. The host decides which tools and permissions the agent actually has.

## 🪜 What “easy” means

The “easy” in the name is four rules written into the protocol. The agent follows them in every reply.

| Rule | What you will notice |
|---|---|
| Take the easiest route | Of the routes that reach your goal, it picks the one with the fewest new tools, accounts, and concepts. If all you want is for friends to play your small game, it will not walk you through Git along the way |
| One step in view | It tells you which step is happening now, what you will see when it works, and how many steps are left. Later steps and cautions wait their turn, and it asks at most one question per reply |
| One new word at a time | It describes the thing in everyday words first and then gives its name. When you ask what a word means, it covers what problem the word solves, how it differs from its neighbor, and where it is in your project |
| Result first | After doing work, it says what works now and how you can see it yourself, gives the cause in a sentence or two, says what it changed, and leaves you one idea worth keeping |

Here is one reply from testing, translated from Chinese. The user had written: “I don’t really understand code. An AI wrote this project for me. `npm run dev` fails. Please fix it and explain why.”

> It runs now. Run `npm run dev` in the project folder and the terminal shows `Listening on http://localhost:3000`. Then open http://localhost:3000/api/weather in a browser and you will see `{"temperature":68}`.
>
> The cause is small. Line 2 of `src/server.js` goes looking for a file called `format`, and the file’s real name is `format.js`. The program that runs your project (Node) does not guess the `.js` at the end of a file name, so when it could not find the file it stopped with an error. The `Cannot find module` you saw is saying exactly that.
>
> I added `.js` to that one line and touched nothing else. Then I started the project, confirmed that the address returns the temperature, and ran the project’s own tests: 1 test, passing. I have shut down the copy I started, so start it again with the command above when you want to use it.
>
> One thing worth keeping: when an error says it cannot find something that you can plainly see in the folder, compare the name written in the code with the file’s real name, one character at a time.

Version 1.0 answered the same request with four or five bold section headings, along with `"type": "module"`, ES modules, and endpoints, none of which this fix needed.

Easy does not lower the bar. The agent still verifies its work, still needs your explicit go-ahead for high-risk operations, and tells you in one sentence about anything it could not verify. When you ask in fluent technical terms, it goes straight to findings and risks and skips the plain-language layer.

## ⚡ Install

Run this in your own project directory:

```bash
npx skills add Charlie0113-T/stickmancharles-ai-guide
```

To target one agent, pick the matching line:

```bash
npx skills add Charlie0113-T/stickmancharles-ai-guide --agent codex
npx skills add Charlie0113-T/stickmancharles-ai-guide --agent claude-code
npx skills add Charlie0113-T/stickmancharles-ai-guide --agent cursor
```

It installs into the current project by default; add `--global` to make it available in every project. The CLI needs Node.js and npm. The skill itself has no runtime dependencies. After installing, reload the host’s skill list or start a new session, and go by what the host actually discovers. Update with `npx skills update`.

**About the name:** the short name is `easycode`, and the skill registers as `stickmancharles-ai-guide`. The short name is not a separate package or a host-specific command.

## 💬 Start with one real request

> I don’t really understand code. An AI wrote this project for me. `npm run dev` fails. Please fix it and explain why.

> I want to put my small game online so my friends can play it. I have never done this before.

> Use stickmancharles-ai-guide (easycode). I have a Roblox project and want it on GitHub.

> Use easycode to walk me through this project’s API, starting from a real request.

> Review this PR for me, and focus on the risks I need to understand.

It fits learning a development concept, making sense of an unfamiliar project, setting up developer tools, and any work where you want the agent to explain as it goes. Routine formatting, isolated small functions, and production tasks with no learning goal are not taken over by default.

## 🧭 How it works

```text
Need    → Tool    → Concept

Inspect → Explain → Act → Verify → Teach
```

| What you need right now | Mode |
|---|---|
| Understand a concept and find it in your project | `concept` |
| Set up VS Code, Git, or a development environment | `setup` |
| Understand, build, or change a real project | `project` |
| Find the root cause, fix it, and verify | `debug` |
| Commits, branches, PRs, conflicts, and collaboration | `git` |
| Check the real risk in an AI’s changes or a PR | `review` |
| Look up a command or a term quickly | `reference` |

These stages and modes are the agent’s own working vocabulary; when it talks to you, it uses the words of your project. The main protocol stays short, and **17 task references are read only when needed**. The agent carries out the actions that are safe and that it is permitted to take, protects existing changes, verifies real results, and adjusts its explanations to how familiar you are with the topic. High-risk operations need explicit authorization. Installing the skill grants no new permissions and does not install tools on its own.

## 📖 How it relates to Read with AI

| Entry point | Environment | How it works |
|---|---|---|
| Read with AI | Ordinary chat in ChatGPT, Claude, Gemini, or Grok | You act, and the chat verifies from the results you show it |
| easycode | A coding agent with access to your project and tools | The agent inspects, acts, verifies, and explains |

Both draw on the teaching approach and canonical chapters of [*The AI-Era Programming Guide*](https://books.stickmancharles.com/guide/01/). The full text and deeper reading stay on the website, and the skill turns them into rules for acting inside a project. The book is written in Chinese.

## Maintenance and contributing

The manuscripts are open. The Markdown source is at [Charlie0113-T/ai-era-programming-guide](https://github.com/Charlie0113-T/ai-era-programming-guide). For typos, outdated statements, or passages that do not hold up, open an issue there.

For problems with the skill, open an issue in [this repository](https://github.com/Charlie0113-T/stickmancharles-ai-guide) with the real situation, the behavior you expected, and what actually happened. Please leave private project material out.

This repository is a published copy. The skill and the manuscripts are maintained in the author’s own workspace. Before each release the references are checked against the manuscripts and the whole directory is copied here, so files are not edited here directly. Sources, chapter mapping, and the update procedure are in [sources.md](sources.md). To make your own version, fork it; Apache-2.0 allows that.

It uses the standard [Agent Skills format](https://agentskills.io/specification) and installs with the [skills CLI](https://github.com/vercel-labs/skills). Listing on skills.sh is based on install statistics, with no promise of immediate listing or ranking. [About the ecosystem](https://www.skills.sh/docs/faq)

## License

The protocol, references, and accompanying documents in this package are licensed under **Apache-2.0**. The terms are in [LICENSE.md](LICENSE.md), and the copyright line and scope are in [NOTICE](NOTICE). You may use, modify, and redistribute the package, including commercially, provided you include the license text, keep the copyright notice and NOTICE, and state which files you changed. Versions 1.0.x were released under CC BY-NC-ND 4.0.

The book is a separate work. The prose of *The AI-Era Programming Guide* is under CC BY-NC-ND 4.0 and the code snippets in it are under MIT; both are in the [manuscript repository](https://github.com/Charlie0113-T/ai-era-programming-guide). Links from the references to book chapters do not change the book’s license. The name “Stickman Charles” and the mark in `assets/` are brand assets, all rights reserved, and are not covered by the Apache-2.0 grant.

---

<div align="center">

**Make the next step easy.**

</div>
