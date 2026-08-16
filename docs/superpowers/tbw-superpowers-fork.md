# TBW Superpowers — private fork

Triangle Bikeworks' tailored copy of [obra/superpowers](https://github.com/obra/superpowers)
(the Superpowers agent-skills library: brainstorming → writing-plans →
executing-plans/subagent-driven-development → test-driven-development →
requesting-code-review → finishing-a-development-branch) lives in its own
private repo, not in this one:

**https://github.com/Trianglebikeworks/tbw-superpowers**

## Why a separate repo instead of `.claude/skills/` here

This repo (`trianglebikes/tbw`) already hosts project-specific skills
(e.g. `onedrive-file-router`, see
`docs/superpowers/specs/2026-08-14-onedrive-file-router-design.md`). Superpowers
itself is general-purpose (not specific to any one TBW project), so it's
packaged as an installable Claude Code plugin in its own repo. That lets it be
installed once and reused across any TBW repo, rather than copy-pasted into
each one.

## Install

In a Claude Code session:

```
/plugin marketplace add Trianglebikeworks/tbw-superpowers
/plugin install tbw-superpowers@tbw-superpowers-marketplace
```

## Staying in sync with upstream

`tbw-superpowers` tracks `obra/superpowers` as a read-only `upstream` remote —
updates are pulled in (reviewed, then merged) on our own schedule; nothing is
ever pushed back upstream. See that repo's own `CLAUDE.md` / README for the
sync procedure.

## Relationship to this repo's own skills

- **This repo (`trianglebikes/tbw`)**: TBW-specific automation and skills
  (OneDrive file routing, file consolidation, org-specific routines).
- **`tbw-superpowers`**: the general engineering workflow/methodology,
  installed as a plugin, usable from any TBW repo.
