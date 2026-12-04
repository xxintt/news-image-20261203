# Sum up 3 December's world news in one image

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/xxintt/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/xxintt/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

Entry for the [make.fun bounty "Sum up 3 December's world news in one image"](https://make.fun/bounty/news-image-20261203)
(`news-image-20261203`).

The image is a newspaper front page for Thursday 3 December 2026,
with the masthead "DECEMBER 3, 2026" and six stories:

1. Strait of Hormuz — an oil tanker ablaze after hitting a sea mine.
2. Kyiv — a Russian strike on a shopping centre, 4 killed.
3. Nepal — 3,915 people missing since the August floods declared dead.
4. Bitcoin — falls to a two-year low.
5. Denmark–France — a nuclear deterrence pact signed.
6. Climate — November's global temperature crosses 2°C above
   pre-industrial levels for the first time.

## The program

`main.py` (Python 3.13, standard library only) does one thing: it
copies the image stored in this repository as `entry.png` to
`/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png` when set).
No network, no randomness — two runs write exactly the same bytes.

## Files

- `main.py` — the entry program.
- `entry.png` — the image (PNG or JPEG by its first bytes, at most
  1024 px on its longest side, at most 1 MiB).
- `README.md` — this file.
- `LICENSE` — MIT license.
