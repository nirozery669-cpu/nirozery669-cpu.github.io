---
type: tool
tags: [claude-code, router, not-a-skill]
created: 2026-12-01
updated: 2026-12-01
repo: https://github.com/diegosouzapw/OmniRoute
summary: Local AI gateway that falls back from Claude to other or free models when your quota runs out
---
# OmniRoute
**Not a skill.** It's a local server (localhost:20128) that Claude Code routes through: subscription, then API key, then cheap models, then free ones.
It was not downloaded (1.2 GB server, and it needs your accounts and keys). To install on the laptop:
```
git clone https://github.com/diegosouzapw/OmniRoute.git && cd OmniRoute && npm install && npm run dev
```
Then add to Claude Code's settings.json: `ANTHROPIC_BASE_URL=http://localhost:20128` plus an OmniRoute key.
⚠️ Routing your Claude subscription through a third-party proxy, and the "free" providers, may break their terms of service. Check before using.
Part of [[Claude Plugins MOC]].
