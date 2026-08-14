# OneDrive File Router — Design Spec

## Problem

Kevin's and Michal's personal OneDrive "Documents" root folders accumulate loose files that need to be routed into Triangle Bikeworks' shared organizational structure. Today this happens manually/ad hoc. This spec covers an automated skill + scheduled routine that classifies and files new documents on Kevin's and Michal's behalf.

## Scope

- **In scope:** Kevin's OneDrive (files are moved), Michal's OneDrive (files are copied, originals untouched).
- **Out of scope:** Ashley's OneDrive (not scanned, for now); board-member-facing sites (`BoardMembers`, `BoardResources`, `tbwyc`, the root team "Shared Documents") — confirmed unused, left alone; the dedicated `Operations` SharePoint site (used by Kevin + the bookkeeper) — untouched, and distinct from the "Operations" *category* folder this router writes to.

## Destination map

| Category | Destination |
|---|---|
| Mission & Impact | Kevin's OneDrive: `Triangle Bikeworks Shared/Mission & Impact` |
| Fundraising | `FundraisingCommittee` SharePoint site (`1Grants/{year}/{funder}` for grant documents, site root/general subfolder otherwise) |
| Programs | `YouthPrograms` SharePoint site (existing subfolders: EDCC, Education, etc.) |
| Operations | Kevin's OneDrive: `Triangle Bikeworks Shared/Operations` (Staff & Systems / Bookkeeping & Tax / Financial Management) |

## Components

1. **Skill** — `.claude/skills/onedrive-file-router/SKILL.md` in this repo. Holds the category definitions, destination map, copy/move policy, ambiguous-file policy, and the processed-file ledger location/format.
2. **Routine** — a nightly scheduled trigger (fresh session per fire), sourced from this repo so the skill is available, with the Microsoft 365 connector granted. Its prompt just invokes the skill.
3. **On-demand path** — the same skill, invocable manually in any session attached to this repo, or by firing the Routine by hand.
4. **Ledger** — a small state file alongside the skill (e.g. `.claude/skills/onedrive-file-router/processed-ledger.json`) recording file IDs already routed (moved, copied, or flagged), so runs are idempotent and safe to retry.

## Scan scope & classification

- Each run scans only the top level of "Documents" in Kevin's and Michal's OneDrive — not their existing organized subfolders, which are historical and already settled.
- For each file not already in the ledger: read the filename and a content preview, and judge which of the 4 categories it fits.
- If a clearly matching existing subfolder within that category exists, file there (e.g. a grant document → `1Grants/{year}/{funder}`, inferring year/funder from content). Otherwise file at the category's root.
- If it's genuinely unclear which of the 4 categories a file belongs to, leave it in place, record it in the run's report as flagged, and add it to the ledger so it isn't re-flagged every subsequent run.

## File operations

- Kevin → same-drive destination (Mission & Impact, Operations): a single `sharepoint_move_item` call.
- Kevin → cross-drive destination (Fundraising, Programs): `sharepoint_copy_item` to the destination, confirm it completed, then `sharepoint_delete_item` on the original (recycle-bin recoverable for 93 days).
- Michal → any destination: `sharepoint_copy_item` only. Her original is never touched or deleted, regardless of destination.
- Name collision at destination: rename the incoming file (e.g. append a date) rather than overwrite, and note the rename in the run's report.
- Pace operations rather than firing them all at once if an unusually large batch appears in a single run.

## Error handling

- Ledger-based idempotency makes it safe to re-run after a partial/interrupted run — already-routed files (including Michal's untouched originals) are not reprocessed.
- Per-file failures are logged and skipped; they don't abort the rest of the run.
- Connector-wide failures (e.g. expired auth) abort the run cleanly and report themselves as failed, rather than silently doing nothing.
- All "moves" go through recycle-bin-recoverable deletion; copies never touch the source. This skill never performs a hard/permanent delete.

## Notifications

- The Routine's completion notification (push/email) fires only when a run has something noteworthy (files routed, or files flagged) — an uneventful run stays quiet.

## Rollout & testing

1. **Dry-run mode**: scan, classify, and produce the report, without performing any move/copy/delete. Validate the classification against real current files first.
2. **One supervised real run**: once the dry-run output looks right, run it for real once, on-demand, not yet on the schedule. Verify files landed as expected and the recycle-bin safety net is intact.
3. **Enable the nightly Routine** once the supervised run is clean.
4. **Periodic manual spot-check**: since notifications only arrive when something's noteworthy, occasionally run it manually to confirm it's actually executing, not silently failing.

## Explicitly out of scope / open for later

- Ashley's OneDrive.
- Any retroactive cleanup or migration of the pre-existing sprawl (`BoardMembers`, `BoardResources`, `tbwyc`, the root team site, old loose OneDrive folders) — this router only handles new files going forward, not historical consolidation.
- The `writing-plans` skill (referenced by this repo's `brainstorming` skill as the next step after spec approval) is not installed in this repo. Implementation planning for this spec will need to happen without it.
