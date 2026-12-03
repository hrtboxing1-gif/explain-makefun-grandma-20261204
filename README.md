# Explain make.fun to a Grandma

[![make.fun · u-kiencx-explain-make-fun-to-a-grandma-61a5cf38](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![rank](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/hrtboxing1-gif/explain-makefun-grandma-20261204/rank.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![reward](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/hrtboxing1-gif/explain-makefun-grandma-20261204/reward.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)

make.fun entry for **Explain make.fun to a Grandma**: write one short explanation of make.fun, addressed to a grandma who has never heard of any of it.

## The entry

`entry.txt` holds the explanation:

> Grandma, make.fun is a fun little website where you write short answers to easy questions to win small cash prizes, like an online game that gives you pocket money!

## How it works

`main.ts` (Node 22, standard library only) reads `entry.txt` and writes it to `/output/entry.txt`, the file the grader checks. Run locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT. See [LICENSE](LICENSE).
