# Agent Workflows & Self-Hosted Tools

I'm Leon Gu (piave), an automotive electronics engineer in Shanghai and an independent builder. Outside work I design and run personal AI-agent automation and self-hosted services — systems that have to work every day, not demos.

## What I run

### Personal AI-agent operations
A long-running agent setup that handles my daily briefings, investment and news monitoring, reminders, and scheduled checks. Design principles: alert only when something actually changes, verify before claiming success, and route bulk work (summarizing, tagging, translation) to cheaper models while reserving stronger models for decisions and review. It includes a golden-task regression suite so workflow changes are measured, not guessed.

### Content pipelines
- WeChat article archiving: fetch, clean to Markdown, and archive to two note systems with read-back verification.
- Self-hosted RSSHub instance feeding custom readers, including a mobile news reader with in-page reflow, cached article bodies, and interest tagging.
- Telegram channel watches that summarize new posts into a daily digest.

### Self-hosted infrastructure
A small VPS fleet running DNS filtering, note services, and proxy nodes, with encrypted backups to cloud storage, uptime monitoring, and configuration snapshots I can restore from. Everything is scripted and checked automatically; failures report themselves instead of failing silently.

### Small hardware integrations
Daily quote pushes to an e-ink display device, driven by the same agent automation.

## Stack

Python, Docker, Cloudflare, Tailscale, LLM APIs (multi-model routing), MCP servers and custom connectors.

## What I want to build with Grok

I'm applying to Grok for Builders to bring Grok Build, Grok Bot, and the Grok API into this setup: coding agents for my automation scripts, a bot that can run long tasks on its own machine, and API access for the monitoring and summarization pipelines above. I share what I build on X (@leaveswhite) and I'm happy to give detailed feedback on agent workflows.
