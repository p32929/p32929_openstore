---
title: allswap
icon: screenshots/allswap/icon.png
screenshots:
  - screenshots/allswap/1.png
category: Developer Tools
kind: personal
summary: One account switcher and usage dashboard for AI coding CLIs like Claude Code, Codex, Copilot, Kiro and Cursor. Switches before you hit limits
tags: [Account switcher, Claude Code, Codex, GitHub Copilot, Cursor, Kiro, Usage dashboard, Rate limits, CLI, npm]
website: https://www.npmjs.com/package/allswap
source: https://github.com/p32929/allswap
license: MIT

platforms:
  CLI:
    - version: "0.3.10"
      date: 2026-12-23
      url: https://www.npmjs.com/package/allswap/v/0.3.10
    - version: "0.3.2"
      date: 2026-12-19
      changelog: An arrow shows which account a tool just switched to; accounts are listed A to Z by email
      url: https://www.npmjs.com/package/allswap/v/0.3.2
    - version: "0.3.1"
      date: 2026-12-19
      changelog: A countdown to the next auto check, and when usage was last checked
      url: https://www.npmjs.com/package/allswap/v/0.3.1
    - version: "0.2.0"
      date: 2026-12-18
      changelog: Full-screen usage dashboard, auto mode, and support for many more AI coding tools
      url: https://www.npmjs.com/package/allswap/v/0.2.0
---

allswap is one account switcher and usage dashboard for the popular AI coding command-line tools. Keep several accounts for Claude Code, Codex, Copilot, Kiro, Cursor and more, see how much is left on each one, switch with one key, and let auto mode move you to the next account before you hit a limit.

1. **One dashboard for every account:** bars show what is left and used, and when each limit resets.
2. **Switch with one key:** pick an account and press enter.
3. **Add and sign in again** using each tool's own login.
4. **Auto mode:** every 7 minutes it checks usage and switches at 95% used, using the account that resets soonest first.
5. **15 tools supported,** including Claude Code, Codex, GitHub Copilot, Kiro, Cursor, Antigravity, Kilo Code and Mistral Vibe.
6. **Safe:** saved logins stay on your computer in your system's secure store. It never logs you out, and it saves your current login before every switch.
7. **Works on macOS, Linux and Windows** (some tools are macOS only).

## Install

You need Node.js 22.5 or newer.

```sh
npm i -g allswap
```

Then run `allswap`, or the short name `aswap`. Run `aswap auto` to keep switching in a terminal, or `aswap <tool> switch <n|email>` to switch one tool by hand.
