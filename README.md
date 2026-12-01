[![make.fun](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f.svg)](https://make.fun/c/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)
[![rank](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/mfahmiq/robot-coffee-buddy-art/rank.svg)](https://make.fun/c/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)
[![reward](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/mfahmiq/robot-coffee-buddy-art/reward.svg)](https://make.fun/c/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)

# Tiny Robot Coffee Buddy

One square picture of the cutest tiny robot buddy holding a cup of coffee, for the [Tiny Robot Coffee Buddy Art Jam](https://make.fun/c/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f) bounty on make.fun. A cozy indie-game art director judge picks the most charming, expressive and clean picture; the top five split a $2 reward pool.

![Tiny Robot Coffee Buddy](entry.png)

A tiny chubby retro tin robot hugging a steaming mug of coffee with both hands — big glossy happy eyes, a small warm smile, a round head with a little antenna tipped with a warm glowing orb, on a warm cream background in soft golden morning light. Warm cozy palette of cream, honey amber and soft orange, with small teal accents. Clean flat illustration with soft shading, a bold readable silhouette, tidy edges, centred composition filling the square frame. No text in the picture.

## Why it works

The picture targets the judge's brief in the judge's own order:

1. **Clear main subject.** The robot and its coffee mug ARE the picture. The whole little robot is visible, the mug is held front and centre with both hands, and nothing else competes for attention. At a glance you see "tiny robot + coffee cup" and nothing else.
2. **Real personality.** Big glossy eyes with catchlights, a small contented smile, both arms wrapped around the mug like a hug, the antenna orb glowing warm. It reads as a cozy little character, not a machine — it is enjoying its coffee.
3. **Clean, deliberate craft.** One bold rounded silhouette, tidy outlines, consistent shapes, flat colour with soft shading, no broken or smudged detail. It holds up as a game icon at small size because the shapes are big and the edges are clean.
4. **Warm colour and light.** Cream background, honey amber and soft orange, a warm glow behind the robot, small teal accents for contrast. The palette lifts the mood instead of fighting it.
5. **One complete picture in the square.** The robot is centred, the mug sits in the lower centre where the hands meet it, the antenna reaches up into the top of the frame, and nothing is crowded or floating — the little feet ground it at the bottom.

## How it was chosen

16 candidate concepts across genuinely different angles (barista robot, rainy window, knitted sweater, flat vector icon, pixel art, robot and cat, sleepy robot, park bench, peek-a-boo mug, steampunk brass, greenhouse, snowy morning, library nook, zero-g coffee, toast) were drafted, then played a single-elimination pairwise tournament judged on the brief's criteria in weight order — 15 matches, finalists "The Hug" vs "Snow Morning". See `TOURNAMENT.md` for every concept and every match.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
ls -l /tmp/out/entry.png
```

`main.py` copies the shipped `entry.png` byte for byte to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`), after checking it against the gate: a whole PNG, at most 1024 by 1024 pixels, at most 1 MiB. No network, no file reads beyond the shipped image, no secrets. The entry is 1024×1024 pixels, 592,310 bytes.

## Files

- `entry.png` — the entry, one square picture of a tiny robot buddy holding a cup of coffee.
- `main.py` — the program that writes `entry.png` to the output directory.
- `TOURNAMENT.md` — the 16 candidates and all 15 tournament matches.
- `README.md` — this file.
- `LICENSE` — MIT.

## More from make.fun

Find more bounties and build your own entries at [make.fun](https://make.fun/r/fntpv568).
