---
title: "Munus, Cryptare, Salus, and Capsus: Archived and Free to Take Over"
date: 2026-12-01 12:00:00 -0700
categories: [intro]
kind: Archive
description: "Munus, Cryptare, Salus, and Capsus are archived. Their code and releases stay public, and anyone may fork one and take it over under the Apache License 2.0."
# Each listed project's card on the home page links to this post.
archived_projects: [munus, cryptare, salus, capsus]
# Addresses of the removed posts about these projects, so links to them land here.
redirect_from:
  - /intro/2026/07/28/Munus-v1-0.html
  - /intro/2026/08/01/Munus-v1-2.html
  - /intro/2026/08/24/Munus-v2.html
  - /intro/2026/08/28/Munus-Demo.html
  - /intro/2026/09/15/cryptare-v1.0.0-release.html
  - /intro/2026/10/04/Munus-v3-Maintenance.html
  - /intro/2026/10/05/cryptare-v1.3.2-release.html
  - /intro/2026/10/05/salus-v1.1.0-release.html
  - /intro/2026/10/31/cryptare-v1.4.0-maintenance.html
  - /intro/2026/10/31/salus-v1.2.0-maintenance.html
  - /intro/2026/11/01/archiving-munus-cryptare-salus.html
  - /intro/2026/11/01/capsus-v1.0.0-release.html
---

# Four Go command-line tools are archived, and anyone can take them over

**[Munus](https://github.com/jabbott-iii/Munus), [Cryptare](https://github.com/jabbott-iii/Cryptare), [Salus](https://github.com/jabbott-iii/Salus), and [Capsus](https://github.com/jabbott-iii/Capsus) are archived.** I built these four Go command-line tools between July and November 2026, and I archived all four repositories on November 1, 2026.

Archived doesn't mean gone. The repositories stay public, so you can still download, run, and build every tool. I no longer work on them, and anyone who wants to carry one forward is free to fork it and take it over.

## The four projects

Each project's final release is the last version it will get from me.

| Project | What it does | Final release |
|---|---|---|
| Munus | Task manager for the terminal, with a TUI, a CLI, SQLite storage, tags, and relative deadlines | [v1.0.1](https://github.com/jabbott-iii/Munus/releases/tag/v1.0.1) |
| Cryptare | File and folder encryption and compression, with AES-256-GCM, Argon2id, and a password-protected key store | [v1.4.1](https://github.com/jabbott-iii/Cryptare/releases/tag/v1.4.1) |
| Salus | Health checks for disk, memory, CPU, Docker, Kubernetes, services, and certificates, with PASS, WARN, or FAIL results | [v1.2.1](https://github.com/jabbott-iii/Salus/releases/tag/v1.2.1) |
| Capsus | One `capsus` command that bundles the final releases of the other three, with a menu that opens each one | [v1.0.0](https://github.com/jabbott-iii/Capsus/releases/tag/v1.0.0) |

A TUI (terminal user interface) is an interactive screen drawn inside the terminal. AES-256-GCM (the Advanced Encryption Standard with a 256-bit key, in Galois/Counter Mode) is encryption that also detects tampering. Argon2id is a deliberately slow password hash, which makes guessing passwords expensive.

## What archiving means

- **Everything stays available.** The source code, the release downloads, and the container images of Munus, Cryptare, and Salus on GitHub Packages stay public.
- **The repositories are read-only.** GitHub doesn't accept new commits, issues, or pull requests on an archived repository.
- **There are no more updates from me.** That means no new features, bug fixes, or security patches. Like all software under the Apache License 2.0, the tools come as they are, without warranty.

## Where the old posts went

This log used to carry 12 posts about these projects: release notes, a demo, maintenance updates, and the first archive announcement. I removed them, and links to them now lead to this page. Each repository's README documents its final version, and its **Releases** page has the downloads for every release.

Those posts also described Munus v2 and v3, which no longer exist. Go requires a module at major version 2 or higher to end its module path with `/v2`, `/v3`, and so on. The module path is the name at the start of every import path in the module. Munus's path, `github.com/jabbott-iii/Munus`, has no suffix, so Go's tools rejected those tags as invalid versions. I removed the tags and restarted Munus at v1.0.0, so v1.0.1 is the newest Munus. Its README calls the old releases pre-1.0.0 builds.

## How to take one over

Anyone may fork any of the four projects and take it over. The Apache License 2.0 lets you use, change, and redistribute them, commercially or not. When you redistribute one:

- Include the `LICENSE` file.
- Keep the `NOTICE` file (`NOTICE.txt` in Capsus) and the copyright notices in the source files.
- Mark the files you change.
- Ship the licenses of the third-party Go modules with any binaries you release, because the binaries contain those modules' code.

To start a fork:

1. On the repository's GitHub page, select **Fork**. GitHub copies the repository to your account. The copy isn't archived, so you can push to it and publish releases.
2. In `go.mod`, change the module path (for example, `module github.com/jabbott-iii/Salus`) to your fork's path.
3. Update every import path that starts with the old module path. `go build ./...` fails until every one is updated.
4. Update the Go version and the dependencies. The code has had no security updates since it was archived.
5. Run `govulncheck ./...` and fix what it reports. govulncheck is Go's scanner for known vulnerabilities in your code and its dependencies.
6. Read the workflows in `.github/workflows/`. They include `cd.yml`, which builds and publishes releases. GitHub doesn't run a fork's inherited workflows until you enable them in the fork's **Actions** tab.
7. To accept bug reports, turn on **Issues** in the fork's **Settings**. GitHub leaves Issues off in a new fork.

If you release v2 or later, add the matching `/v2` (or `/v3`, and so on) suffix to the module path first. Skipping it is what cost Munus its v2 and v3 tags.

### Taking over Capsus

Capsus needs nothing from the three archived tool repositories. It keeps a copy of each tool in its `Munus/`, `Cryptare/`, and `Salus/` folders as a git subtree (a copy of another repository stored in one of its folders). Its root `go.mod` has `replace` directives, lines that tell Go to load a module from another location. They point each tool's module at its folder, so you change a tool by editing that folder.

Two things differ for Capsus:

- **Module path:** change only the root module path, `github.com/jabbott-iii/Capsus`. The tools keep their own module paths, because the `replace` directives already point them at the local folders. The imports to update are the `internal/launcher` imports in `main.go` and `main_test.go`.
- **Building:** `go install …@latest` doesn't work, because Go refuses to install a module by version when its `go.mod` has `replace` directives. Build from source instead, with Go 1.26, a C compiler, GNU Make, bash, and git, by running `make build`. Capsus needs the C compiler because every tool stores its data in SQLite through cgo, Go's feature for calling C code.

Capsus's README was written before its release and still says there is no release yet. The [v1.0.0 release page](https://github.com/jabbott-iii/Capsus/releases/tag/v1.0.0) is current.

Thank you to everyone who used Munus, Cryptare, Salus, and Capsus!
