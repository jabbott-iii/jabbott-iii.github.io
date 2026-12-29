---
title: "Introducing Lunite: A Scripting Language for Rust, Derived from Lua 5.5"
date: 2026-12-01 10:45:00 -0700
last_modified_at: 2026-12-29 09:15:00 -0700
categories: [intro]
project: lunite
kind: Announcement
description: "Lunite, formerly Lunaferra, is a scripting language for Rust programs to embed, with Lua's statements and Python's operators. See where it stood on December 1."
---

# [Lunite: a scripting language for Rust programs, derived from Lua 5.5](https://github.com/jabbott-iii/Lunite)

> **Update, December 29, 2026:** Lunaferra is now called Lunite. The project, its crates, and its command took the new name on December 21, and this post now uses it. The rest of the post still describes December 1, except for the build steps at the end, which work with the current code.
>
> Since then, Lunite has begun to run scripts, and its files end in `.lit` instead of `.lua`. A shorter syntax is planned to replace the one shown here. For Lunite as it is today, see its [README](https://github.com/jabbott-iii/Lunite#readme) or its website, [lunite-lang.org](https://lunite-lang.org/).

**[Lunite](https://github.com/jabbott-iii/Lunite) is my new project: a scripting language and the virtual machine (VM) that will run it inside Rust programs.** A VM, here, is a program that runs a script's compiled instructions, much as a CPU runs machine code. The hosts it is meant for are games, editors, servers, and plugin systems written in Rust. The language keeps Lua 5.5's statements, tables, and libraries, and takes its operators, 0-based indexes, and f-strings from Python. It uses no third-party crates (Rust libraries by other authors).

**As of December 1, 2026, Lunite can't run a script yet.** Its parser works, and the first parts of its compiler and VM are built. This post separates what works today from what is planned. Everything here describes the main branch at that day's commit [`e172eba`](https://github.com/jabbott-iii/Lunite/commit/e172eba).

## Why a new language

Lua is a common choice for scripts inside a larger program, because it is small and made to be embedded. Lunite will add what large Lua programs lack: optional types, classes, and compound assignment such as `+=`. It will also add a strict mode that catches wrong argument counts and undeclared variables.

One rule shapes the rest of the design: **a script, however hostile, can't break memory safety or the host.** The VM will be the sandbox. A script will reach only the libraries its host gives it. The VM will also enforce memory, instruction, and call-depth limits that the script can't catch.

I chose Python's operators and 0-based indexes for simplicity, and that choice has a cost. Lua already gives `^`, `..`, and `~=` meanings of their own, and Lua code that reads `t[1]` expects a list's first element. So Lunite can't run Lua scripts unchanged, and Lua's own tools don't work on its files. It keeps everything else from Lua 5.5, so porting a script changes its expressions and index arithmetic, not its structure.

## The language

Here is a short Lua 5.5 script that prints how many of each item there are:

```lua
local items = {"rope", "lamp", "map"}
local counts = {rope = 2, lamp = 1}
for i = 1, #items do
  local n = counts[items[i]] or 0
  print(i .. ": " .. items[i] .. " x" .. n)
end
```

And here is the same script written in Lunite:

```lua
items = ["rope", "lamp", "map"]
counts = {rope = 2, lamp = 1}
for i = 0, #items do
  n = counts[items[i]] or 0
  print(f"{i + 1}: {items[i]} x{n}")
end
```

The differences, line by line:

- **Line 1:** `[...]` builds a list, one of three collection types Lunite adds next to Lua's tables. The others are tuples and sets.
- **Lines 1, 2, and 4:** as in Python, an assignment makes a local variable of the function it is in. These lines need no `local`, and a `global` declaration makes a name global instead.
- **Line 3:** indexes start at 0, and a numeric `for` stops before its end, as Python's `range` does. The loop runs for 0, 1, and 2.
- **Line 5:** an f-string formats each expression in braces and joins the parts into one string. Lua's `..` isn't an operator in Lunite; `+` joins strings instead.

Lunite files keep the `.lua` extension. Lunite also takes Python's rule for which values are false. Lua treats only `nil` and `false` as false. Lunite adds `0`, `""`, an empty list, and a table with no entries and no metatable.

## What works today

The roadmap splits the work into 15 milestones of checkable tasks, and 23 of its 142 tasks are done. The first two milestones are complete:

- **M0, the workspace:** the Cargo workspace with a crate for each part except the two that packages need, coverage measurement, a fuzzer, and continuous integration (CI)
- **M1, the parser:** everything that turns source text into a syntax tree, with errors that point at the problem

The parser keeps every byte of the source, spaces and comments included, in a lossless syntax tree. A formatter and a language server need that tree, so the compiler and the tools share one parser. The parser also goes on after each syntax error, so one run can report errors in many statements. For the first error, where the syntax is Lua's, it gives the same message and line as PUC-Rio Lua 5.5.1, the reference Lua interpreter.

The `lunite parse` command shows this today. Given the Lua 5.5 script above, saved as `count.lua`, it prints:

```text
count.lua:5:11: error[P0025]: '..' is not an operator: use '+' to join strings
5 |   print(i .. ": " .. items[i] .. " x" .. n)
  |           ^^
```

The command exits with status 1. Given the Lunite version, it prints nothing and exits with status 0. `lunite parse --tree` also prints the lossless tree, one node per line.

The parser also guards against hostile input. By default, it refuses a source larger than 16 MB or nested deeper than 197 levels, PUC-Rio's own limit. It also uses at most 176 bytes of memory for each byte of source, counted against its state's memory limit.

Milestone M2, which makes the interpreter run scripts, has six of its 21 tasks done:

- **Bytecode:** The instruction set is defined. Each instruction that the compiler will emit and the VM will run is packed in a 32-bit word.
- **Name resolution:** The compiler's first pass works. It decides whether each name is a local, a variable of an enclosing function, or a global.
- **The heap:** The VM keeps objects in a heap that frees each one as soon as nothing refers to it, which is called reference counting. It frees long chains of objects without recursion, so a deep chain can't overflow the stack.
- **Strings:** Each script state hashes its strings under a seed of its own, random unless the host sets one. A script therefore can't pick strings that all land in the same hash bucket to slow a table down on purpose.
- **Tables:** Tables are laid out as PUC-Rio's are, so the length operator `#` gives PUC-Rio's answer even for a table with gaps.
- **Math functions:** Sine, cosine, tangent, their inverses, the exponential, logarithms, and powers are built only from the floating-point operations that IEEE 754 defines exactly. Each result is within one unit in the last place of the true value and has the same bits on every platform.

The next task, M2.6, compiles expressions into bytecode.

### How it's tested

All 929 tests pass at `e172eba`, run with `cargo test --workspace` on my development machine (Intel Core i7-11800H, Linux). CI runs seven checks on each pull request, and each must pass before a merge. They cover formatting, Clippy (Rust's linter), the tests, the documentation build, coverage, dependencies, and fuzzing.

- **Coverage** must stay at 100% of lines and regions. A region is a part of a line, such as one side of an `&&`, so it catches more untested code than lines alone.
- **Dependencies** fails if `cargo tree` lists any crate that isn't Lunite's own.
- **Fuzzing** runs Lunite's own fuzzer, which feeds the lexer and parser mutated and generated input and saves any input that makes them fail. Its generator writes valid Lunite programs to reach code that random bytes rarely reach.

The no-third-party rule covers the test tools too, which is why Lunite has a fuzzer and a coverage command of its own.

## What is planned

Here are all 15 milestones, in the order the roadmap schedules them. Only the first two are complete, and everything after the table is planned and doesn't work yet.

| Milestone | Goal | Tasks done |
| --- | --- | --- |
| M0 | A workspace where every check runs | 6 of 6 |
| M1 | Parse Lunite, with errors that point at the problem | 11 of 11 |
| M2 | Run Lunite scripts in the interpreter | 6 of 21 |
| M3 | Embed Lunite with the full standard library and a sandbox | 0 of 24 |
| M14 | Build projects from packages, with every dependency pinned | 0 of 9 |
| M4 | Compound assignment, types, classes, and strict mode | 0 of 9 |
| M5 | Run hot code as x86-64 machine code | 0 of 10 |
| M13 | Run hot code as machine code on every platform that allows it | 0 of 6 |
| M6 | Type-check scripts before they run | 0 of 12 |
| M7 | Lint and format scripts | 0 of 7 |
| M8 | Find security problems in Lua code | 0 of 6 |
| M9 | Edit with auto complete and live diagnostics | 0 of 7 |
| M10 | Debug scripts from an editor | 0 of 5 |
| M11 | Faster machine code from types and profiles | 0 of 5 |
| M12 | First release on crates.io | 0 of 4 |

### Memory that is freed the same way every run

Reference counting alone can't free a loop, such as two objects that refer to each other, because neither count ever reaches zero. Lua code makes loops often: a class whose `__index` points to itself, or a tree whose nodes point to their parents. A game or server that runs one script state for hours would keep growing.

Lunite will add a loop collector, which finds the objects that only loops keep alive. It will run only at points the program fixes, never on a timer or another thread. So the same run will free the same values in the same order every time. A game will also be able to turn off the automatic runs and collect between frames, where a pause does no harm.

### A sandbox that leaks nothing

PUC-Rio Lua prints a table as its memory address, such as `table: 0x5581f1a3c2a0`. An address tells a script where the host's memory is, which helps an attacker exploit any memory bug in the host. Addresses also change from run to run, so output that contains one can't be tested. Lunite will print an ID that counts up from 1 instead, such as `table: #42`.

### A just-in-time compiler

A just-in-time (JIT) compiler turns the code a program runs most into machine code while the program runs. Lunite's JIT will start with x86-64 and add AArch64 later. It will be an optional Cargo feature, off by default. It is the only part that needs memory that can run code, and `unsafe` Rust, which is code whose memory safety the compiler can't check. A host that leaves it off will get no `unsafe` code from Lunite at all. iOS and the web don't let an app run machine code it writes, so only the interpreter will run there.

### Tools in one binary

The `lunite` binary will run scripts and check them: `run`, `check` for types, `lint`, `fmt`, and `sast`. The last runs static application security testing (SAST), which finds security problems in code without running it. It will also manage packages the way Cargo does. A manifest, `Lunite.toml`, will list a package's dependencies, and a lock file, `Lunite.lock`, will pin each one's version and Git commit. Editors will get auto complete and debugging through a language server and a debug adapter.

### Six platforms and performance budgets

Lunite will run on Linux, Windows, macOS, Android, iOS, and the web, with the same output for the same script and inputs on each. The performance budgets are proposed but not yet agreed, and nothing has been measured against them. The run-time budgets compare Lunite with PUC-Rio Lua 5.5.1 on the same machine, as the geometric mean over a set of benchmarks:

- **Interpreter:** at most 1.25 times PUC-Rio's run time
- **Baseline JIT:** at most 0.75 times PUC-Rio's run time
- **Optimizing JIT:** at most 0.33 times PUC-Rio's run time

Other proposed budgets cap a loop collection at 2 ms and creating a state with the full standard library at 100 µs.

### What it won't do

- Run Lua scripts unchanged, because its operators and indexes differ
- Offer the Lua C API, so C and C++ programs can't embed it; hosts are Rust programs
- Install packages from LuaRocks, whose packages are written for Lua and run code when they install

## How it's built

Every design decision is written down. The [decision log](https://github.com/jabbott-iii/Lunite/blob/main/docs/decisions.md) holds 44 decision records, short documents that each record one choice and its reasons. A spec for each part of the system and the [roadmap](https://github.com/jabbott-iii/Lunite/blob/main/docs/roadmap.md) sit next to them in `docs/`.

The repository also uses six rules and 10 skills from [Doctrina]({{ site.baseurl }}{% post_url 2026-12-01-doctrina-launch %}), my library of standards for AI coding agents. The rules cover writing, commits, testing, dependencies, Rust, and the roadmap. The `/next-task` skill works through the roadmap one task at a time and ticks a task only when its checks pass.

## Try the parser

You need rustup, Rust's installer. The repository pins Rust 1.100.1 in `rust-toolchain.toml`, and rustup installs that version the first time you build.

1. Clone the repository and move into it:

   ```bash
   git clone https://github.com/jabbott-iii/Lunite.git
   cd Lunite
   ```

2. Build the command-line tool:

   ```bash
   cargo build --release -p lunite-cli
   ```

   The binary is `target/release/lunite`.

3. Save the Lua 5.5 script from earlier as `count.lua`, and parse it:

   ```bash
   target/release/lunite parse count.lua
   ```

   It prints the error shown above and exits with status 1.

4. Replace the script with the Lunite version, and parse it again:

   ```bash
   target/release/lunite parse count.lua
   ```

   It prints nothing and exits with status 0.

Lunite is under the MIT License. The status line in its [README](https://github.com/jabbott-iii/Lunite#readme) says what works today and which task is next.

Thank you for following along!
