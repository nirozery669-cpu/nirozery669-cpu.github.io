---
type: source
tags: [source, instagram, garmin, claude-code, running]
created: 2026-12-01
updated: 2026-12-01
url: https://www.instagram.com/reel/DfUezdXRnlQ/
author: "@krudd.jr (Kevin Rudd, Athlete AI)"
summary: Garmin's new personal API token lets Claude read your own Garmin data (activities, recovery) directly
---
# Reel: Connect Garmin to Claude with a personal API token (@krudd.jr)

**No skills or plugins in this one.** It shows a data connection instead.

What the video shows (from the transcript):
1. Garmin released a **personal API token** that lets you officially connect your data to Claude or ChatGPT.
2. Go to developer.garmin.com, then **Garmin Connect Developer Program**, and log in to your Garmin account.
3. Create a personal key and pick a **1-year expiration**, so you don't have to renew it every 30 days.
4. Copy the key into a `.env.local` file in your project, so Claude Code can use it.
5. Result: every activity going back years (1,600 activities since 2021 in the video), pace over time, and recovery data.

The step-by-step prompt he pastes into Claude only appears on screen. It isn't in the transcript, and he sends it to people who comment "GARMIN".

⚠️ The key is a secret: keep `.env.local` in `.gitignore` and never commit it.

## Already connected
- Garmin through the **athletedata** connector (its plan isn't active right now, so it doesn't return data)
- **Strava** connector

Related: [[Claude Plugins MOC]]
