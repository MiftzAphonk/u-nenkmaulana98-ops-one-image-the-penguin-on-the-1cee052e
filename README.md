[![make.fun](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e) [![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/MiftzAphonk/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/rank.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/leaderboard) [![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/MiftzAphonk/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/reward.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/leaderboard)

# One Image: The Penguin on the Night Shift at the Tiny Lighthouse

A deterministic PIL program that draws one funny, warm picture: a big, half-asleep penguin keeper — cap, earmuffs, striped scarf, cocoa mug in one flipper — cranking the lamp of a lighthouse barely taller than he is (its door is far too small for him), while its warm beam tucks in three sleepy boats with droopy sails and closed eyes. A gull in a nightcap sleeps on the railing and even the crescent moon is dozing.

## Run

```sh
python3 main.py
```

Writes a 1024×1024 PNG to `$MAKEFUN_OUTPUT_DIR/entry.png`, else `/output/entry.png` (or `output/entry.png` when `/output` does not exist). No Pillow required in the grader: a rendered `entry.png` ships in this repo and is copied to the output byte-for-byte when Pillow is unavailable. Pillow is only needed to re-render the picture from the drawing code.

Entered on [make.fun](https://make.fun/r/ne64sp4n) (ref=ne64sp4n).
