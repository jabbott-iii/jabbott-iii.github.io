---
title: "rustedscreep v1.0.0 Is Out: A Rust Bot That Runs a Screeps Colony on Its Own"
date: 2026-12-14 12:00:00 -0700
categories: [intro]
project: rustedscreep
kind: Release
description: "rustedscreep v1.0.0, a Rust and WebAssembly bot for Screeps: World, is out with all 13 roadmap phases done. It runs a colony live on the official server."
---

# [rustedscreep v1.0.0: a Rust bot for Screeps: World, compiled to WebAssembly](https://github.com/jabbott-iii/rustedscreep/releases/tag/v1.0.0)

**[rustedscreep](https://github.com/jabbott-iii/rustedscreep) v1.0.0 is released.** It is a bot for [Screeps: World](https://screeps.com), a massively multiplayer online strategy game. In Screeps: World, you write the code that runs your units, called creeps, instead of steering them by hand. rustedscreep is written in Rust and compiled to WebAssembly (wasm), a binary format that the game's JavaScript runtime can load and run. It is built for the game's official public servers, not private ones, and it runs a colony on shard3, one of the official server's separate worlds.

v1.0.0 is the first release with every phase of the bot's roadmap done: 13 phases, P0 through P12. The last one passed on December 13, 2026, and the release went out on December 14 in four places:

- the [v1.0.0 GitHub release](https://github.com/jabbott-iii/rustedscreep/releases/tag/v1.0.0), with the three files to upload to the game and their SHA-256 sums
- three crates (Rust packages) on crates.io: [rustedscreep-consts](https://crates.io/crates/rustedscreep-consts), [rustedscreep-core](https://crates.io/crates/rustedscreep-core), and [rustedscreep-wasm](https://crates.io/crates/rustedscreep-wasm)
- a container image, `ghcr.io/jabbott-iii/rustedscreep:1.0.0`, that holds the same three files
- an item in the Steam Workshop of Screeps: World

Every feature in this post is built and tested, but not every one has run in the live game yet. No squad has fought another player, and the bot hasn't claimed a second room. The section "What hasn't run live yet" explains why.

## Game rules the bot is built around

A few game rules shape the whole design. The game runs in ticks: one tick is one game turn, and every player's code runs once in each tick. The game also rations how much CPU time each player's code may use. A free account gets 20 CPU a tick.

CPU a player doesn't use goes into a reserve called the bucket, which holds up to 10,000. A busy tick can draw on the bucket, up to 500 CPU in one tick. Each action the code gives a creep or structure, such as a move or a harvest, is called an intent, and the game charges a flat 0.2 CPU for each one. So the bot's CPU splits into two parts: the work it does itself to read the game and decide, and the intents it issues.

Rooms matter too. Energy comes from sources, deposits in each room that refill over time, and a spawn is the structure that turns energy into creeps. Each room you own has a controller, and spending energy on it raises the room's controller level from 1 to 8. Each level unlocks more structures, such as extensions, which hold extra energy for making creeps.

## What the bot does

- **It starts a room from its first spawn.** With no creeps, it makes workers that harvest, fill the spawn, upgrade the controller, and build. As the room's level rises, miners that stay at each source, haulers, and links (structures that send energy across the room) take over moving the energy.
- **It plans the whole base:** spawns, extensions, roads, towers, the line of ramparts (walls that its own creeps can pass), and the late-game structures once the room's level allows them.
- **It mines neighboring rooms it doesn't own.** It scouts them, picks the ones that pay, and sends creeps to mine them. When armed enemies show up, it sends defenders only if a combat simulation says they win; otherwise its creeps come home.
- **It defends its rooms.** Towers fire and heal under the combat simulation's choices, and the bot makes ranged defenders when the towers can't win. It activates safe mode, which stops other players' creeps from harming anything in the room for a while, when a core structure would fall.
- **It expands.** It keeps an atlas of the rooms nearby and ranks the rooms it could claim. When the game's limits allow another room, it sends a claimer (a creep that takes over a room's controller) and builders.
- **It runs the late game.** It mines minerals, runs lab reactions that make boosts (compounds that strengthen a creep's body parts), and compresses surplus minerals into bars in the factory. It also processes power, a resource that raises the account's power level, and runs power creeps, the account's hero units.
- **It trades on the market.** It buys the minerals its labs need and sells its surplus, within price, volume, and credit limits. When its labs run short of a mineral, it buys at any price that leaves the account's credits above a set floor.
- **It attacks other players.** It ranks the rooms nearby that other players own, plans a squad and its boosts, and launches only when a combat simulation says the attack pays. It also sends a siege breaker, one armored creep that dismantles its way to the nearest structure the enemy's economy runs on, such as a spawn or a lab.
- **It spends CPU by priority.** Spawning, defense, and harvesting always run. Hauling, upgrading, and building stop when the bucket is critically low, and planning, scouting, and trading run only when the bucket has CPU to spare.

Attacks and trading are on by default. An attack hits a real player's room, and the market spends the account's credits. If you run the bot, you can turn either off in the game's console:

```js
rustedscreep.configSet("offense.enabled", false)
rustedscreep.configSet("market.enabled", false)
```

## Measured on the live server

These numbers come from the bot's own console readouts on shard3, on a free account with the 20 CPU limit. Each was taken while the bot was being built, so each describes the build of its date, not v1.0.0 itself.

| Measurement | Result | Room level |
| --- | --- | --- |
| Ticks from a fresh room to level 3, with no manual commands | 4,555–6,105 | 1–3 |
| CPU a tick, in total | 1.29–1.34 | 4 |
| CPU a tick for the bot's own work, without intents | 0.24–0.25 | 4 |
| CPU a tick for the bot's own work, with three caches off | 0.49 | 4 |
| Share of each source's energy harvested, over 11 cycles | 96.3% and 98.2% | 4 |
| Ticks between a miner's death and its replacement starting work | 0, over 5 handovers at each of two sources | 5 |
| Ticks a spawn sat idle while a creep was waiting to be made | 0 of 20,537 | 5 |
| CPU a tick without optional work, averaged over 1,500 ticks | 1.53 | Not recorded |

The rows are in the order they were measured, between November 15 and December 1, 2026. The level 3 time is from November 15, the three CPU figures from November 16, and the harvest share from November 17. The miner handovers are from November 20, the spawn's idle time from November 21, and the last row from December 1.

A source refills its energy every 300 ticks, and the harvest figure is the share of each refill the miners took, against a target of 95%. The level 3 figure is a range because the bot didn't log the tick it leveled up; the range comes from how much energy the room could have gathered.

Most of the CPU goes to intents. At level 4, the bot's own work took about a fifth of each tick's CPU, and the 0.2 CPU charge for each intent took the rest. That is why the bot drops intents that would do nothing before it issues them: each one it drops saves 0.2 CPU, close to all of its own work for a tick.

Caches halved the bot's own work in this test: 0.49 CPU a tick with three caches turned off, against 0.24–0.25 with them on. This comparison has two limits. It was measured on the bot as it stood after the second phase, and only 3 of the bot's 64 caches have a switch to turn them off.

## Why the code ships as compressed text

The bot deploys through the game's GitHub link, which uploads a folder of a repository on every push. The link uploads files as text, and a binary `.wasm` file didn't arrive intact. So the build encodes the wasm as base64 text, and the loader decodes it at startup. The loader is a small TypeScript program that runs the wasm in the game. It compares a CRC-32 checksum of the decoded bytes with the one the build recorded, and its boot line shows whether they match.

Size forced a second step. The build keeps all the modules under 2,097,152 characters, the 2 MB code limit that the game's older documentation gives; no newer source confirms the official server's limit. v1.0.0's wasm is 2,294,231 bytes, which is over that limit even before base64 adds a third to its size. The build compresses it with DEFLATE, the method zip files use, to 824,541 bytes, which become 1,099,388 base64 characters split into two modules.

The trade-off is CPU at startup. Every push reloads the code, and the next tick decodes, decompresses, and compiles the wasm again. At the last two deploys, that tick took about 115–125 CPU from the bucket, so the loader waits until the bucket holds at least 480 CPU before it starts.

## When it crashes

An error in one room, creep, or task is logged and skipped, and the rest of the tick goes on. A Rust panic, which stops a program on an error it can't recover from, is worse: it aborts the whole wasm call, which is called a trap. The loader catches the trap, logs it, sends an email notification, and halts, so the next tick starts with a fresh JavaScript environment and a fresh wasm. In a test on shard3, the bot recovered from 10 forced traps in a row, each within 3 ticks.

After three crashes in a row, the loader waits 100 ticks before it starts again. The wait doubles with each further crash, up to 3,200 ticks, so a broken build doesn't spend the bucket on one failed start after another.

## What hasn't run live yet

- **No squad has fought another player.** Six two-creep squads launched at a nearby room, and each one turned back because the room's owner had activated safe mode. The other rooms in reach have towers that no squad can survive without boosts, and the test room can't make boosts yet.
- **The siege breaker's live run was skipped.** I chose to close this phase based on tests external to the game and a simulated siege.
- **The bot hasn't claimed a second room.** No route leaves the test room, because other players own the rooms around it. Claiming has run only in tests.
- **Most late-game features and the nuker, a structure that fires a nuke at a room in range, haven't run.** They need higher room levels, or more rooms, than the test room has.
- **Power creeps don't join attacks.** That part is not built.

## How it's built

The code is split into three crates and a loader:

- `rustedscreep-consts` holds the game's constants, from the screeps-game-api crate plus the values that crate lacks.
- `rustedscreep-core` makes all of the bot's decisions in plain Rust, with no calls into the game. Its more than 1,300 tests therefore run as ordinary Rust tests, without the game.
- `rustedscreep-wasm` copies the game's state into Rust each tick, issues the intents, and saves the bot's records between ticks.
- A TypeScript loader starts the wasm, calls it every tick, and recovers from traps.

rustedscreep uses third-party crates, among them screeps-game-api 0.23.5 and wasm-bindgen 0.2.130, unlike [Nadir](https://github.com/jabbott-iii/Nadir) and [Lunaferra](https://github.com/jabbott-iii/Lunaferra), which use none.

The [roadmap](https://github.com/jabbott-iii/rustedscreep/blob/main/docs/ROADMAP.md) closes a phase only when its exit gate passes. An exit gate is a list of checks, each with evidence recorded in [`docs/STATUS.md`](https://github.com/jabbott-iii/rustedscreep/blob/main/docs/STATUS.md). The 13 phases took from November 13 to December 13, 2026, with releases v0.1.0 on November 24 and v0.2.0 and v0.3.0 on December 4. [`docs/DECISIONS.md`](https://github.com/jabbott-iii/rustedscreep/blob/main/docs/DECISIONS.md) holds 67 architecture decision records, short documents that each record one choice and its reasons. [`docs/VERIFICATION_LOG.md`](https://github.com/jabbott-iii/rustedscreep/blob/main/docs/VERIFICATION_LOG.md) lists every game rule and number the code relies on, with its source.

The repository also holds the Claude Code setup the bot is built with, described in [`KIT_README.md`](https://github.com/jabbott-iii/rustedscreep/blob/main/KIT_README.md). Its skills build one module at a time and close a phase only with evidence, and its hooks block risky commands.

## Run it on shard3

You need a Screeps: World account and a room on shard3, the only shard the bot is tested on. The bot doesn't choose its first room, so place your first spawn in the game before or after you load the code. These steps use the GitHub link, which is how the repository deploys.

1. Fork the [rustedscreep repository](https://github.com/jabbott-iii/rustedscreep). Its `deploy/` folder holds the last checked build.
2. In the game client, open **Account**, then **GitHub**. Under **Sync from repository**, enter your fork as the repository and `deploy` as the folder, and press **Sync**.

   The sync replaces your `default` branch with exactly the files in `deploy/`. It deletes every other module in that branch, including ones you wrote in the in-game editor.

3. Make `default` the active branch.

   The code arrives within seconds. Once the bucket holds at least 480 CPU, the bot starts and prints a boot line in the game's console that begins with `rustedscreep boot:`.

4. Type `rustedscreep.status()` in the console.

   It prints the build ID, the loader's phase, and any recent incidents.

To upload the release's files another way, follow [the README's steps for the files of a release](https://github.com/jabbott-iii/rustedscreep#with-the-files-of-a-release).

rustedscreep is under the MIT License. [`docs/STATUS.md`](https://github.com/jabbott-iii/rustedscreep/blob/main/docs/STATUS.md) has the evidence for every phase.

Thank you for following along!
