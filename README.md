# Unroll a scroll for free

The Herculaneum scrolls were burned in AD 79 and can't be opened. The Vesuvius Challenge publishes X-ray scans of them. This notebook unrolls a piece of one, with your mouse only: no graphics card, no money, no programming.

It runs [HerculeX](https://github.com/adambetka2/HerculeX) by Adam Betka on Kaggle's free graphics cards.

![Papyrus and ink of one piece, side by side](cutout_PHerc0139_old_1.jpg)

*One of the five close-ups from the run with the start settings (PHerc0139, 2.5 hours). Left the papyrus, right the same place with everything dark that the program takes for ink. Black is a hole or the edge of the piece. A strip of 3 mm is often too low for whole letters, so expect parts of letters and stains, not words.*

## How to start (5 minutes)

1. Make a free account on [Kaggle](https://www.kaggle.com) and confirm your phone number. Without that, Kaggle gives no graphics card and no internet.
2. On this page, click `unroll-a-scroll-for-free.ipynb`, then the download button on the right (*Download raw file*).
3. On Kaggle choose *Create*, *New Notebook*, *File*, *Import Notebook*, and pick that file.
4. On the right, set *Accelerator* to **GPU T4 x2** and *Internet* to **On**.
5. Press **Save Version**, choose **Save & Run All (Commit)**, and close the browser.

**Shortcut for steps 2 and 3:** open the [same notebook on Kaggle](https://www.kaggle.com/code/tomfrengi/unroll-a-herculaneum-scroll-for-free) and press *Copy & Edit*.

Come back after about 2 and a half hours. That is what it took with the start settings. If a setting is wrong, it stops within a minute and says why in one sentence.

## What you get

- **The pictures**, at the bottom of the notebook: the whole piece, then up to five close-ups with papyrus and ink side by side. A fixed rule picks them by size and ink, nobody chooses by hand.
- **`small_download_….zip`**, under 50 MB: the pictures and a list of all pieces with their places in the scan.
- **`download_me_….zip`**, about 0.6 GB with the start settings: everything, for HerculeX's own viewer. Install HerculeX (a Mac with Apple silicon, or Linux with NVIDIA's compiler), unpack the zip in its folder, run `./run.sh serve`, and open `http://localhost:8765/sheets/index.html`.

## Be careful with the result

The papyrus in the pictures is real, but a piece can sit on the wrong lap of the scroll.

- On PHerc1447 only **43 to 48% of the checked papyrus sat on the right lap**, and those runs probably had the wrong rolling direction (see the correction below).
- On PHerc0139 it was 86% (old scan) and 89% (rebuilt scan) of the papyrus that could be checked, counted lap by lap; see [RESULTS.md](RESULTS.md) for the limits. Counted like PHerc1447, with one shift for everything, it is 58% and 61%.
- Don't read a word across two pieces without checking.
- Ink is a guess by a program. It can mark fibres and cracks.
- The rebuilt scan was better on PHerc0139 and worse on PHerc1447. Which one to take: see "Old or rebuilt scan?" in [RESULTS.md](RESULTS.md).

All numbers, also the bad ones, are in [RESULTS.md](RESULTS.md).

## Other scrolls, other places

Three settings at the top of the notebook:

| | |
|---|---|
| `SCROLL` | PHerc0139, PHerc0211, PHerc0358 or PHerc0813 |
| `SCAN` | `"old"`, `"rebuilt"` (the scans of 23 December 2026) or `"both"` |
| `HEIGHT` | from and to, in slices. 336 slices (3 mm) is the least, 768 (7 mm) is one full slab |

HerculeX has to be told which way a scroll is rolled, and a wrong answer ruins the result without a warning. For these four, independent sources agree.

**Correction, 30 December 2026:** until today PHerc1447 was on this list as clockwise, and I called that confirmed. It is probably wrong. [TurnLinks](https://github.com/marttibot/turnlinks/blob/main/docs/DIRECTIONS.md) followed the innermost sheet of that scroll in the scan and found counter-clockwise, and they report that the scan catalogue says the same. The pages I had checked against (w058, w060 and w062) run clockwise too, so the check could not show the mistake. I have taken the scroll off the list. The directions of the other four match their page.

**Hours for the whole run with the old scan**, calculated from the measured run (PHerc0139, 336 slices, 2.5 hours):

| | 336 slices | 768 slices |
|---|---|---|
| PHerc0139 | 1.9 to 3.6 | 4.5 to 8.8 |
| PHerc0211 | 2.3 to 4.4 | 5.5 to 10.9 |
| PHerc0358 | 3.6 to 4.4 | 9.1 to 10.8 |
| PHerc0813 | 3.5 to 4.8 | 8.7 to 11.6 |

A rebuilt scan takes longer, because reading its ink takes twice as long. Both scans of PHerc0211 together took 3.4 hours. The notebook prints the hours for your choice before it starts. It refuses what may not fit into one session, and it reckons carefully there, so it can refuse something from the end of this table. To go on after a session, attach the notebook's own output with *Add Input* and run it again.

## HerculeX on your own 8 GB or 6 GB card

This part is for people who run HerculeX themselves, on Linux with an NVIDIA card. Its tracing step needs about 14 GB. With this patch and one switch it fits on a normal gaming card, and the output stays the same.

In the folder of HerculeX, commit `c1fe85f`:

```
git apply hx-small-cards.patch
./run.sh setup
UNROLL_WSM_SMALL=1 ./run.sh unwrap --mode wsm SCROLL:SCAN
```

One switch is all you need. HerculeX looks at how much card memory is free and picks the right version by itself.

| Measured on a Tesla T4 | Normal, with the patch | For 8 GB cards | For 6 GB cards |
|---|---|---|---|
| Picked when this much is free | without the switch | 6 GiB or more | less than 6 GiB |
| Memory limit in the test | none | 7.0 GiB | 5.0 GiB |
| Highest use by PyTorch | 9.61 GB | 4.69 GB | 3.82 GB |
| Time for one cube | 5.6 s | 6.4 s | 8.5 s |
| Same output as normal | | 168 of 168, bit for bit | 168 of 168, bit for bit |

**What you should know before you try it**

- **From start to end:** a small piece of PHerc0139 went through all of HerculeX with 7.0 GiB and with 5.5 GiB free on a T4. Both times it finished, and the sheets and the ink were the same as normal. In the run with 5.5 GiB we also compared the finished pictures one by one, and they were the same too. Tracing took 10% and 45% longer.
- **On a real 6 GB card:** the tracing network ran on my own GTX 1660 Super, with Windows and a monitor on it. All 6 test cubes finished in about 31 seconds each, and the sheets match a full precision run on the processor. HerculeX itself needs Linux, so **nobody has run all of it on a real 8 GB or 6 GB card yet**. If you do, please open an issue here.
- About 4.8 GiB of a 6 GB card must be free. With 3.9 and 4.3 GiB free it ran out of memory. A monitor, a browser, overlays and games all take some, so close what you can.
- GTX 16 cards (1650, 1660) are reported to give broken numbers in half precision. On my GTX 1660 Super they were right. If yours gives broken ones, HerculeX stops and tells you to set `UNROLL_WSM_FP32=1` as well. That is full precision. It needs more memory: on my card one cube finished (29 s) and the second ran out of memory, on Windows. On the T4 with 5.0 GiB it worked, but about ten times slower than normal (55 s against 5.6 s).

All numbers, and what failed on the way: [RESULTS.md](RESULTS.md).

## For people who use HerculeX or VC3D

- **`hx-small-cards.patch`** is for cards with 15, 8 or 6 GB. Without the switch, a full cube needs 9.6 GB instead of about 14.
- **`hx-15gb.patch`** is the part of it that the notebook uses, and the notebook applies it by itself. Don't apply both.
- **`published-render.patch`** adds `--published-render` to VC3D's `vc_render_tifxyz`: 99.4 to 99.7% of the voxels equal the published render, against 22 to 29% today. By hand: `git apply published-render.patch` in [villa](https://github.com/ScrollPrize/villa) (it fits the version of 27 December, `9adb258`), then build VC3D.

## Licence and thanks

MIT, except `published-render.patch`, which changes VC3D and is under its licence, GPL-3.0. The picture and the results come from the open scans and are CC BY-NC 4.0, like the scans. Who made what: [CREDITS.md](CREDITS.md). Made with an AI model (Claude).
