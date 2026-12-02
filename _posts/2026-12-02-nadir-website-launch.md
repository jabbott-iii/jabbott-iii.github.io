---
title: "Nadir's Website Is Live: Features, Demos, a Guide, and Every Diagram"
date: 2026-12-02 10:00:00 -0700
categories: [intro]
project: nadir
kind: Launch
description: "Nadir's website is live: 43 features and their progress, demos recorded on every build, the roadmap, a guide to making a game, and 54 architecture diagrams."
# The address of the removed Nadir deep dive, so links to it land here.
redirect_from:
  - /intro/2026/11/07/nadir-architecture-deep-dive.html
---

# [Nadir's website is live: features, demos, a guide, and every diagram](https://jabbott.dev/Nadir/)

**Nadir's new website went live at [jabbott.dev/Nadir](https://jabbott.dev/Nadir/) on December 1, 2026.** Nadir is my engine for top-down 2D games on Windows, macOS, and Linux. It is written in Rust with no third-party crates (Rust libraries by other authors). Its OS bindings, OpenGL renderer, collision, audio mixer, and tools are all its own. The website has four sections: Features, Demos and Plans, Instructions, and Architecture. A workflow rebuilds the whole site each time a commit to `main` passes continuous integration (CI), the automated build and tests that run on every push.

<img width="960" height="540" alt="Nadir's sandbox as the engine draws it: pixel-art people on a dirt path through a grass field, between stone walls" src="https://jabbott.dev/Nadir/media/field.png" />

*The sandbox's field scene, drawn by the engine in CI. Demos and Plans plays it as video, next to two stress scenes.*

The counts in this post describe the [Nadir repository](https://github.com/jabbott-iii/Nadir) at commit [`bd288ef`](https://github.com/jabbott-iii/Nadir/commit/bd288ef) of December 1, 2026, which the website was built from. The latest release is [v0.4.0](https://github.com/jabbott-iii/Nadir/releases/tag/v0.4.0), of November 14, 2026.

## Why a new website

Until December 1, the address held a demo page, first published on October 31, and later a separate guide. The demo page had the recordings, the build's details, the milestones, the features, and two architecture diagrams drawn by hand. That page had two problems. The hand-drawn diagrams could fall out of step with the diagrams in the repository, and nothing would notice. And one page about everything had one title and one description, so a search engine had no page about any single subject.

The new site gives each subject a page of its own, with its own title, description, and address. It draws the diagrams from the repository's own files at each build, so the site and the repository can't disagree.

## The four sections

The home page has a tile for each section, with its count. It also lists the facts of the build: the version, the Rust release, the commit, and the number of third-party crates, which is zero.

| Section | What it holds | Count |
| --- | --- | --- |
| [Features](https://jabbott.dev/Nadir/features/) | Every feature, what it does, and how far it has come | 43 features, 32 shipped |
| [Demos and Plans](https://jabbott.dev/Nadir/demos-and-plans/) | Scenes recorded in CI, a Linux download, and the roadmap | 3 scenes, 76 of 109 tasks done |
| [Instructions](https://jabbott.dev/Nadir/instructions/) | A guide to making a game with Nadir | 19 sections, 9 examples |
| [Architecture](https://jabbott.dev/Nadir/architecture/) | Every diagram of the engine, on three pages | 54 diagrams |

## Features

The Features page lists all 43 features in nine areas: core, platform, graphics, simulation, audio, content, tools, quality, and release. Each feature's card says what it does, whether it has shipped, and which roadmap tasks build it, with a link to each task. Shipped features include a main loop that steps the game exactly 60 times a second, whatever the frame rate. They also include collision, an audio mixer, levels made in the LDtk level editor, saves, and pathfinding.

Today 32 features have shipped, six are in progress, and five are planned. All six in progress are waiting on Windows or macOS. On those systems a game builds and opens its window, but the engine can't draw, play sound, or read gamepads there yet. The five planned features include a Metal renderer for macOS, signed packages for every desktop, and game scripts in [Lunaferra]({{ site.baseurl }}{% post_url 2026-12-01-introducing-lunaferra %}), my scripting language derived from Lua 5.5.

Nobody writes a feature's status by hand. The build works it out from the roadmap's ticked tasks, so a feature moves from planned to shipped as its tasks are done. A filter narrows the cards by words or by status. It needs JavaScript, so the page hides it when scripts are off.

## Demos and Plans

The Demos and Plans page starts with three scenes from the sandbox, the game that Nadir is built alongside. CI records them on every build. The engine draws 600 frames offscreen, one tick per frame, at the game's resolution of 480 × 270. A tick is one step of the game's simulation, and there are 60 a second, so each video lasts 10 s. GStreamer, a media framework, encodes the frames as a WebM video at twice that size. Each scene lists the run's numbers, such as the sprites (2D images) drawn per frame and the mean time of a tick:

| Scene | What it shows | Sprites per frame | Mean tick |
| --- | --- | --- | --- |
| The field | A person walking a level made in LDtk, past animated water and flowers | 65 | 0.025 ms |
| 10,000 sprites | 10,000 people walking on a lawn, drawn with one command to the GPU | 10,203 | 0.109 ms |
| 5,000 entities | 5,000 people colliding in a maze of walls | 5,001 | 2.326 ms |

These times come from the CI runner, a shared machine that GitHub hosts. They aren't measurements on the slowest machine the engine aims to support, which its performance budgets are written for. On that machine, for example, 5,000 colliding entities must tick in 4 ms or less. The runner has no GPU, so Mesa's llvmpipe, a software renderer that runs on the CPU, draws the frames.

Next comes the build itself: its commit and date, the Rust release, and the 18 crates in the repository. Then comes a download of the sandbox for Linux on x86-64 (2.1 MB), with its SHA-256 checksum. It needs X11, OpenGL 3.3, and glibc (the system's C library) 2.34 or newer. Unpack it and run `./sandbox`; its README names the scenes and keys. The [GitHub releases](https://github.com/jabbott-iii/Nadir/releases) carry the sandbox and the asset cook for Windows, macOS, and Linux. The asset cook is the tool that turns source art, levels, and sounds into the game's files. On Windows and macOS, though, the sandbox's window stays empty until the engine can draw there.

The page ends with the roadmap. The engine is built in 14 milestones, M0 to M13, and each milestone is a list of tasks with acceptance criteria and the commands that check them. A task is ticked only when those checks pass. A task whose code is written but still needs a check on another system stays open and names that system. The page shows all 109 tasks in their states. Then comes the backlog: work that isn't planned yet, each item with the trigger that would put it on the roadmap. A Windows installer, for example, waits until a store other than Steam or itch.io requires one.

## Instructions

The Instructions page is a guide for game developers, in 19 sections. It goes from making a project, through the game loop, input, assets, sprites, levels, collision, text, sound, game states, menus, and saves, to testing and shipping a game. It starts by saying what works today. Everything in the guide works on Linux, under either of its display systems: X11, or Wayland through XWayland, which runs X11 programs on Wayland. On Windows 10 and macOS 12 and later, the window stays empty and the game is silent. The engine's OpenGL setup and audio output for those systems aren't built yet.

Each Rust program in the guide is one of nine examples in the engine's `crates/engine/examples/` folder. The build copies them into the page, and CI compiles every example. A change to the engine that breaks one fails the build instead of leaving wrong code on the page.

## Making a first game

These steps make the guide's first game on Linux. You need Rust from rustup, an X11 session (or Wayland with XWayland), and a graphics driver with OpenGL 3.3. The engine is built and tested with Rust 1.100.0, and older versions aren't tested.

1. Make a new Rust program and move into it:

   ```bash
   cargo new my-game
   cd my-game
   ```

2. In `Cargo.toml`, replace the empty `[dependencies]` section that Cargo wrote with these lines:

   ```toml
   [dependencies]
   nadir_engine = "0.4"

   [features]
   dev = ["nadir_engine/dev"]
   ```

   The package is `nadir_engine` because the name `nadir` was taken on crates.io, and your code calls it `nadir`. The `dev` feature turns on development builds, which reload what you change while the game runs and show the debug tools.

3. Replace `src/main.rs` with this program:

   ```rust
   use nadir::prelude::*;

   fn main() -> Result<(), nadir::Error> {
       App::new(Config::default())
           .add_fixed_system(FixedStage::Gameplay, "hello", |_, tick| {
               if tick.index == 0 {
                   nadir::log::info!("the first tick");
               }
           })
           .run()
   }
   ```

   It adds one system, a function the game loop calls on every tick, which logs a line on the first tick.

4. Run the game:

   ```bash
   cargo run
   ```

   Cargo downloads Nadir's own crates and nothing else. A window opens, the log prints `the first tick` to the terminal, and the game runs until you close the window.

To run a development build instead, use `cargo run --features dev`.

## Architecture

The Architecture section draws all 54 diagrams in the repository's `diagrams/` folder, with each file's text, on three pages:

- [C4 views and the crates](https://jabbott.dev/Nadir/architecture/): five diagrams of the system and its surroundings, its programs and the files they pass between them, and its crates by layer
- [The game loop](https://jabbott.dev/Nadir/architecture/game-loop/): 12 sequence diagrams, from setup through the fixed 60 Hz ticks, drawing, the asset worker threads, reloading edited files, and sound to shutdown
- [The main types](https://jabbott.dev/Nadir/architecture/types/): 37 class diagrams, from the entity component system (ECS) to assets, levels, saves, the renderer, collision, and audio

C4 is a standard way to draw software at four levels of detail: the system in its surroundings, its programs, their parts, and the code. An ECS stores each game object as an ID with data attached.

The diagrams are written in Mermaid, a text format for diagrams that GitHub draws in Markdown files. A web page usually draws Mermaid with Mermaid's JavaScript library. That library is a third-party dependency, though, and a crawler that doesn't run scripts would see only the diagrams' source. So the build draws them itself. `xtask`, the repository's build tool, has a Mermaid renderer of its own: about 6,000 lines of Rust, tests included. It turns each diagram into an SVG image in the page, with a title and a description in words for screen readers and crawlers. It reads only the Mermaid syntax the diagrams use. On anything else it stops the build and names the line, so a diagram can't drop off the page unnoticed.

The trade-off is that the layout is the renderer's own, not GitHub's. A diagram with many crossing lines, such as the 40 dependencies in the third C4 view, reads less clearly than one drawn by hand. The widest diagrams, up to 2,400 pixels, scroll sideways.

My November 7 deep dive into Nadir's architecture has left the log, and links to it now lead to this post. The Architecture pages show the same design as the repository has it at each build.

## How the website is built

One command, `cargo xtask site`, builds the whole website into `target/site`. It builds the sandbox, records the three scenes, encodes them with GStreamer, packs the Linux download, draws the diagrams, and fills each page's template with the build's numbers. It runs those tools on the build machine and makes no network calls.

A GitHub Actions workflow runs that command and deploys the result to GitHub Pages after CI passes on a push to `main`. Before it starts, and again before it builds, it checks that the commit is still the newest on `main`. That way an older build can't replace a newer one. The site always describes one commit that passed CI, and it names that commit.

Every page has its own title, description, and canonical URL (the address search engines should list it under). Each also has link-preview tags, breadcrumbs, and structured data (machine-readable facts about the page, in schema.org's vocabulary). The site has its own `sitemap.xml`. Its [llms.txt](https://jabbott.dev/Nadir/llms.txt) summarizes every page, feature, and milestone for language models.

## License

Nadir is under the Apache License 2.0. A game that ships the engine includes the engine's `LICENSE` and `NOTICE` files, as the license asks.

The [source is on GitHub](https://github.com/jabbott-iii/Nadir), and Nadir's card under Projects on the [home page]({{ '/' | relative_url }}) links to the website.

Thank you for following along!
