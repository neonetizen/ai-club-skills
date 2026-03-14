# Claude Skills Demo — AI Club

## Context

This project is a live demo for an AI club showing the difference between:

- **Claude with skills**: has access to specialized tools, slash commands, and capabilities that extend what it can do out of the box
- **Claude without skills**: limited to its base capabilities — no custom tools, no slash commands, no extended integrations

The goal is to show how skills dramatically expand what Claude can accomplish in a coding environment.

## What "Skills" Are

Skills are custom capabilities layered on top of Claude Code. They can include:
- Slash commands (`/commit`, `/review-pr`, etc.) that trigger pre-built workflows
- MCP (Model Context Protocol) server integrations (e.g., Gmail, Google Calendar, web search)
- Domain-specific agents and tools

## Available Skills in This Demo

- `/commit` — smart git commit workflow
- `/simplify` — reviews changed code for quality and efficiency
- `/loop` — runs a prompt or command on a recurring interval
- `/claude-api` — builds apps using the Claude/Anthropic SDK
- `/keybindings-help` — customize Claude Code keyboard shortcuts
- Web search and web fetch via `WebSearch` / `WebFetch`
- Gmail integration (read, draft, search)
- Google Calendar integration (list events, create/update/delete, find free time)

## Demo Talking Points

1. **Without skills**: Claude answers from memory, can't look things up live, can't trigger multi-step workflows, can't integrate with external services.
2. **With skills**: Claude can search the web in real time, interact with Gmail/Calendar, run recurring tasks, follow opinionated workflows for common dev tasks, and more.
3. Skills are composable — you can add your own, share them, and chain them together.
