# AI scan test: free scanning models compared

Run 12912, 27 Dec 2026 20:29 UTC. A test only: nothing was saved on any frame, the shop or the photo store.

For every frame the robot's WHOLE cut (lens clearing, rim fixing, edge finishing -- everything it does today) was made once per scanning model, on the same photo. Only the model's first scan differs. Each result is measured the same way against the photo. **Outline on a real edge** is the fair mark: the share of the cut-out's outline that lies within 2 dots of a real edge in your photo (100 = perfect).

Models: **A** = ROBOT TODAY: BiRefNet, looks at 1024 dots; **L** = LUCIDA (for see-through materials), looks at 1024 dots; **L2** = LUCIDA, looks at 2048 dots; **B** = BiRefNet HR, looks at 2048 dots; **C** = BiRefNet HR-matting, 2048 dots, soft edges; **D** = BiRefNet V2 (new): BiRefNet-V2-DIS5K; **D2** = BiRefNet V2 (new): BiRefNet-V2-HRSOD; **E** = BEN2, at the photo's own size; **H** = robot today, but scanning the DARK HELPER picture (see-through, rimless and half-rim frames only).

BiRefNet V2: Hugging Face lists 28 models by BiRefNet's author; with V2 in the name: ZhengPeng7/BiRefNet-V2-DIS5K, ZhengPeng7/BiRefNet-V2-HRSOD, ZhengPeng7/BiRefNet-V2-COD, ZhengPeng7/BiRefNet-V2_lite-DIS5K.

## MICHAL JACK IRON 23129 C3 - Transparent pink (`pmx01nu1e46`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | L | L2 | B | C | E | H |
|---|---|---|---|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 98.1 | 98.5 | 98.6 | 97.9 | 99.9 | 97.9 | 97.9 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 34.8 | 50.4 | 50.2 | 34.6 | 50.7 | 34.7 | 34.6 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - | - | - | - | - |
| Rim above the LEFT lens (dots) | - | 11 | 11 | - | - | - | - |
| Rim below the LEFT lens | - | 7 | 12 | - | - | - | - |
| Rim at the LEFT lens' outer side | - | 16 | 15 | - | - | - | - |
| Rim above the RIGHT lens | - | 11 | 11 | - | - | - | - |
| Rim below the RIGHT lens | - | 10 | 11 | - | - | - | - |
| Rim at the RIGHT lens' outer side | - | 17 | 17 | - | - | - | - |
| Bridge bar thickness | - | 26 | 26 | - | - | - | - |
| Gap between the lens openings | - | 101 | 101 | - | - | - | - |
| Thinnest part of the frame | 2.0 | 7.2 | 6.0 | 2.0 | 2.2 | 2.0 | 2.0 |
| Usual thickness | 13.6 | 12.0 | 12.0 | 12.8 | 12.0 | 14.0 | 12.0 |
| Thickest part | 26.0 | 26.0 | 26.0 | 28.0 | 26.0 | 26.0 | 28.0 |
| Half see-through dots (%) | 10.7 | 22.6 | 22.9 | 9.8 | 27.9 | 10.8 | 9.9 |
| Against A: 95% of the outline within (dots) | - | 4.1 | 4.6 | 0.0 | 69.5 | 1.0 | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 17.2 | 19.7 | 0.2 | 43.9 | 0.4 | 0.0 |
| Against A: frame area (%; 100 = same thickness) | - | 112.9 | 113.0 | 100.3 | 108.8 | 99.6 | 100.3 |
| The robot's own checks | REJECT: Robot check: the rim came out broken (a lens is open to the  | REJECT: Robot check: the rim came out thinner on the right lens (bot | REJECT: Robot check: the rim came out thinner on the right lens (bot | REJECT: Robot check: the rim came out thinner on the left lens (brid | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the rim came out broken (a lens is open to the  | REJECT: Robot check: the rim came out thinner on the left lens (brid |
| Time for the cut (s) | 82 | 40 | 101 | 120 | 101 | 43 | 47 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **C** (BiRefNet HR-matting, 2048 dots, soft edges) with 99.9%; the robot today (A): 98.1%.

- **D** BiRefNet V2 (new): BiRefNet-V2-DIS5K: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-DIS5K would not load: transformers>=4.49 is required for a normal functioning of this module, but found transformers==4.44.2. BiRefNet-V2 gives NaN outputs with older versions: while loa)
- **D2** BiRefNet V2 (new): BiRefNet-V2-HRSOD: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-HRSOD would not load: transformers>=4.49 is required for a normal functioning of this module, but found transformers==4.44.2. BiRefNet-V2 gives NaN outputs with older versions: while loa)

![MICHAL JACK IRON 23129 C3](ai-scan/pmx01nu1e46.jpg)

Each cut-out by itself: [A](ai-scan/pmx01nu1e46-A.png) [L](ai-scan/pmx01nu1e46-L.png) [L2](ai-scan/pmx01nu1e46-L2.png) [B](ai-scan/pmx01nu1e46-B.png) [C](ai-scan/pmx01nu1e46-C.png) [E](ai-scan/pmx01nu1e46-E.png) [H](ai-scan/pmx01nu1e46-H.png)

## INTACT 6075 - Transparent grey (`pmwoo0lkm8`)

Photo the robot cuts from: the whitened photo (this frame has no photo-as-taken kept).

| measured on the photo (1400x788) | A | L2 | C | E | H |
|---|---|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 95.2 | 93.8 | 97.0 | 95.2 | 95.2 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 32.2 | 43.4 | 42.5 | 31.4 | 32.5 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - | - | - |
| Rim above the LEFT lens (dots) | 17 | 13 | 13 | 17 | 17 |
| Rim below the LEFT lens | 20 | 9 | 17 | 20 | 21 |
| Rim at the LEFT lens' outer side | 20 | 18 | 18 | 20 | 20 |
| Rim above the RIGHT lens | 17 | 16 | 16 | 17 | 17 |
| Rim below the RIGHT lens | 20 | 19 | 19 | 20 | 21 |
| Rim at the RIGHT lens' outer side | 20 | 19 | 19 | 20 | 20 |
| Bridge bar thickness | 45 | 46 | 46 | 45 | 45 |
| Gap between the lens openings | 127 | 125 | 125 | 127 | 127 |
| Thinnest part of the frame | 4.0 | 14.0 | 14.0 | 12.0 | 2.8 |
| Usual thickness | 20.0 | 18.0 | 18.0 | 20.0 | 20.0 |
| Thickest part | 35.2 | 45.9 | 44.0 | 43.0 | 36.8 |
| Half see-through dots (%) | 6.1 | 18.5 | 19.8 | 5.5 | 6.3 |
| Against A: 95% of the outline within (dots) | - | 3.8 | 3.8 | 1.4 | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 14.0 | 13.4 | 0.2 | 0.2 |
| Against A: frame area (%; 100 = same thickness) | - | 106.1 | 102.1 | 100.7 | 99.9 |
| The robot's own checks | pass | REJECT: Robot check: the rim came out thinner on the right lens (bot | REJECT: Robot check: the rim came out thinner on the right lens (bot | pass | pass |
| Time for the cut (s) | 33 | 99 | 104 | 24 | 34 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 95.2%; the robot today (A): 95.2%.

- **D** BiRefNet V2 (new): BiRefNet-V2-DIS5K: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-DIS5K would not load: transformers>=4.49 is required for a normal functioning of this module, but found transformers==4.44.2. BiRefNet-V2 gives NaN outputs with older versions: while loa)
- **D2** BiRefNet V2 (new): BiRefNet-V2-HRSOD: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-HRSOD would not load: transformers>=4.49 is required for a normal functioning of this module, but found transformers==4.44.2. BiRefNet-V2 gives NaN outputs with older versions: while loa)

![INTACT 6075](ai-scan/pmwoo0lkm8.jpg)

Each cut-out by itself: [A](ai-scan/pmwoo0lkm8-A.png) [L2](ai-scan/pmwoo0lkm8-L2.png) [C](ai-scan/pmwoo0lkm8-C.png) [E](ai-scan/pmwoo0lkm8-E.png) [H](ai-scan/pmwoo0lkm8-H.png)

## SPARKS 235 - Gunmetal (`pmwvtyxff60`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1412x808) | A | L |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 69.6 | 72.6 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 39.2 | 41.3 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 39.48 | 39.13 |
| Rim above the LEFT lens (dots) | 15 | 14 |
| Rim below the LEFT lens | 13 | 14 |
| Rim at the LEFT lens' outer side | 14 | 15 |
| Rim above the RIGHT lens | 18 | 17 |
| Rim below the RIGHT lens | 14 | 11 |
| Rim at the RIGHT lens' outer side | 15 | 15 |
| Bridge bar thickness | 18 | 18 |
| Gap between the lens openings | 135 | 135 |
| Thinnest part of the frame | 12.0 | 10.0 |
| Usual thickness | 14.0 | 14.0 |
| Thickest part | 23.7 | 22.0 |
| Half see-through dots (%) | 10.9 | 14.6 |
| Against A: 95% of the outline within (dots) | - | 1.9 |
| Against A: outline more than 3 dots away (%) | - | 0.7 |
| Against A: frame area (%; 100 = same thickness) | - | 98.0 |
| The robot's own checks | REJECT: Robot check: the rim came out thinner on the left lens (top, | REJECT: Robot check: the rim came out thinner on the left lens (top, |
| Time for the cut (s) | 36 | 32 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **L** (LUCIDA (for see-through materials), looks at 1024 dots) with 72.6%; the robot today (A): 69.6%.

- **D** BiRefNet V2 (new): BiRefNet-V2-DIS5K: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-DIS5K would not load: transformers>=4.49 is required for a normal functioning of this module, but found transformers==4.44.2. BiRefNet-V2 gives NaN outputs with older versions: while loa)
- **D2** BiRefNet V2 (new): BiRefNet-V2-HRSOD: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-HRSOD would not load: transformers>=4.49 is required for a normal functioning of this module, but found transformers==4.44.2. BiRefNet-V2 gives NaN outputs with older versions: while loa)

![SPARKS 235](ai-scan/pmwvtyxff60.jpg)

Each cut-out by itself: [A](ai-scan/pmwvtyxff60-A.png) [L](ai-scan/pmwvtyxff60-L.png)

