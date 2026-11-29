# Session: 2026-11-30 - branch cleanup and documentation refresh

Branch: `dev` (renamed from `design-2` during this session)
Starting commit: `a4e9990`

## Objective

Report project status, delete `design-1`, rename the working branch to `dev`,
bring all documentation up to date, then commit and push.

## Changes

- Deleted `design-1` locally and on GitHub (it matched `main`).
- Renamed `design-2` to `dev` locally and on GitHub; `dev` tracks `origin/dev`.
- `HANDOFF.md` rewritten. The previous one said palette, spacing, and filter
  bar work was uncommitted; it had already been committed in `a4e9990`.
- `DECISIONS.md`: added the branch decision; fixed a missing blank line between
  entries.
- `WORKFLOW.md`, `AGENTS.md`, `PROJECT_CONTEXT.md`, `README.md`: describe the
  `main`/`dev` branch model.
- `profile.tsx`: kept the user's added line break between the school and
  Junior College paragraphs; escaped three apostrophes as `&apos;` to fix lint
  (rendered text unchanged).
- Older session records still say `design-2`; they are append-only history and
  were left as written.

## Decisions

- `main` + `dev` branch model (user). Recorded in `../DECISIONS.md`.

## Verification

- `pnpm lint`: pass.
- `pnpm typecheck`: pass.
- `pnpm build`: pass, including Google Fonts download.
- No browser visual check; the only UI change is one extra line break.

## Remaining work

- Check the favicon at small sizes in a browser tab.
- Replace placeholder photographs.
- Merge `dev` into `main` when ready; decide on deployment.

## Final working tree

Clean after commit and push.
