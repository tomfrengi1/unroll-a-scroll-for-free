# Who made what

| Part | By | Licence |
|---|---|---|
| [HerculeX](https://github.com/adambetka2/HerculeX), which does all the unrolling (downloaded, and changed by `hx-15gb.patch` and `hx-small-cards.patch`) | Copyright (c) 2026 Adam Betka | MIT |
| [The winding model](https://huggingface.co/scrollprize/winding_surface_model) that HerculeX runs in its `wsm` mode (downloaded) | Vesuvius Challenge | none stated on its page |
| [Reader v3](https://huggingface.co/domenicor046/reader-v3), which reads the ink (downloaded) | Domenico Russo | MIT |
| [HARMOS](https://github.com/AndreasHad04/vctomo-align), the position of the rebuilt scans (`harmos_align.py` and `moves` inside the notebook) | Copyright (c) 2026 Andreas Hadjinicolaou | MIT |
| Centre lines of PHerc0139, 0211, 0358 and 0813 | Vesuvius Challenge | open data, CC BY-NC 4.0 |
| [Centre line of PHerc1447](https://github.com/AlexeyDrobkovStrikesBack/herculaneum-umbilici) (`axis/PHerc1447.json` inside the notebook) | Copyright (c) 2026 Alexey Drobkov | MIT |
| Rolling directions | praysimanjuntak (windcon) and HassamGani (HoloLock), and our own check | facts, no files taken |
| [Corrected laps w040 to w049 of PHerc0139](https://huggingface.co/datasets/connaaa/PHerc0139-windings-40-49-layerslip), made with [layerslip](https://github.com/cwklurks/layerslip); part of the key in `RESULTS.md`, no file of it is in here | connaaa | CC BY-NC 4.0 |
| [pherc139-unrolled](https://github.com/AndreasHad04/pherc139-unrolled), the better unwrap of PHerc0139 named in `RESULTS.md`, no file of it is in here | Andreas Hadjinicolaou | CC BY-NC 4.0 |
| VC3D, which `published-render.patch` changes | EduceLab and the Vesuvius Challenge | GPL-3.0 |
| The scans | Vesuvius Challenge open data | CC BY-NC 4.0 |
| The picture and the results (`cutout_PHerc0139_old_1.jpg`, the numbers in `RESULTS.md`), made from these scans | Tom Frengi Castro, with an AI model (Claude) | CC BY-NC 4.0 |
| The notebook, `hx-15gb.patch`, `hx-small-cards.patch` and `published-render.patch` | Tom Frengi Castro, with an AI model (Claude) | MIT, the last one GPL-3.0 |

The text of the MIT licence is in `LICENSE`. For the parts of others it holds with their names above. The notebook carries the same list inside, as `NOTICE.txt`.

**Others on the same road**

- `Wezylnia` ran HerculeX on two T4 cards before us (HerculeX pull request 17).
- Other free notebooks, with other unrolling methods: `antaloaalonso/mac-first-letters`, `damsolanke/winding-scan`, `Manaf-ship-it/vesuvius-lowram-unwrap`.
- The render problem was found by `kevinhirsch` and `allanon2`. `andreaenea0` wrote a renderer that also gives the published voxels back.
