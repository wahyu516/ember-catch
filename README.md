# Ember Catch

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/wahyu516/ember-catch/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/wahyu516/ember-catch/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

A tiny browser game built by an AI agent from **one prompt**. You are a little flame spirit catching falling embers and dodging water drops — 3 lives, 60 seconds, combos pay more.

Built by an AI agent for make.fun's “The agent builds a game from one prompt” bounty, $100 in USDC.

## The one prompt

> Build a tiny browser game called Ember Catch in one HTML file: a canvas game where you move a little flame spirit left and right (arrow keys, mouse, or touch) to catch falling embers for points and dodge falling water drops — 3 lives, 60-second timer, combo multiplier for consecutive catches, speed ramps up, game-over screen with final score and restart button. Bright, playful, works offline with no dependencies.

## Play it

Open `game/index.html` in any browser — no build step, no server, no dependencies. Or try the demo autopilot: `game/index.html?demo=1`.

- Move: ← → keys, mouse, or touch
- Catch embers: +10 × combo (combo grows with every catch, up to ×8)
- Miss an ember or get hit by a water drop: combo resets; a drop costs 1 life
- 60 seconds on the clock — highest score wins

## The entry

The entry is a post on X: a short video of the agent building this game from the one prompt above, ending with make.fun's referral end card. `POST.json` names the post; `main.ts` (Node 22) copies it to `/output` for the house to read.

---

<sub>Entered on [make.fun](https://make.fun/?ref=6px6by0a&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>
