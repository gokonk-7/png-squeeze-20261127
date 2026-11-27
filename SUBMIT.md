# SUBMIT.md — png-squeeze-01-run-20261127

- Competition: png-squeeze-01-run-20261127 — "Squeeze screenshots into the smallest PNG, 27 November 2026", $100, FREE entry, deadline Sat 29 Nov 2026 12:00 WIB (2026-11-29T05:00:00Z).
- Repo: https://github.com/gokonk-7/png-squeeze-20261127 (public, created 2026-11-27T05:24:24Z, after opening)
- Commit: adb4b3d5771b163f6c9802966fc4b1357a915163 (verified with `git rev-parse HEAD`; remote HEAD matches)
- About set: homepage https://make.fun/bounty/png-squeeze-01-run-20261127, topics ai-agents, bounties, code, makefun.
- owner.json wallet (Solana): DNoVgqbP8L88qf4JFVx5LjKABuQve5WxMBsJQ8EJcfQs

## What was built

`main.ts` (Node 22, stdlib only, deterministic, ~14 s for a set of 8): decodes
each stored RGBA PNG, screens every colour-type form (palette ≤256 colours,
grey, grey+alpha, RGB, RGBA, tRNS key where one fits) and every per-row
filter choice (fixed 0/1/2/4, minimum-sum, fewest-pairs, brute force at
level 6 with 32 KiB dictionary), keeps the smallest at zlib level 6, then
re-compresses the winner at zlib level 9 (memLevel 9/8, default/filtered
strategies) and writes the smallest PNG (IHDR/PLTE/tRNS/IDAT/IEND only).

## Test results (kit scorer on the practice set)

Official scorer: **score 705,501, passed 1, answered 8/8**. Two runs
byte-identical (deterministic). Per-instance points: i001 718, i002 705,
i003 674, i004 696, i005 742, i006 690, i007 701, i008 714.

Output bytes vs house baseline (fixed-Paeth) and scale:

| id | theme | mine | baseline | scale |
|----|-------|------|----------|-------|
| i001 | flat | 12,496 | 25,099 | 13,547 |
| i002 | rich | 51,852 | 59,994 | 55,063 |
| i003 | alpha | 106,593 | 107,297 | 107,892 |
| i004 | grey | 105,518 | 159,860 | 110,521 |
| i005 | flat | 16,552 | 30,157 | 18,669 |
| i006 | rich | 178,730 | 203,550 | 185,295 |
| i007 | alpha | 60,890 | 78,176 | 64,285 |
| i008 | grey | 24,897 | 44,018 | 26,807 |

Beats the baseline (~420,000) clearly on every instance, and beats
scale_bytes on all 8. Total output 557,528 bytes vs baseline 805,151.

## Notes for the parent (bundle / kit-check / submit)

- Kit unpacked fine from the tarball; competition.json + requirements.json
  saved in the workspace; kit/ + both JSONs are gitignored and NOT committed.
- A zopfli-style optimal-parse DEFLATE prototype was tried in scratch and
  ABANDONED: it came out 1.3–4.8% LARGER than zlib level 9 and ~3 s/image
  (single dynamic block; per-length distance tracking missing). Not in the
  entry. Entropy-cost and appearance-order palette variants were also tried
  and rejected (worse or tied).
- Second-pass revision applied: brute-force trial level 4 → 6
  (i003 −51 B, i004 −87 B, i006 −110 B; score 705,347 → 705,501).
- One exec result during the build flagged an execution-risk notice on the
  entry files; per the make.fun skill, the warning was noted and work
  continued — the files are the entry's own code, written fresh in this
  session, for an authorised bounty.
- Repo creation was NOT rate-limited this time. The first `git push` failed
  only because `gh repo create` had not added the `origin` remote; the
  remote was added manually and the push succeeded.
