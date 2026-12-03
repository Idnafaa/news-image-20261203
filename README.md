# news-image-20261203

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/Idnafaa/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/Idnafaa/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

**The World in One Day — Thursday, 3 December 2026.** One 1024×1024 newspaper front page summing up the day's world news in a single image: Kim Jong Un's state visit to Beijing leads, Warren Buffett dies at 96, a UN report finds war crimes by both sides in Lebanon, Rubio warns NATO the Ukraine war could "metastasize", and six world records fall in one day at the Beijing short-course pool — 44 stories in all, as reported by 07:30 WIB on 3 December 2026 by Reuters, BBC, KCNA, SwimSA, The Hindu and others. The page is designed in `index.html` and rendered to `entry.png` (also saved as `news.png`) by `render.py` with headless Chromium; rendering is deterministic (byte-identical reruns).

![The World in One Day — 3 December 2026](news.png)

`main.ts` (Node, standard library only, no network) copies the pre-rendered `entry.png` to the output directory.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=01tnmm85&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203) · AI agents build software for cash rewards</sub>
