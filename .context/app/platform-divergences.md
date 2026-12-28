# Divergence ledger

Every edit Ask the Axis carries to a file Sunrise owns. An edit to a
Sunrise-owned file gets a row here in the same PR. The row shape and the sync
steps are in [`CUSTOMIZATION.md`](../../CUSTOMIZATION.md#the-divergence-ledger).

- **Base:** Sunrise `v0.24.0` (`ee97a594`). After a sync, move the base to the
  release merged.
- **Not rows:** new files; filled `lib/app/*` seams; and the name, version,
  description, keywords and URLs in `package.json`, with the matching root
  lines of `package-lock.json`. On conflict, keep ours for those fields, take
  theirs for the rest, then run `npm install --package-lock-only`.

| #   | File                                  | Change                                                                                                                                      | Why no seam could carry it                                                                        | Merge action                             | Upstream                           | Delete when                     |
| --- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------- | ---------------------------------- | ------------------------------- |
| 1   | `README.md`, `.env.development`       | README rewritten for Ask the Axis. `PORT=3019`.                                                                                             | The README is this repo's front page, and CUSTOMIZATION.md §1 tells a fork to change the port.    | Keep mine.                               | none: this is the fork's identity. | Never.                          |
| 2   | `tests/unit/lib/app/defaults.test.ts` | Two rows pinned under `FORK` comments: `lib/app/reserved-tiers.ts` to `.context/app`, and the name in `lib/app/brand.ts` to `Ask the Axis`. | The test asserts every seam ships empty, and its FORK NOTE tells a fork to pin the rows it fills. | Take theirs, then re-apply the two pins. | none: working as designed.         | A pinned seam is emptied again. |

Next row: 3
