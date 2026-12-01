---
title: "Doctrina Is Live: Rules and Skills for LLM Coding Agents"
date: 2026-12-01 10:00:00 -0700
categories: [intro]
project: doctrina
kind: Launch
description: "Doctrina's website is live: 24 rules and 11 skills that any repository can copy for its AI coding agent, and two free courses, LUA101 and PE101."
---

# [Doctrina is live: rules and skills for coding agents, and two free courses](https://jabbott.dev/Doctrina/)

**Doctrina's website went live at [jabbott.dev/Doctrina](https://jabbott.dev/Doctrina/) on November 30, 2026.** Doctrina is my library of rules and skills for large language model (LLM) coding agents. These are programs, such as Claude Code and Codex, that read, write, and run code in a repository while you direct them. Any repository can copy a rule or skill and fill in the details that are specific to it. The website also hosts two free, self-paced courses that I built with Doctrina's own course skill.

<img width="1200" height="630" alt="Doctrina's banner: the name Doctrina above the line Rules, skills, and courses for LLM coding agents, and the website's four sections: skills, rules, LUA101, and PE101" src="https://jabbott.dev/Doctrina/assets/img/share-doctrina.png" />

*The website has a page for the skills, a page for the rules, and a site for each course.*

The counts in this post describe the [Doctrina repository](https://github.com/jabbott-iii/Doctrina) at commit [`5e9ad3a`](https://github.com/jabbott-iii/Doctrina/commit/5e9ad3a) of December 1, 2026.

## Why rules and skills

A coding agent follows whatever instructions a repository gives it, so the quality of its work depends on those instructions. Writing them again for every repository takes time, and the copies drift apart. Doctrina keeps one general version of each standard, and no rule or skill names a particular project. Each repository copies what it needs and fills in only the details that differ.

## Rules

A rule is a Markdown file of standards that the agent follows while it works. Claude Code reads the rules in a repository's `.claude/rules/` folder on its own. For an agent that doesn't, such as Codex, the repository names its rules in its instructions file, such as `AGENTS.md`.

Each rule starts with a **Project details** section of `[FILL IN: …]` placeholders. The writing rule, for example, asks for the project's name, where its text lives, and the command that previews it. If a value is still a placeholder, the rule tells the agent to work it out from the repository. The agent also tells you which values are missing.

A rule can also limit itself to certain files. Its front matter (the YAML block at the top of the file) can list `paths` patterns. The agent then applies the rule only to files that match one of them. The Rust rule, for example, applies only to `*.rs` files and to the configuration files of Cargo, Rust's build tool, and its linters.

The 24 rules fall into four groups:

- **Writing and working:** writing, commits, pair programming, roadmap and documentation, and teaching materials
- **Code quality:** testing and dependencies
- **Languages:** C, C++, C#, Go, Java, Kotlin, Lua, PHP, Python, Ruby, Rust, and TypeScript with JavaScript
- **Platforms and frameworks:** the web front end, Android with Jetpack Compose, Kotlin Multiplatform, Swift with SwiftUI, and Dart with Flutter

Rules can rely on each other. The language rules take their standards for comments and error messages from the writing rule, so a repository adopts both. The [Rules page](https://jabbott.dev/Doctrina/rules/) says what each rule relies on.

## Skills

A skill is a folder with a `SKILL.md` file that teaches the agent a whole task. You start it with a slash command, a command typed in the agent's chat that begins with `/`. Every Doctrina skill sets `disable-model-invocation: true` in its front matter, so the agent never starts one on its own. A skill has no project details of its own: it uses the values of the rules it relies on.

The 11 skills, by their slash commands:

- `/build-roadmap-and-docs`: writes a project's core documents, decision records, and a roadmap of milestones with checkable tasks
- `/next-task`: works through that roadmap one task at a time, and ticks a task only when its checks pass
- `/fix-doc-drift`: finds statements in the documentation that no longer match the code and corrects them
- `/draw-diagrams`: draws architecture diagrams as Mermaid (a text format for diagrams) in Markdown
- `/phase-gates`: groups the roadmap's tasks into phases, gives each phase a gate of checkable criteria, and checks a gate when you ask
- `/sweep-code`: finds bugs and dead code, and proves each finding before changing anything
- `/security-sweep`: finds and patches security vulnerabilities, starting from a threat model (a list of what an attacker would want and where data comes in)
- `/simplify-code`: shortens convoluted code without giving up any behavior
- `/build-course`: builds a whole course from a description, from the syllabus to the exams
- `/build-language-packs`: translates an app's text into nine languages as drafts for a fluent reviewer
- `/set-up-github`: writes the files GitHub reads, such as code-scanning and Dependabot settings, `SECURITY.md`, and issue forms

The skills that change code (`/sweep-code`, `/security-sweep`, and `/simplify-code`) show their findings first and change only what you approve. The [Skills page](https://jabbott.dev/Doctrina/skills/) describes each one in full.

## Adopting a rule

These steps adopt the writing rule. To adopt another rule, replace `writing.md` with its file name.

1. Clone Doctrina and move into it:

   ```bash
   git clone https://github.com/jabbott-iii/Doctrina.git
   cd Doctrina
   ```

   The rules are in `rules/` and the skills in `skills/`.

2. Create the rules folder in your repository, if it doesn't exist yet:

   ```bash
   mkdir -p path/to/repository/.claude/rules
   ```

3. Copy the rule into that folder:

   ```bash
   cp rules/writing.md path/to/repository/.claude/rules/writing.md
   ```

4. Open the copy and replace every `[FILL IN: …]` value under **Project details**.
5. Check that no placeholders are left:

   ```bash
   grep -n '^- \*\*.*\[FILL IN' path/to/repository/.claude/rules/writing.md
   ```

   The command prints nothing when every value is filled in.

Claude Code loads the rule from its next session on. To adopt a skill, adopt the rules it relies on first, then copy its folder into `.claude/skills/` with `cp -r`. Codex reads skills from `.agents/skills/` instead.

## Two free courses

Each course is a Jupyter Book: a website built from Markdown pages and Jupyter notebooks. A notebook is a document that mixes text with code you can run. Both courses have readings, notebook labs, practice exercises, self-tests with answers, and programming assignments. Both end with a capstone project.

| Course | Takes you from | Modules | Labs | Self-tests | Assignments |
| --- | --- | --- | --- | --- | --- |
| [LUA101: Lua 5.4 Full Course](https://jabbott.dev/Doctrina/lua101/) | Your first Lua 5.4 program to embedding Lua in C | 14 | 14 | 2 | 5 and a capstone |
| [PE101: Prompt Engineering from First Prompt to Coding Agents](https://jabbott.dev/Doctrina/pe101/) | Your first prompt to configuring a coding agent | 13 | 13 | 3 | 5 and a capstone |

LUA101 needs a Python environment for its notebook labs and a Lua 5.4 interpreter with LuaRocks, Lua's package manager. It covers the language, then performance, Lua's C API, and sandboxing code you don't trust.

PE101 needs only a Python environment. No part of it calls a model, so you need no account or API key, and no network connection after setup. It covers how models turn a prompt into text, writing and evaluating prompts, and tools and agents. It also covers prompt injection: text that arrived as data being followed as an instruction. It ends with directing and configuring Claude Code.

Both courses assume you can already program. Each starts with a setup page and keeps an errata page of corrections, newest first.

## How the website is built

A Python script, `site/build.py`, builds the website, and a GitHub Actions workflow deploys it to GitHub Pages on every push to `main`. The Rules and Skills pages come from the lists in Doctrina's README and from each file's front matter. The build stops if a rule or skill is missing from those lists. It also stops if a link on the home, Rules, or Skills page leads nowhere.

The build also prepares every page for search engines and AI assistants. Each page gets a canonical URL, link-preview tags, and structured data (machine-readable facts about the page, in schema.org's vocabulary). The site has its own `sitemap.xml`, dated by the last commit to each page's source. Its [llms.txt](https://jabbott.dev/Doctrina/llms.txt) summarizes the site for language models and links to the Markdown file of every rule and skill.

## Licenses

The rules, skills, and code are under the MIT License. The courses' text and figures are under the Creative Commons Attribution 4.0 International license (CC BY 4.0). It lets you share and adapt them as long as you credit the source.

The [source is on GitHub](https://github.com/jabbott-iii/Doctrina), and Doctrina now has a card under Projects on the [home page]({{ '/' | relative_url }}).

Thank you for following along!
