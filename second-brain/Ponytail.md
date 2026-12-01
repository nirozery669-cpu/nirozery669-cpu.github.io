---
type: tool
tags: [claude-code, skill, token-saving]
created: 2026-12-01
updated: 2026-12-01
repo: https://github.com/DietrichGebert/ponytail
version: ebd8654
license: MIT
summary: "Lazy senior dev" mode, which writes the minimum code that works
---
# Ponytail
Before writing code it climbs a ladder: does this need to exist? Is it in the stdlib? A native feature? An installed dependency? Can it be one line? Only then does it write the minimum.
Modes: `lite` / `full` (default) / `ultra`. Commands: `/ponytail`, `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`.
Claimed results: about 54% less code and 22% fewer tokens. An independent benchmark (Stet) found no clear cost saving.

**Downloaded:** `.claude/skills/ponytail*` (6 skills)
**Full install with always-on hooks (laptop):**
```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```
Part of [[Claude Plugins MOC]].
