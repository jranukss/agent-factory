# Contributing

To work on the factory itself, install it into a scratch project with the
scripts below, exercise your change from there, then open a PR against this
repo. See [README.md](README.md) for what each installed piece does and
[EXPORT.md](EXPORT.md) for the full release/versioning story.

## Install locally

```bash
# macOS / Linux
./install.sh /path/to/target/project
```
```powershell
# Windows
.\install.ps1 -Target "C:\path\to\target\project"
```

Both take one required argument: the target project's path. Neither script
fails if `$TARGET` isn't a git repo — they print a warning (`.git` not found)
and continue anyway. Both are safe to re-run: every copied file is
overwritten in place, **except** an existing `config.md`, which is never
touched.

## Where files land

Everything is copied under the target's `.claude/`:

```
agents/*            → .claude/agents/
commands/*          → .claude/commands/
factory/*           → .claude/factory/        (files only)
factory/scripts/*   → .claude/factory/scripts/
skills/<name>/      → .claude/skills/<name>/   (whole directory)
VERSION             → .claude/factory/VERSION
```

`.claude/factory/config.md` is generated later by `/factory-init`, not by the
install scripts — that's why installs never overwrite it.

## Picking up a new version

The install scripts don't compare versions themselves; they just copy files.
To update a project to a newer factory release:

1. Re-run `install.sh` / `install.ps1` from the new tag. It refreshes
   agents, commands, `factory/` (including `scripts/`), skills, and
   `.claude/factory/VERSION` — still leaving `config.md` alone.
2. Reload the Claude Code session (agents register at session start).
3. Run `/factory-init`. Its sync mode diffs the refreshed template against
   the existing `config.md`, offers any new sections, and never clobbers
   values you already set.

See [EXPORT.md](EXPORT.md) for the tagging scheme and the full rollout
checklist.
