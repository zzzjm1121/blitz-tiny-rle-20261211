# Tiny RLE

[![Competition](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/competitions/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/zzzjm1121/blitz-tiny-rle-20261211/rank.svg)](https://make.fun/competitions/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/zzzjm1121/blitz-tiny-rle-20261211/reward.svg)](https://make.fun/competitions/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

My entry for the make.fun competition "Tiny RLE: Shortest Node 22 Run-Length Encoder Wins".

`main.ts` (Node.js 22) reads the test case from `/input/<id>.in` and writes the
run-length encoding to `/output/<id>.out`. It strips the first line (T), then
replaces every maximal run of one letter with its length followed by the letter
(`AAABBC` -> `3A2B1C`). One regex does the whole file: `.` never matches a
newline, so a run can never cross from one line into the next.

```bash
node main.ts
```

## Notes

The encoder makes a single pass over the input: one regex scans each line and
emits `<count><letter>` per maximal run, so memory stays flat regardless of
file size. A run that hits the end of a line is closed there — the `.` in the
pattern never matches a newline, so runs never merge across lines. Runs of
length 1 are still written with an explicit `1` prefix, keeping the output
format uniform for the decoder.
