# One-line alarm entry

This is a small Python 3.13 program that writes the submitted one-line text to
an `entry.txt` file. It uses only the Python standard library.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when necessary and writes
`out/entry.txt`. It prints the character count to stderr. The file is encoded
as UTF-8 and contains no trailing newline. `MAKEFUN_OUTPUT_DIR` selects the
output directory; when it is unset, `OUTPUT_DIR` is used, with `/output` as
the final fallback.

[![make.fun · u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/AARenor/mf_u_mellow_orca_60_1687_one_line_3_1306/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/leaderboard)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/AARenor/mf_u_mellow_orca_60_1687_one_line_3_1306/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
