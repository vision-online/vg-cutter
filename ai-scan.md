# AI scan test: free scanning models compared

Run 11306, 09 Dec 2026 04:09 UTC. A test only: nothing was saved on any frame, the shop or the photo store.

For every frame the robot's WHOLE cut (lens clearing, rim fixing, edge finishing -- everything it does today) was made once per scanning model, on the same photo. Only the model's first scan differs. Each result is measured the same way against the photo. **Outline on a real edge** is the fair mark: the share of the cut-out's outline that lies within 2 dots of a real edge in your photo (100 = perfect).

Models: **A** = ROBOT TODAY: BiRefNet, looks at 1024 dots; **B** = BiRefNet HR, looks at 2048 dots; **C** = BiRefNet HR-matting, 2048 dots, soft edges; **D** = BiRefNet V2 (new): BiRefNet-V2-DIS5K; **D2** = BiRefNet V2 (new): BiRefNet-V2-HRSOD; **E** = BEN2, at the photo's own size; **H** = robot today, but scanning the DARK HELPER picture (see-through, rimless and half-rim frames only).

BiRefNet V2: Hugging Face lists 20 models by BiRefNet's author; with V2 in the name: ZhengPeng7/BiRefNet-V2-DIS5K, ZhengPeng7/BiRefNet-V2-HRSOD, ZhengPeng7/BiRefNet-V2-COD, ZhengPeng7/BiRefNet-V2_lite-DIS5K.

## BYE BYE 260816 - Grey (`pmx1i9mo44`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1406x796) | A | B | E |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 98.1 | 98.0 | 98.0 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 53.1 | 52.8 | 52.7 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 17.75 | 17.93 | 18.65 |
| Rim above the LEFT lens (dots) | 13 | 13 | 13 |
| Rim below the LEFT lens | 14 | 14 | 15 |
| Rim at the LEFT lens' outer side | 15 | 15 | 17 |
| Rim above the RIGHT lens | 13 | 13 | 14 |
| Rim below the RIGHT lens | 15 | 15 | 15 |
| Rim at the RIGHT lens' outer side | 15 | 15 | 15 |
| Bridge bar thickness | 26 | 26 | 25 |
| Gap between the lens openings | 99 | 99 | 99 |
| Thinnest part of the frame | 12.8 | 12.8 | 12.0 |
| Usual thickness | 14.0 | 14.0 | 14.0 |
| Thickest part | 26.0 | 26.0 | 26.0 |
| Half see-through dots (%) | 13.3 | 12.5 | 12.0 |
| Against A: 95% of the outline within (dots) | - | 1.0 | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 0.0 | 0.0 |
| Against A: frame area (%; 100 = same thickness) | - | 100.5 | 100.3 |
| The robot's own checks | pass | pass | pass |
| Time for the cut (s) | 69 | 101 | 33 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 98.1%; the robot today (A): 98.1%.

- **D** BiRefNet V2 (new): BiRefNet-V2-DIS5K: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-DIS5K would not load: Unknown model (vit_large_patch16_dinov3))
- **D2** BiRefNet V2 (new): BiRefNet-V2-HRSOD: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-HRSOD would not load: Unknown model (vit_large_patch16_dinov3))

![BYE BYE 260816](ai-scan/pmx1i9mo44.jpg)

Each cut-out by itself: [A](ai-scan/pmx1i9mo44-A.png) [B](ai-scan/pmx1i9mo44-B.png) [E](ai-scan/pmx1i9mo44-E.png)

## TOM HARDY FSURE 5108 - Silver (`pmwoni83s26`)

Photo the robot cuts from: the whitened photo (this frame has no photo-as-taken kept).

| measured on the photo (1410x804) | A | B |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 63.6 | 63.4 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 55.7 | 56.1 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - |
| Rim above the LEFT lens (dots) | 14 | 14 |
| Rim below the LEFT lens | 11 | 12 |
| Rim at the LEFT lens' outer side | 15 | 14 |
| Rim above the RIGHT lens | 14 | 14 |
| Rim below the RIGHT lens | 11 | 13 |
| Rim at the RIGHT lens' outer side | 13 | 14 |
| Bridge bar thickness | 11 | 13 |
| Gap between the lens openings | 145 | 145 |
| Thinnest part of the frame | 2.0 | 2.0 |
| Usual thickness | 11.2 | 11.2 |
| Thickest part | 19.6 | 21.6 |
| Half see-through dots (%) | 16.0 | 15.2 |
| Against A: 95% of the outline within (dots) | - | 1.4 |
| Against A: outline more than 3 dots away (%) | - | 1.2 |
| Against A: frame area (%; 100 = same thickness) | - | 99.9 |
| The robot's own checks | REJECT: Robot check: the rim came out thinner on the left lens (top, | REJECT: Robot check: the rim came out thinner on the left lens (top, |
| Time for the cut (s) | 40 | 102 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 63.6%; the robot today (A): 63.6%.

- **D** BiRefNet V2 (new): BiRefNet-V2-DIS5K: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-DIS5K would not load: Unknown model (vit_large_patch16_dinov3))
- **D2** BiRefNet V2 (new): BiRefNet-V2-HRSOD: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-HRSOD would not load: Unknown model (vit_large_patch16_dinov3))

![TOM HARDY FSURE 5108](ai-scan/pmwoni83s26.jpg)

Each cut-out by itself: [A](ai-scan/pmwoni83s26-A.png) [B](ai-scan/pmwoni83s26-B.png)

## INTACT 6075 - Transparent grey (`pmwoo0lkm8`)

Photo the robot cuts from: the whitened photo (this frame has no photo-as-taken kept).

| measured on the photo (1400x788) | A | C | E | H |
|---|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 95.2 | 97.0 | 95.2 | 95.2 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 32.7 | 43.3 | 31.9 | 33.1 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - | - |
| Rim above the LEFT lens (dots) | 17 | 13 | 17 | 17 |
| Rim below the LEFT lens | 20 | 17 | 20 | 21 |
| Rim at the LEFT lens' outer side | 20 | 18 | 20 | 20 |
| Rim above the RIGHT lens | 17 | 16 | 17 | 17 |
| Rim below the RIGHT lens | 20 | 19 | 20 | 21 |
| Rim at the RIGHT lens' outer side | 20 | 19 | 20 | 20 |
| Bridge bar thickness | 45 | 46 | 45 | 45 |
| Gap between the lens openings | 127 | 125 | 127 | 127 |
| Thinnest part of the frame | 4.0 | 14.0 | 12.0 | 2.8 |
| Usual thickness | 20.0 | 18.0 | 20.0 | 20.0 |
| Thickest part | 35.2 | 44.0 | 43.0 | 36.8 |
| Half see-through dots (%) | 6.1 | 19.8 | 5.5 | 6.3 |
| Against A: 95% of the outline within (dots) | - | 3.8 | 1.4 | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 13.4 | 0.2 | 0.2 |
| Against A: frame area (%; 100 = same thickness) | - | 102.1 | 100.7 | 99.9 |
| The robot's own checks | pass | REJECT: Robot check: the rim came out thinner on the right lens (bot | pass | pass |
| Time for the cut (s) | 37 | 94 | 26 | 37 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 95.2%; the robot today (A): 95.2%.

- **D** BiRefNet V2 (new): BiRefNet-V2-DIS5K: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-DIS5K would not load: Unknown model (vit_large_patch16_dinov3))
- **D2** BiRefNet V2 (new): BiRefNet-V2-HRSOD: this model could not be loaded (test model ZhengPeng7/BiRefNet-V2-HRSOD would not load: Unknown model (vit_large_patch16_dinov3))

![INTACT 6075](ai-scan/pmwoo0lkm8.jpg)

Each cut-out by itself: [A](ai-scan/pmwoo0lkm8-A.png) [C](ai-scan/pmwoo0lkm8-C.png) [E](ai-scan/pmwoo0lkm8-E.png) [H](ai-scan/pmwoo0lkm8-H.png)

