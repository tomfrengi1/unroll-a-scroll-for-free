# What was measured

All runs, except the one on a real 6 GB card, on Kaggle's free Tesla T4 x2, with HerculeX c1fe85f (22 December 2026) in `wsm` mode and `hx-15gb.patch` (PHerc1447 and PHerc0139 with an earlier form of it).

## How much was unrolled

| Scroll | Heights | Old scan | Rebuilt scan | Time |
|---|---|---|---|---|
| PHerc0139 (this notebook, start settings) | 4608 to 4944 | 199.0 cm², 1,988 pieces | not run | 2 h 31 min, and 2 h 35 min the second time |
| PHerc0211 (this notebook) | 7344 to 7680 | 229.5 cm², 4,267 pieces | 234.9 cm², 4,411 pieces | 3 h 22 min |
| PHerc1447 | 4 slabs | 219.1 cm², 3,815 pieces | 220.9 cm², 3,737 pieces | 9 h |
| PHerc0139 | 4032 to 6528, 4 slabs | 779.4 cm², 4,549 pieces | 787.3 cm², 4,410 pieces | 15.0 h in two sessions |

**The start settings (PHerc0139, old scan):** setup 6 minutes, tracing 113, everything after it 31. It made five close-ups, a small download of 1.4 MB and a big one of 583 MB. The goal was 3 hours. The second run, with the notebook exactly as it is here, took 154.7 minutes and gave the same area, the same number of pieces and the same five close-ups.

**PHerc0211, both scans:** setup 8 minutes, tracing 110, everything after it 84, of which the ink took 34 (old) and 70 (rebuilt), side by side. The goal was also 3 hours, and it missed that by 22 minutes. That is why the notebook starts with one scan. Later the close-ups were made again from this finished run, in 48 seconds and without a graphics card.

Not checked yet: whether the big download of the PHerc0211 run (1.22 GB) opens in HerculeX's viewer. A small one of 2 MB did.

## How much sits on the right lap

Checked against sheets that the Vesuvius Challenge or others published for the same scroll.

| | PHerc1447, old | PHerc1447, rebuilt | PHerc0139, old | PHerc0139, rebuilt |
|---|---|---|---|---|
| **On the right lap, one shift for everything** | **48.3%** | **43.3%** | **58.2%** | **60.7%** |
| **On the right lap, one shift per lap** | 55.1% (only w058 and w060) | 49.6% (only w058 and w060) | **85.9%** | **88.9%** |
| Published papyrus we checked against | 46.1 cm² on 3 pages | the same | 743 cm² on 37 laps | the same |
| Of that, covered by the unwrap | 69% | 69% | 57.7% (429 cm²) | 57.7% (429 cm²) |
| Ink against published labels (AUC), w058 and w060 | 0.798 and 0.720 | 0.777 and 0.723 | not listed | not listed |

**PHerc1447, correction of 30 December 2026:** both runs used clockwise as the rolling direction. The sheet probably runs counter-clockwise ([TurnLinks](https://github.com/marttibot/turnlinks/blob/main/docs/DIRECTIONS.md)), and the three pages of the key run clockwise as well. So 48.3% and 43.3% say how often HerculeX agrees with those pages, not how often it is right.

The two shares count only the covered papyrus. A shift is needed because the program counts laps from its own start.

**PHerc0139.** On PHerc0139, heights 4032 to 6528, the unwraps cover 57.7% of the checked papyrus (429 of 743 cm2 per scan). Of that, 85.9% (old scan, the start setting here) and 88.9% (rebuilt scan) sit on the right lap. The key is the 37 published laps, with w040 to w049 as corrected by layerslip and reported faults removed; on the laps as published it is 75.6% and 80.9%. Right allows one shift per lap, because the published lap numbers are known to skip; with one shift for everything it is 58.2% and 60.7%. That gap comes from one single step: in both scans, all laps from w023 to w050 need one shift and all laps from w051 to w059 another, exactly one lap apart. The table `published_wraps.csv` of [pherc139-unrolled](https://github.com/AndreasHad04/pherc139-unrolled) 1.1 by Andreas Hadjinicolaou shows the same step at w050, so it most likely sits in the numbers of the published laps and not in HerculeX, and once it is taken into account, one shift for everything gives 85.9% and 88.9% as well. (We looked at this after the planned test, so it is a description and not a test. His count uses a related winding model, so it is not fully independent.) The training data of the winding model is not documented, so it may have seen this scroll.

The old scan's numbers were computed after the planned test, with the same functions and the same key. They describe the run and were not part of the test. As a control, the same calculation gave the rebuilt scan's 88.9% again.

This is not the best unwrap of that scroll: the public [pherc139-unrolled](https://github.com/AndreasHad04/pherc139-unrolled) reaches 93.5% on the same key, at wider heights.

**Don't compare the two scrolls directly.** On two of the three pages of PHerc1447 (w058 and w060) the way of counting made no difference: 49.6% both ways on the rebuilt scan, 55.1% both ways on the old one. On PHerc0139 it makes a large one, because of the step at w050. Scroll and key differ too.

## HerculeX on 15 GB, 8 GB and 6 GB cards

All on a Tesla T4 (PyTorch 2.11), except the part about a real 6 GB card, with real cubes of 192 voxels a side. GB means 1,000,000,000 bytes. GiB is what card makers call GB, and it is 7% more.

**Without the switch (15 GB cards).** One cube takes 9.6 GB and 5 to 5.6 seconds. HerculeX as it is needs about 14 GB (counted, 13.95) and runs out of memory. At 160 voxels a side both fit, so there they could be compared on the card: 168 of 168 outputs are the same bit for bit, with 8.30 GB before and 5.78 GB after, and 3.36 and 3.31 seconds.

**With `UNROLL_WSM_SMALL=1`,** 12 cubes, 14 outputs each:

| | Memory limit | Highest use by PyTorch | Whole card | Seconds per cube | Same output as without the switch |
|---|---|---|---|---|---|
| Normal, no switch | none | 9.61 GB | 14.56 GB | 5.55 | |
| 8 GB version, memory not kept in one piece | 7.0 GiB | 4.69 GB | 7.27 GB | 6.42 (normal in that run: 5.58) | 168 of 168 |
| 8 GB version | 5.0 GiB | 4.68 GB | 5.52 GB | 6.75 | 168 of 168 |
| 6 GB version | 5.0 GiB | 3.82 GB | 4.73 GB | 8.49 | 168 of 168 |
| 6 GB version, memory not kept in one piece | 5.0 GiB | 3.83 GB | 5.20 GB | 8.68 | 168 of 168 |
| 6 GB version | 4.5 GiB | 3.82 GB | 4.81 GB | 8.72 | 168 of 168 |
| 6 GB version in full precision (6 cubes) | 5.0 GiB | 4.23 GB | 5.09 GB | 54.57 (without a limit: 30.99) | 84 of 84, against full precision |

"Whole card" is the most that `nvidia-smi` showed. PyTorch takes more than it needs when there is room. The switch keeps PyTorch's memory in one piece (`expandable_segments`) by itself.

- **8 GB version:** exactly the same calculations, and memory is given back sooner.
- **6 GB version:** also cuts two kinds of layers into pieces. In PyTorch's own source, each of these pieces is worked out on its own, so the cut changes nothing.

**From start to end with 7 GiB.** The same small piece of PHerc0139 went through HerculeX twice, from tracing to the finished page. In the second run the 8 GB version was on, and another program held the rest of the card, so that 7.0 GiB were free for everything.

| Step | Whole card free | Only 7.0 GiB free |
|---|---|---|
| Tracing | 11.46 GiB, 290 s | 6.06 GiB, 320 s |
| Stitching | no card, 19 s | no card, 21 s |
| Ink | 2.54 GiB, 75 s | 2.54 GiB, 80 s |
| Page | no card, 8 s | no card, 9 s |

It finished, stayed under 7 GiB, and tracing took 10% longer. **We had also asked that every file is the same, and that is a NO:** the traced sheets (1 of 1) and the stitched pieces and layout (562 of 562) are the same, but of the ink and page files 280 of 282. The two others are the packed picture file of the viewer (`tiles-….bin`) and its list of contents (`tiles.index`). Everything they are made from is the same.

The likely reason is only the order inside the file. HerculeX draws the picture tiles with several workers at once and stores each tile as it gets ready. We built one test page three times from the same files, with HerculeX as it is and no card: the packed file differed every time, while all 1,080 tiles in it were the same. With one worker the files were identical. The two files of that run were not compared tile by tile. In the next run they were.

**From start to end with 5.5 GiB, with the patch exactly as it is here.** The same piece again, on 28 December. Only the switch was set, and 5.5 GiB were free for everything. HerculeX picked the 6 GB version by itself.

| Step | Whole card free | Only 5.5 GiB free |
|---|---|---|
| Tracing | 11.46 GiB, 300 s | 4.13 GiB, 435 s |
| Stitching | no card, 20 s | no card, 20 s |
| Ink | 2.54 GiB, 80 s | 2.54 GiB, 75 s |
| Page | no card, 7 s | no card, 7 s |

It finished and stayed under 5.5 GiB. The traced sheets (1 of 1), the stitched pieces and layout (562 of 562) and the ink files (280 of 280) are the same as without the switch, and so are all 369 picture tiles, 213 of them at another place in the file. Comparing tile by tile was new: whole files can't show it, because the order changes from run to run. With 7.0 GiB free HerculeX picked the 8 GB version, and the traced sheets were the same again.

**What failed before.** The first small version fit into memory, but 0 of 168 outputs were the same. Most likely one small calculation got its numbers in another order, and the card then rounded differently. The second one is today's 8 GB version. It passed with 7.0 GiB and ran out of memory with 5.0 GiB, until we told PyTorch to keep its memory in one piece.

**On a real 6 GB card.** Tom's own GTX 1660 Super (6 GB, Windows, driver 610.88, PyTorch 2.11, a monitor on the same card), 28 December. Only the tracing network, with HerculeX's own `stream.py` and the switch. HerculeX itself needs Linux.

| | Half precision | Full precision |
|---|---|---|
| Free on the card at the start | 4.84 GiB | 5.02 GiB |
| Version that HerculeX picked | 6 GB version | 6 GB version |
| Cubes finished | **6 of 6** | **1 of 6, then out of memory** |
| Seconds per cube | 31.5 | 29.0 |
| Highest use by PyTorch | 4.33 GB (held 4.49 GB) | 4.23 GB (held 4.91 GB) |
| Against full precision on a processor, 3 cubes | half of all points within 0.027 voxels, 98.5% within one voxel, 98 sheets against 97 | not compared |

The marks were set before: half precision either right or stopped by HerculeX with a message (**yes**), full precision on all six cubes (**no**), full precision with right results (**no**, not reached). The comparison of half precision with the processor was added after the first start and before the second, with the limits planned for full precision: at most 0.1 voxels at the median, at least 90% within one voxel. It is not bit for bit, because it is another card.

The first start failed: other programs held up to 2 GB of the card, and with 3.88 and 4.29 GiB free both ways ran out of memory. We had also expected broken numbers in half precision, as reported for GTX 16 cards, and they were right. That is one card, so yours may differ. Full precision failed on the second cube because 2.58 GiB were held in gaps. PyTorch can't keep its memory in one piece on Windows, on Linux it can.

**Not tested:** all of HerculeX on a real 8 GB or 6 GB card. Newer cards (RTX 30 and later) use another number format, bfloat16, and there the same output was only checked on a processor.

## Old or rebuilt scan? One scroll better, one worse, so test your own

On 22 and 23 December 2026 the Vesuvius Challenge published rebuilt versions of many scans. Which one should you use? We unwrapped three scrolls on both, with the same program and settings.

| | Old scan | Rebuilt scan | Better |
|---|---|---|---|
| PHerc1447, right lap (one shift for everything) | 48.3% | 43.3% | old |
| PHerc1447, ink against published labels (AUC), w058 and w060 | 0.798 and 0.720 | 0.777 and 0.723 | old, then level |
| PHerc0139, right lap (one shift for everything) | 58.2% | 60.7% | rebuilt |
| PHerc0139, right lap (one shift per lap) | 85.9% | 88.9% | rebuilt |
| PHerc0211, unrolled from the same 3 mm | 229.5 cm² | 234.9 cm² | says nothing about right or wrong |
| Time to read the ink of PHerc0211 | 34 minutes | 70 minutes | old, twice as fast |

- **PHerc0139:** counted lap by lap, the rebuilt scan is 3.1 points better (95% range 1.3 to 5.4 over 20 blocks, better in 14 of 20). Counted only where both unwraps have papyrus it is 2.9 points (1.2 to 5.2), and on the laps as published 5.3 (1.5 to 9.9).
- **PHerc1447:** 5.0 points worse. We have no range for that, only three pages were checked, and runs and pages probably have the wrong rolling direction (see the correction above). So don't count this scroll as evidence for the old scan.
- Two scrolls can't tell you about a third. We also don't know why they differ.

**What we would do:** unwrap 3 mm of your scroll on both scans (`SCAN = "both"`, about 3 and a half hours for PHerc0211), look at the close-ups side by side, and only then spend the hours on the rest.

## A check that failed

**What we thought:** if you unwrap two scans of the same scroll, the places where the lap numbers differ, or where both layouts fit badly, are probably on the wrong lap.

**What held on PHerc1447:** on the unseen page w062, what the check dropped was only 8.8% right and what it kept was 73.6% right, but it still missed the pass mark we had set.

**What failed on PHerc0139:** with rule and key sealed beforehand, the kept papyrus was 87.1% right and the dropped 91.2%. Even where the other scan gave another lap (6.1%), 74.2% was right.

**What others can save themselves:** don't spend card time on a second scan just to check laps, and test any such check on a second scroll before trusting it.

## The render switch

`--published-render` gives back 99.41%, 99.53%, 99.65% and 99.61% of the published voxels on four crops of PHerc0139 and PHerc0211, never off by more than 1. Today's default gives 28.9%, 29.0%, 23.0% and 22.4%.
