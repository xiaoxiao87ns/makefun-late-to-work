# One Line: The Funniest Excuse for Being Late to Work

A single-line excuse for arriving late, written to a file. The program writes the final line to `entry.txt` in the output directory.

[![Bounty](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![Rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/xiaoxiao87ns/makefun-late-to-work/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![Reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/xiaoxiao87ns/makefun-late-to-work/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)

Bounty: https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf

## Run

```sh
node main.ts
```

This writes `output/entry.txt` in the current working directory. To write somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

This writes `/output/entry.txt`. The output directory is created if it does not exist.

See `docs/candidates.md` for the eight candidates, the comparison against the judge criteria, and the revision pass that produced the final line.
