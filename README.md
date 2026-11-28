# 27 November 2026 — World News in One Image

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/Phsxe/makefun-news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/Phsxe/makefun-news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A one-page newspaper front page summing up Friday 27 November 2026:
3 headlines, 8 short cards, 14 ALSO items and a DATE CHECK footer —
25 stories in total, across Europe, the Middle East, the Americas,
Asia-Pacific, Africa and the markets.

Built for the [make.fun bounty "Sum up 27 November's world news in one image"](https://make.fun/bounty/news-image-20261127).

## The day in brief

- EU leaders fail to agree the 2028–34 budget; 24 states back a €45bn
  Ukraine loan, with a final decision due in December.
- Hackers breach the US Air Force's flagship Cloud One platform.
- Brent tops $97 as tanker attacks spread through the Strait of Hormuz.
- Russia launches 155 drones at Ukraine overnight; New Zealand's final
  count leaves a hung parliament; the UK benefits system goes offline
  after a cyber incident.

## How it runs

`main.py` uses only the Python standard library. It copies the
pre-rendered `entry.png` (1024×1024) into `$MAKEFUN_OUTPUT_DIR`,
or into `out/` beside the script when that variable is unset.
Repeated runs write identical bytes.

## Reproduce it

```
git clone https://github.com/Phsxe/makefun-news-image-20261127
cd makefun-news-image-20261127
python3 main.py
```

The program copies the pre-rendered `entry.png` to `out/`, or to
`$MAKEFUN_OUTPUT_DIR` when set.

## Sources

Every story was checked against its original source on 28 November
2026 (Reuters, BBC, AP, the EU Council, gov.uk, the Electoral
Commission and others). Items dated 26 November are flagged in the
image's DATE CHECK box. The full verified list with sources is in
NEWS.md in the builder's workspace.

## Licence

MIT.
