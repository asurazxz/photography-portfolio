# Current handoff

Updated: 2026-11-30
Branch: `dev` (tracks `origin/dev`)

## Current state

- Branches are `main` (stable; still the "scaffold done" commit) and `dev`
  (active work). `design-1` was deleted and `design-2` was renamed to `dev`.
  See DECISIONS.md, "Two branches: main and dev".
- `dev` holds all design work to date: lightbox, motion system, type scale,
  hero fit, lifted palette, Inquiry fit, section spacing, and the DM aperture
  favicon (`src/app/icon.png`).
- The site is a single-page portfolio. All photographs are placeholders.
- The repository is public on GitHub. Nothing is deployed yet.

## Verification

- 2026-11-30: `pnpm lint`, `pnpm typecheck`, and `pnpm build` all pass. The
  build reached Google Fonts this time.

## Next actions

- Check the favicon in a real browser tab at small sizes.
- Replace placeholders when final photographs arrive.
- Merge `dev` into `main` when ready, so the public default branch shows the
  real site; then decide on Vercel deployment.
- Open question: the three accent colours still have no fixed roles.
