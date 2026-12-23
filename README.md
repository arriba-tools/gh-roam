# gh-roam

[![Build](https://github.com/arriba-tools/gh-roam/actions/workflows/build.yml/badge.svg)](https://github.com/arriba-tools/gh-roam/actions/workflows/build.yml)
[![Lint](https://github.com/arriba-tools/gh-roam/actions/workflows/lint.yml/badge.svg)](https://github.com/arriba-tools/gh-roam/actions/workflows/lint.yml)
[![codecov](https://codecov.io/gh/arriba-tools/gh-roam/graph/badge.svg)](https://codecov.io/gh/arriba-tools/gh-roam)

A GitHub CLI extension that roams config files between machines through a gist, such as
`.vscode/settings.json`, `.claude/CLAUDE.md`, or a dotfile in your home folder.

```
gh roam add --private .vscode/settings.json    # first machine: track a file and push it
gh roam                                        # every other machine: pull it, and push your changes
```

- [Install](#install)
- [Commands](#commands): [sync](#sync), [pull](#pull), [status](#status), [add](#add),
  [remove](#remove), [restore](#restore), [cleanup](#cleanup), [open](#open), [delete](#delete)
- [Options for every command](#options-for-every-command)
- [Which side wins](#which-side-wins)
- [Gist layout](#gist-layout)
- [Authentication](#authentication)
- [Development](#development)

## Install

```
gh extension install arriba-tools/gh-roam
```

Upgrade with `gh extension upgrade roam`.

## Commands

| Command | Does |
|---------|------|
| [`sync`](#sync) | Pushes or pulls each file, whichever side is newer. Runs when no command is given |
| [`pull`](#pull) | Pulls what the gist has newer, and pushes nothing |
| [`status`](#status) | Shows what `sync` would do, and changes nothing |
| [`add`](#add) | Tracks files and pushes them |
| [`remove`](#remove) | Stops tracking files, and deletes them from the gist |
| [`restore`](#restore) | Overwrites your files with the gist's |
| [`cleanup`](#cleanup) | Deletes files from the gist that are no longer tracked |
| [`open`](#open) | Opens the gist in a browser |
| [`delete`](#delete) | Deletes the gist |

Run them from anywhere inside a project. Each project has one gist, which holds its files and a
manifest that lists them. Where a command takes `FILES`, it covers every tracked file without them.

### sync

```
gh roam [sync] [FILES]...
```

- Compares each file with the gist, and [the newer side wins](#which-side-wins).
- Run it again whenever you edit a tracked file.
- Before pushing, it scans files for secrets such as API keys, tokens, and passwords, and stops if it
  finds any.

### pull

```
gh roam pull [FILES]...
```

For a machine that should only receive changes. It never writes to the gist, and its own newer files
stay as they are.

### status

```
gh roam status [FILES]...
```

### add

```
gh roam add <FILES>... [OPTIONS]
```

| Option | Does |
|--------|------|
| `--private` | Creates the gist as secret. It is public otherwise |
| `--platform` | Keeps a copy of these files for each system: `macos`, `linux`, or `windows` |

- The first `add` in a project creates the gist, so `--private` only matters then.
- Use `--platform` for a file that differs by system, such as one with toolchain paths. Run the same
  command on each system, and `sync` touches only the copy for the one it runs on.

```
gh roam add --platform .vscode/cmake-variants.yaml
```

### remove

```
gh roam remove <FILES>... [--platform]
```

| Option | Does |
|--------|------|
| `--platform` | Removes only the copy for this system |

### restore

```
gh roam restore [FILES]...
```

Takes the gist's version even when your file is newer.

### cleanup

```
gh roam cleanup
```

### open

```
gh roam open
```

### delete

```
gh roam delete
```

Asks first. `--yes` answers for you.

## Options for every command

| Option | Does |
|--------|------|
| `--name <NAME>` | The gist's name prefix, the project folder's name by default |
| `--root <DIR>` | The folder that file paths start from: the git root, or the current folder |
| `-y`, `--yes` | Skips confirmation prompts |

## Which side wins

Each file is taken whole from one side, and never merged. Its local modification time is compared with
the time in the manifest:

| Local file | `sync` | `pull` |
|------------|--------|--------|
| Newer than the manifest | Pushes it | Keeps it, unpushed |
| Older than the manifest | Pulls the gist's | Pulls the gist's |
| Missing | Pulls the gist's | Pulls the gist's |
| Within a second of the manifest | Leaves it alone | Leaves it alone |

Edit a file on one machine at a time, since the newer copy overwrites the other. `gh roam status` shows
what would happen.

## Gist layout

The gist's description is `"<project> config-sync"`, which is how `roam` finds it again. Each file
is stored under a flat name with underscores for path separators, as in
`zlib-ng_.vscode_settings.json`, and platform-specific files tag the OS before the extension, as in
`zlib-ng_.vscode_settings[macos].json`. The manifest is `.<project>-config-sync.yaml`.

The layout is the one `gh arriba config` used, so its gists work with `roam` unchanged.

## Authentication

Uses the token from `gh auth token`, falling back to `GH_TOKEN` or `GITHUB_TOKEN`. Set `GH_HOST` to
target GitHub Enterprise Server.

## Development

```
git clone https://github.com/arriba-tools/gh-roam.git
cd gh-roam
cargo build --release
cp target/release/gh-roam .
gh extension install .
```

The copied binary is ignored by git. Rebuild and copy it again to pick up changes.

## License

MIT
