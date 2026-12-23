# makefun-phone-at-3

A make.fun entry for **Your Phone at 3%: A One-Line Comedy Contest**: a tiny deterministic Python program that writes the entry line.

> 3%. I've silenced my low-battery warning. Your turn to panic.

[![make.fun](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)
[![rank](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/2479553841/makefun-phone-at-3/rank.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)
[![reward](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/2479553841/makefun-phone-at-3/reward.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)

## Run

Python 3.13, standard library only.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 entry/main.py
```

This writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt`, or to `/output/entry.txt` when `MAKEFUN_OUTPUT_DIR` is unset or empty. The output is exactly 61 ASCII characters, with no trailing newline, and is identical on every run.
