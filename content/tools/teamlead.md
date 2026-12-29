---
title: 'teamlead'
name: 'teamlead'
subtitle: 'Parallel task lines for coding-agent CLIs'
slug: 'teamlead'
description: 'teamlead turns one goal into dependency-aware task lines, runs them through Claude Code, Codex or OpenCode, checks the artifacts each line declared, resumes unfinished lines after an interruption and merges one report.'
website: 'https://github.com/LittleChenLiya/teamlead'
logo_url: ''
category: 'ai-agents'
category_name: 'AI Agents'
price: 'Free'
featured: false
date: '2026-12-14'
tags: [orchestration, coding_agents, cli, multi_agent, developer_tools]
---

teamlead is an open-source CLI that coordinates coding agents you already have installed and logged in. You give it one goal; a planner splits that goal into task lines with explicit dependencies, lines with no dependency run at the same time, and each line is executed by Claude Code, Codex or OpenCode. Before a line counts as done, teamlead checks that the files or command output it declared actually exist. The run ends with one merged report and a cost line.

The project is less a new agent and more a run record. State lives under `~/.teamlead/state`, so a killed process or a restarted host can be resumed and only unfinished lines run again. It ships as a CLI, an MCP server (`teamlead mcp`) and a DeepSeek Harness plugin, has zero runtime dependencies and requires Node 22.15 or newer. A read-only demo (`npx -y @xiangyixie/teamlead demo`) and a `doctor` command make the first run cheap to try.

It is early 0.x software. Standalone runs enforce call and token caps but have no approval gate, so review still matters; approval cards exist only in the host plugin mode. It is not a sandbox, it does not schedule across machines, and the community is small. It is most useful to people who already run several agent sessions a day and want the plan, the checks and the summary in one place.
