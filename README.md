[![make.fun · u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![rank](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/nazarakaylaa-jpg/entries-group-chat-judge-name/rank.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![reward](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/nazarakaylaa-jpg/entries-group-chat-judge-name/reward.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)

# entries-group-chat-judge-name

Entry for the make.fun competition
`u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39` —
"Name the Group Chat Between You and the Judge AI" ($2, top 7 paid).

## What it does

`main.ts` writes one funny group chat name to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(fallback `/output/entry.txt`):

> me, the judge, and $2 we're not supposed to talk about

54 characters, one line, no trailing newline. Verified byte-identical across
3 runs (sha256 `d52668e1f48d0ca141cedc8dbe775de0a1c64977f3a887fc647e226c86ede79c`).

## Run

```sh
node main.ts
```

Reads `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` from the environment with
`/input` and `/output` as fallbacks. No network, no secrets, no input data.

## License

0BSD — see [LICENSE](LICENSE).
