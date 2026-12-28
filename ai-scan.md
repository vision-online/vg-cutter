# AI scan test: free scanning models compared

Run 12975, 28 Dec 2026 06:21 UTC. A test only: nothing was saved on any frame, the shop or the photo store.

For every frame the robot's WHOLE cut (lens clearing, rim fixing, edge finishing -- everything it does today) was made once per scanning model, on the same photo. Only the model's first scan differs. Each result is measured the same way against the photo. **Outline on a real edge** is the fair mark: the share of the cut-out's outline that lies within 2 dots of a real edge in your photo (100 = perfect).

Frames: the REJECTED see-through frames that have a grey copy (8).

Models: **A** = ROBOT TODAY: BiRefNet, looks at 1024 dots; **R** = RIM RESCUE, joined at the END: today's cut + Lucida's rim; lens openings as today; **N** = BEN3 (new, 1 Dec 2026), at the photo's own size; **W** = withoutBG Open, at the photo's own size; **RN** = RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today

BiRefNet V2: Hugging Face lists 28 models by BiRefNet's author; with V2 in the name: ZhengPeng7/BiRefNet-V2-DIS5K, ZhengPeng7/BiRefNet-V2-HRSOD, ZhengPeng7/BiRefNet-V2-COD, ZhengPeng7/BiRefNet-V2_lite-DIS5K.

## BULLET 261702 - Transparent grey (`pmwudn3if90`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | R | W |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 100.0 | 100.0 | 100.0 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 62.8 | 62.8 | 67.4 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 13.64 | 13.64 | 10.76 |
| Rim above the LEFT lens (dots) | - | - | - |
| Rim below the LEFT lens | - | - | - |
| Rim at the LEFT lens' outer side | - | - | - |
| Rim above the RIGHT lens | - | - | - |
| Rim below the RIGHT lens | - | - | - |
| Rim at the RIGHT lens' outer side | - | - | - |
| Bridge bar thickness | - | - | - |
| Gap between the lens openings | - | - | - |
| Thinnest part of the frame | 2.0 | 2.0 | 2.0 |
| Usual thickness | 2.8 | 2.8 | 4.0 |
| Thickest part | 18.0 | 18.0 | 18.0 |
| Half see-through dots (%) | 12.4 | 12.4 | 28.5 |
| Against A: 95% of the outline within (dots) | - | 0.0 | 6.4 |
| Against A: outline more than 3 dots away (%) | - | 0.0 | 7.2 |
| Against A: frame area (%; 100 = same thickness) | - | 100.0 | 104.0 |
| The robot's own checks | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo |
| Time for the cut (s) | 63 | 61 | 21 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, R, W.

- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![BULLET 261702](ai-scan/pmwudn3if90.jpg)

Each cut-out by itself: [A](ai-scan/pmwudn3if90-A.png) [R](ai-scan/pmwudn3if90-R.png) [W](ai-scan/pmwudn3if90-W.png)

## 12X AIRR - Light green (`pmwx8iod76`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1420x824) | A | R |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 98.9 | 98.9 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 56.3 | 54.5 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 8.21 | 8.21 |
| Rim above the LEFT lens (dots) | 14 | 14 |
| Rim below the LEFT lens | 14 | 14 |
| Rim at the LEFT lens' outer side | 18 | 19 |
| Rim above the RIGHT lens | 15 | 15 |
| Rim below the RIGHT lens | 12 | 12 |
| Rim at the RIGHT lens' outer side | 19 | 20 |
| Bridge bar thickness | 32 | 33 |
| Gap between the lens openings | 110 | 110 |
| Thinnest part of the frame | 4.0 | 10.0 |
| Usual thickness | 14.0 | 14.8 |
| Thickest part | 22.0 | 32.0 |
| Half see-through dots (%) | 13.1 | 51.5 |
| Against A: 95% of the outline within (dots) | - | 1.9 |
| Against A: outline more than 3 dots away (%) | - | 1.1 |
| Against A: frame area (%; 100 = same thickness) | - | 103.2 |
| The robot's own checks | pass | pass |
| Time for the cut (s) | 34 | 53 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 98.9%; the robot today (A): 98.9%.

Passes the robot's checks: **A**, **R**. Refused: W.

- **R**: joined at the end: 1111 dots of frame added from the second scan; 0 lens opening(s) found in its rim; where none was found the robot's own lens opening was used.
- **W** withoutBG Open, at the photo's own size: its picture came out a slightly different size (1400x788) from A's, so it is not in the table above. The robot's own checks: REJECT: Robot check: the rim came out thinner on the left lens (bottom, 69% of the other side). No. Its cut-out is in the list below.
- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![12X AIRR](ai-scan/pmwx8iod76.jpg)

Each cut-out by itself: [A](ai-scan/pmwx8iod76-A.png) [R](ai-scan/pmwx8iod76-R.png) [W](ai-scan/pmwx8iod76-W.png)

## 12X LITE 1902 - Transparent brown (`pmwyolyw920`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1422x826) | A | R |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 84.0 | 72.6 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 41.0 | 35.5 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 36.88 | 36.91 |
| Rim above the LEFT lens (dots) | 16 | 16 |
| Rim below the LEFT lens | 16 | 20 |
| Rim at the LEFT lens' outer side | 27 | 27 |
| Rim above the RIGHT lens | 16 | 14 |
| Rim below the RIGHT lens | 14 | 16 |
| Rim at the RIGHT lens' outer side | 23 | 46 |
| Bridge bar thickness | 70 | 72 |
| Gap between the lens openings | 113 | 113 |
| Thinnest part of the frame | 6.0 | 6.0 |
| Usual thickness | 16.0 | 16.0 |
| Thickest part | 44.0 | 53.3 |
| Half see-through dots (%) | 8.5 | 33.8 |
| Against A: 95% of the outline within (dots) | - | 4.8 |
| Against A: outline more than 3 dots away (%) | - | 7.1 |
| Against A: frame area (%; 100 = same thickness) | - | 113.9 |
| The robot's own checks | pass | REJECT: Robot check: the rim came out thinner on the left lens (oute |
| Time for the cut (s) | 34 | 54 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 84.0%; the robot today (A): 84.0%.

Passes the robot's checks: **A**, **W**. Refused: R.

- **R**: joined at the end: 5623 dots of frame added from the second scan; 2 lens opening(s) found in its rim.
- **W** withoutBG Open, at the photo's own size: its picture came out a slightly different size (1426x836) from A's, so it is not in the table above. The robot's own checks: pass. Its cut-out is in the list below.
- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![12X LITE 1902](ai-scan/pmwyolyw920.jpg)

Each cut-out by itself: [A](ai-scan/pmwyolyw920-A.png) [R](ai-scan/pmwyolyw920-R.png) [W](ai-scan/pmwyolyw920-W.png)

## 12X MINI GIANIZ 601 - Transparent green (`pmwypm57435`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1428x838) | A | R |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 71.6 | 75.0 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 29.9 | 32.3 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - |
| Rim above the LEFT lens (dots) | 21 | 21 |
| Rim below the LEFT lens | 24 | 24 |
| Rim at the LEFT lens' outer side | 21 | 21 |
| Rim above the RIGHT lens | 17 | 17 |
| Rim below the RIGHT lens | 22 | 22 |
| Rim at the RIGHT lens' outer side | 20 | 20 |
| Bridge bar thickness | 36 | 37 |
| Gap between the lens openings | 97 | 97 |
| Thinnest part of the frame | 14.0 | 2.0 |
| Usual thickness | 20.0 | 18.0 |
| Thickest part | 32.0 | 26.0 |
| Half see-through dots (%) | 21.0 | 30.9 |
| Against A: 95% of the outline within (dots) | - | 2.3 |
| Against A: outline more than 3 dots away (%) | - | 3.6 |
| Against A: frame area (%; 100 = same thickness) | - | 98.5 |
| The robot's own checks | pass | pass |
| Time for the cut (s) | 54 | 72 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **R** (RIM RESCUE, joined at the END: today's cut + Lucida's rim; lens openings as today) with 75.0%; the robot today (A): 71.6%.

Passes the robot's checks: **A**, **R**. Refused: W.

- **R**: joined at the end: 505 dots of frame added from the second scan; 0 lens opening(s) found in its rim; where none was found the robot's own lens opening was used.
- **W** withoutBG Open, at the photo's own size: its picture came out a slightly different size (1400x788) from A's, so it is not in the table above. The robot's own checks: REJECT: Please re-take this photo a little closer: the frame is small in the picture, so its rim c. Its cut-out is in the list below.
- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![12X MINI GIANIZ 601](ai-scan/pmwypm57435.jpg)

Each cut-out by itself: [A](ai-scan/pmwypm57435-A.png) [R](ai-scan/pmwypm57435-R.png) [W](ai-scan/pmwypm57435-W.png)

## MICHAL JACK IRON 23085 C2 - Transparent blue (`pmx01cl1a7`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | R | W |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 92.9 | 84.6 | 97.6 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 50.7 | 48.2 | 58.0 |
| Frame in one piece (pieces; 1 is right) | 2 | 1 | 2 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - |
| Rim above the LEFT lens (dots) | - | 15 | - |
| Rim below the LEFT lens | - | 12 | - |
| Rim at the LEFT lens' outer side | - | 19 | - |
| Rim above the RIGHT lens | - | 16 | - |
| Rim below the RIGHT lens | - | 9 | - |
| Rim at the RIGHT lens' outer side | - | 21 | - |
| Bridge bar thickness | - | 27 | - |
| Gap between the lens openings | - | 110 | - |
| Thinnest part of the frame | 2.0 | 8.4 | 2.0 |
| Usual thickness | 8.0 | 16.0 | 10.0 |
| Thickest part | 26.0 | 28.0 | 26.0 |
| Half see-through dots (%) | 14.2 | 26.8 | 18.5 |
| Against A: 95% of the outline within (dots) | - | 5.1 | 5.7 |
| Against A: outline more than 3 dots away (%) | - | 12.7 | 23.9 |
| Against A: frame area (%; 100 = same thickness) | - | 128.9 | 84.7 |
| The robot's own checks | REJECT: Robot check: the rim came out thinner on the right lens (bot | REJECT: Robot check: the rim came out thinner on the left lens (bott | REJECT: Robot check: the rim came out thinner on the left lens (bott |
| Time for the cut (s) | 67 | 86 | 16 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, R, W.

- **R**: joined at the end: 4551 dots of frame added from the second scan; 2 lens opening(s) found in its rim.
- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![MICHAL JACK IRON 23085 C2](ai-scan/pmx01cl1a7.jpg)

Each cut-out by itself: [A](ai-scan/pmx01cl1a7-A.png) [R](ai-scan/pmx01cl1a7-R.png) [W](ai-scan/pmx01cl1a7-W.png)

## MICHAL JACK IRON 23117 C5 - Transparent pink (`pmx01dmha58`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | R | W |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 92.6 | 92.0 | 100.0 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 54.9 | 50.3 | 68.7 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - |
| Rim above the LEFT lens (dots) | 13 | 13 | 7 |
| Rim below the LEFT lens | 11 | 11 | 7 |
| Rim at the LEFT lens' outer side | 19 | 20 | 15 |
| Rim above the RIGHT lens | 14 | 14 | 8 |
| Rim below the RIGHT lens | 11 | 11 | 7 |
| Rim at the RIGHT lens' outer side | 19 | 19 | 15 |
| Bridge bar thickness | 16 | 18 | 17 |
| Gap between the lens openings | 104 | 105 | 96 |
| Thinnest part of the frame | 2.0 | 2.0 | 2.0 |
| Usual thickness | 12.0 | 14.0 | 8.0 |
| Thickest part | 19.2 | 21.6 | 18.0 |
| Half see-through dots (%) | 15.9 | 36.3 | 21.7 |
| Against A: 95% of the outline within (dots) | - | 3.8 | 6.0 |
| Against A: outline more than 3 dots away (%) | - | 6.2 | 28.9 |
| Against A: frame area (%; 100 = same thickness) | - | 107.7 | 77.2 |
| The robot's own checks | pass | pass | pass |
| Time for the cut (s) | 52 | 69 | 18 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **W** (withoutBG Open, at the photo's own size) with 100.0%; the robot today (A): 92.6%.

Passes the robot's checks: **A**, **R**, **W**. Refused: none.

- **R**: joined at the end: 2476 dots of frame added from the second scan; 2 lens opening(s) found in its rim.
- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![MICHAL JACK IRON 23117 C5](ai-scan/pmx01dmha58.jpg)

Each cut-out by itself: [A](ai-scan/pmx01dmha58-A.png) [R](ai-scan/pmx01dmha58-R.png) [W](ai-scan/pmx01dmha58-W.png)

## MICHAL JACK IRON 23129 C3 - Transparent pink (`pmx01nu1e46`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | R | W |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 98.1 | 97.9 | 98.1 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 48.9 | 46.3 | 59.0 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - |
| Rim above the LEFT lens (dots) | - | - | - |
| Rim below the LEFT lens | - | - | - |
| Rim at the LEFT lens' outer side | - | - | - |
| Rim above the RIGHT lens | - | - | - |
| Rim below the RIGHT lens | - | - | - |
| Rim at the RIGHT lens' outer side | - | - | - |
| Bridge bar thickness | - | - | - |
| Gap between the lens openings | - | - | - |
| Thinnest part of the frame | 2.0 | 2.0 | 2.0 |
| Usual thickness | 13.6 | 14.0 | 10.0 |
| Thickest part | 26.0 | 28.0 | 26.0 |
| Half see-through dots (%) | 10.7 | 26.8 | 19.3 |
| Against A: 95% of the outline within (dots) | - | 2.7 | 4.1 |
| Against A: outline more than 3 dots away (%) | - | 4.4 | 14.6 |
| Against A: frame area (%; 100 = same thickness) | - | 104.5 | 87.3 |
| The robot's own checks | REJECT: Robot check: the rim came out broken (a lens is open to the  | REJECT: Robot check: the rim came out thinner on the left lens (top, | REJECT: Robot check: the rim came out broken (a lens is open to the  |
| Time for the cut (s) | 55 | 74 | 17 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, R, W.

- **R**: joined at the end: 2438 dots of frame added from the second scan; 1 lens opening(s) found in its rim; where none was found the robot's own lens opening was used.
- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![MICHAL JACK IRON 23129 C3](ai-scan/pmx01nu1e46.jpg)

Each cut-out by itself: [A](ai-scan/pmx01nu1e46-A.png) [R](ai-scan/pmx01nu1e46-R.png) [W](ai-scan/pmx01nu1e46-W.png)

## MICHAL JACK IRON 23129 C2 - Transparent blue (`pmx01p67l77`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | R | W |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 88.1 | 88.1 | 99.7 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 28.0 | 28.0 | 45.4 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 4 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - |
| Rim above the LEFT lens (dots) | - | - | - |
| Rim below the LEFT lens | - | - | - |
| Rim at the LEFT lens' outer side | - | - | - |
| Rim above the RIGHT lens | - | - | - |
| Rim below the RIGHT lens | - | - | - |
| Rim at the RIGHT lens' outer side | - | - | - |
| Bridge bar thickness | - | - | - |
| Gap between the lens openings | - | - | - |
| Thinnest part of the frame | 2.0 | 2.0 | 2.0 |
| Usual thickness | 2.0 | 2.0 | 4.0 |
| Thickest part | 33.0 | 33.0 | 17.6 |
| Half see-through dots (%) | 3.4 | 3.4 | 20.4 |
| Against A: 95% of the outline within (dots) | - | 0.0 | 11.1 |
| Against A: outline more than 3 dots away (%) | - | 0.0 | 25.4 |
| Against A: frame area (%; 100 = same thickness) | - | 100.0 | 17.0 |
| The robot's own checks | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo |
| Time for the cut (s) | 46 | 63 | 12 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, R, W.

- **N** BEN3 (new, 1 Dec 2026), at the photo's own size: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))
- **RN** RIM RESCUE, joined at the END: today's cut + BEN3's rim; lens openings as today: this model could not be loaded (cannot import name 'DINOv3ViTConfig' from 'transformers' (/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/transformers/__init__.py))

![MICHAL JACK IRON 23129 C2](ai-scan/pmx01p67l77.jpg)

Each cut-out by itself: [A](ai-scan/pmx01p67l77-A.png) [R](ai-scan/pmx01p67l77-R.png) [W](ai-scan/pmx01p67l77-W.png)

