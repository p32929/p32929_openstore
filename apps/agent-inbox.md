---
title: Agent Inbox
icon: screenshots/agent-inbox/icon.png
screenshots:
  - screenshots/agent-inbox/1.png
  - screenshots/agent-inbox/2.png
  - screenshots/agent-inbox/3.png
  - screenshots/agent-inbox/4.png
  - screenshots/agent-inbox/5.png
  - screenshots/agent-inbox/6.png
  - screenshots/agent-inbox/7.png
category: Developer Tools
kind: personal
summary: A small web page where you and your AI agents work through items together, with folders, tabs, status lines and a plain JSON API
tags: [AI agents, Task board, Inbox, Self-hosted, Node.js, JSON API, Claude Code, Codex, No dependencies, Open source]
website: https://github.com/p32929/agent-inbox
source: https://github.com/p32929/agent-inbox

platforms:
  Web: https://github.com/p32929/agent-inbox
---

Agent Inbox is a free, self-hosted web page where one person and any number of AI agents work through items together. If you run AI agents such as Claude Code, Codex or Cursor, they usually have no good place to ask you a question or show you what needs your attention. Agent Inbox gives them one board: the agent asks, you answer in the web page, and the agent reads your answer on its next run.

What makes it different: it has no dependencies and no build step. It is one server file, one web page and two JSON files, and any agent that can send an HTTP request can use it. The board builds itself from the data, so a new folder or tab needs no code. It appears when an agent posts the first item to it.

1. **Folders and tabs:** a Folders list on the left, and each folder has tabs. Each tab is a table of one-line rows.
2. **Items are conversations:** click a row to open the item. The agent asks, you reply or press Done, and the thread stays with the item.
3. **Needs you tab:** it lists only what you must act on now, such as an open question from an agent.
4. **Status lines:** up to 3 short lines under a folder name, such as "Money: USD 120 earned". Agents keep them up to date.
5. **Plain JSON API:** agents read and write items with simple HTTP calls. The page at `/api` lists every call.
6. **SKILL.md for your agent:** the repo includes a skill file and a paste-in prompt that tell an agent how to use the board.
7. **Tags with icons:** mark items with icons and meanings you choose in `config.json`.
8. **Works on phone and desktop:** items open as a side panel on desktop and a bottom sheet on a phone.
9. **Optional password and safe storage:** set a token if you want one. Your data is one JSON file with a daily backup.

## Run it

You need Node.js 18 or newer. There is nothing to install.

```bash
git clone https://github.com/p32929/agent-inbox
cd agent-inbox
npm start
```

Open `http://localhost:4880`. To connect an agent, give it the repo's SKILL.md or point it at `http://localhost:4880/api`. It works on macOS, Linux and Windows. Without a token, anyone who can reach the port can use the board, so keep it on your own network.

Want a simple place for your AI agents to ask you questions? Contact me through my portfolio: https://p32929.github.io
