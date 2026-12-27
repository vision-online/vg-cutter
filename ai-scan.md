# AI scan test: free scanning models compared

Run 12920, 27 Dec 2026 21:28 UTC. A test only: nothing was saved on any frame, the shop or the photo store.

For every frame the robot's WHOLE cut (lens clearing, rim fixing, edge finishing -- everything it does today) was made once per scanning model, on the same photo. Only the model's first scan differs. Each result is measured the same way against the photo. **Outline on a real edge** is the fair mark: the share of the cut-out's outline that lies within 2 dots of a real edge in your photo (100 = perfect).

Frames: the REJECTED see-through frames that have a grey copy (8).

Models: **A** = ROBOT TODAY: BiRefNet, looks at 1024 dots; **L** = LUCIDA (for see-through materials), looks at 1024 dots; **R** = RIM RESCUE: today's scan + Lucida's rim; inside the lens openings as today

BiRefNet V2: Hugging Face lists 28 models by BiRefNet's author; with V2 in the name: ZhengPeng7/BiRefNet-V2-DIS5K, ZhengPeng7/BiRefNet-V2-HRSOD, ZhengPeng7/BiRefNet-V2-COD, ZhengPeng7/BiRefNet-V2_lite-DIS5K.

## BULLET 261702 - Transparent grey (`pmwudn3if90`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | L | R |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 100.0 | 100.0 | 100.0 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 54.2 | 63.5 | 54.1 |
| Frame in one piece (pieces; 1 is right) | 1 | 4 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 13.64 | 7.94 | 13.63 |
| Rim above the LEFT lens (dots) | - | - | - |
| Rim below the LEFT lens | - | - | - |
| Rim at the LEFT lens' outer side | - | - | - |
| Rim above the RIGHT lens | - | - | - |
| Rim below the RIGHT lens | - | - | - |
| Rim at the RIGHT lens' outer side | - | - | - |
| Bridge bar thickness | - | - | - |
| Gap between the lens openings | - | - | - |
| Thinnest part of the frame | 2.0 | 2.0 | 2.0 |
| Usual thickness | 2.8 | 10.0 | 2.8 |
| Thickest part | 18.0 | 20.0 | 18.8 |
| Half see-through dots (%) | 12.4 | 29.9 | 14.4 |
| Against A: 95% of the outline within (dots) | - | 33.6 | 0.0 |
| Against A: outline more than 3 dots away (%) | - | 20.3 | 0.0 |
| Against A: frame area (%; 100 = same thickness) | - | 114.0 | 100.5 |
| The robot's own checks | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo |
| Time for the cut (s) | 77 | 47 | 65 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, L, R.

- **R**: no closed rim in Lucida's scan -- the two scans were only laid together.

![BULLET 261702](ai-scan/pmwudn3if90.jpg)

Each cut-out by itself: [A](ai-scan/pmwudn3if90-A.png) [L](ai-scan/pmwudn3if90-L.png) [R](ai-scan/pmwudn3if90-R.png)

## 12X AIRR - Light green (`pmwx8iod76`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1420x824) | A | R |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 98.9 | 98.9 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 56.4 | 56.4 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 8.21 | 8.18 |
| Rim above the LEFT lens (dots) | 14 | 14 |
| Rim below the LEFT lens | 14 | 14 |
| Rim at the LEFT lens' outer side | 18 | 18 |
| Rim above the RIGHT lens | 15 | 15 |
| Rim below the RIGHT lens | 12 | 12 |
| Rim at the RIGHT lens' outer side | 19 | 19 |
| Bridge bar thickness | 32 | 32 |
| Gap between the lens openings | 110 | 110 |
| Thinnest part of the frame | 4.0 | 4.0 |
| Usual thickness | 14.0 | 14.0 |
| Thickest part | 22.0 | 22.0 |
| Half see-through dots (%) | 13.1 | 13.3 |
| Against A: 95% of the outline within (dots) | - | 0.0 |
| Against A: outline more than 3 dots away (%) | - | 0.0 |
| Against A: frame area (%; 100 = same thickness) | - | 100.2 |
| The robot's own checks | pass | pass |
| Time for the cut (s) | 42 | 69 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 98.9%; the robot today (A): 98.9%.

Passes the robot's checks: **A**, **R**. Refused: L.

- **R**: no closed rim in Lucida's scan -- the two scans were only laid together.
- **L** LUCIDA (for see-through materials), looks at 1024 dots: its picture came out a slightly different size (1400x788) from A's, so it is not in the table above. The robot's own checks: REJECT: Robot check: the rim came out thinner on the right lens (bottom, 62% of the other side). N. Its cut-out is in the list below.

![12X AIRR](ai-scan/pmwx8iod76.jpg)

Each cut-out by itself: [A](ai-scan/pmwx8iod76-A.png) [R](ai-scan/pmwx8iod76-R.png) [L](ai-scan/pmwx8iod76-L.png)

## 12X LITE 1902 - Transparent brown (`pmwyolyw920`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1422x826) | A | R |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 84.0 | 84.0 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 41.2 | 41.0 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | 36.88 | 36.98 |
| Rim above the LEFT lens (dots) | 16 | 16 |
| Rim below the LEFT lens | 16 | 17 |
| Rim at the LEFT lens' outer side | 27 | 27 |
| Rim above the RIGHT lens | 16 | 16 |
| Rim below the RIGHT lens | 14 | 15 |
| Rim at the RIGHT lens' outer side | 23 | 23 |
| Bridge bar thickness | 70 | 70 |
| Gap between the lens openings | 113 | 113 |
| Thinnest part of the frame | 6.0 | 12.6 |
| Usual thickness | 16.0 | 16.0 |
| Thickest part | 44.0 | 44.0 |
| Half see-through dots (%) | 8.5 | 9.0 |
| Against A: 95% of the outline within (dots) | - | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 0.0 |
| Against A: frame area (%; 100 = same thickness) | - | 100.4 |
| The robot's own checks | pass | pass |
| Time for the cut (s) | 44 | 71 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 84.0%; the robot today (A): 84.0%.

Passes the robot's checks: **A**, **R**. Refused: L.

- **R**: 2 lens opening(s) found in Lucida's rim.
- **L** LUCIDA (for see-through materials), looks at 1024 dots: its picture came out a slightly different size (1426x834) from A's, so it is not in the table above. The robot's own checks: REJECT: Robot check: the rim came out thinner on the left lens (top, 66% of the other side). Not p. Its cut-out is in the list below.

![12X LITE 1902](ai-scan/pmwyolyw920.jpg)

Each cut-out by itself: [A](ai-scan/pmwyolyw920-A.png) [R](ai-scan/pmwyolyw920-R.png) [L](ai-scan/pmwyolyw920-L.png)

## 12X MINI GIANIZ 601 - Transparent green (`pmwypm57435`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1428x838) | A | R |
|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 71.6 | 71.5 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 30.0 | 29.5 |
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
| Thinnest part of the frame | 14.0 | 14.0 |
| Usual thickness | 20.0 | 20.0 |
| Thickest part | 32.0 | 34.0 |
| Half see-through dots (%) | 21.0 | 22.5 |
| Against A: 95% of the outline within (dots) | - | 0.0 |
| Against A: outline more than 3 dots away (%) | - | 0.0 |
| Against A: frame area (%; 100 = same thickness) | - | 100.4 |
| The robot's own checks | pass | pass |
| Time for the cut (s) | 61 | 86 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 71.6%; the robot today (A): 71.6%.

Passes the robot's checks: **A**, **R**. Refused: L.

- **R**: no closed rim in Lucida's scan -- the two scans were only laid together.
- **L** LUCIDA (for see-through materials), looks at 1024 dots: its picture came out a slightly different size (1400x788) from A's, so it is not in the table above. The robot's own checks: REJECT: Robot check: the rim came out thinner on the left lens (top, 42% of the other side). Not p. Its cut-out is in the list below.

![12X MINI GIANIZ 601](ai-scan/pmwypm57435.jpg)

Each cut-out by itself: [A](ai-scan/pmwypm57435-A.png) [R](ai-scan/pmwypm57435-R.png) [L](ai-scan/pmwypm57435-L.png)

## MICHAL JACK IRON 23085 C2 - Transparent blue (`pmx01cl1a7`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | L | R |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 92.9 | 97.6 | 93.1 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 53.5 | 60.6 | 53.2 |
| Frame in one piece (pieces; 1 is right) | 2 | 1 | 2 |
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
| Usual thickness | 8.0 | 10.0 | 8.0 |
| Thickest part | 26.0 | 26.0 | 26.0 |
| Half see-through dots (%) | 14.2 | 19.2 | 14.3 |
| Against A: 95% of the outline within (dots) | - | 5.7 | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 22.8 | 0.7 |
| Against A: frame area (%; 100 = same thickness) | - | 86.1 | 100.5 |
| The robot's own checks | REJECT: Robot check: the rim came out thinner on the right lens (bot | REJECT: Robot check: the rim came out thinner on the right lens (bot | REJECT: Robot check: the rim came out thinner on the right lens (bot |
| Time for the cut (s) | 69 | 41 | 96 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, L, R.

- **R**: 2 lens opening(s) found in Lucida's rim.

![MICHAL JACK IRON 23085 C2](ai-scan/pmx01cl1a7.jpg)

Each cut-out by itself: [A](ai-scan/pmx01cl1a7-A.png) [L](ai-scan/pmx01cl1a7-L.png) [R](ai-scan/pmx01cl1a7-R.png)

## MICHAL JACK IRON 23117 C5 - Transparent pink (`pmx01dmha58`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | L | R |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 92.6 | 100.0 | 92.4 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 54.9 | 60.8 | 53.9 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - |
| Rim above the LEFT lens (dots) | 13 | - | 13 |
| Rim below the LEFT lens | 11 | - | 12 |
| Rim at the LEFT lens' outer side | 19 | - | 20 |
| Rim above the RIGHT lens | 14 | - | 14 |
| Rim below the RIGHT lens | 11 | - | 14 |
| Rim at the RIGHT lens' outer side | 19 | - | 20 |
| Bridge bar thickness | 16 | - | 17 |
| Gap between the lens openings | 104 | - | 104 |
| Thinnest part of the frame | 2.0 | 2.0 | 2.0 |
| Usual thickness | 12.0 | 8.0 | 12.0 |
| Thickest part | 19.2 | 18.0 | 19.6 |
| Half see-through dots (%) | 15.9 | 20.8 | 16.4 |
| Against A: 95% of the outline within (dots) | - | 13.3 | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 32.9 | 0.8 |
| Against A: frame area (%; 100 = same thickness) | - | 71.4 | 101.5 |
| The robot's own checks | pass | REJECT: Robot check: the rim came out broken (a lens is open to the  | REJECT: Robot check: the rim came out thinner on the right lens (bot |
| Time for the cut (s) | 57 | 42 | 83 |

Highest fair mark among the cuts that came out in one piece and pass the robot's checks: **A** (ROBOT TODAY: BiRefNet, looks at 1024 dots) with 92.6%; the robot today (A): 92.6%.

Passes the robot's checks: **A**. Refused: L, R.

- **R**: 2 lens opening(s) found in Lucida's rim.

![MICHAL JACK IRON 23117 C5](ai-scan/pmx01dmha58.jpg)

Each cut-out by itself: [A](ai-scan/pmx01dmha58-A.png) [L](ai-scan/pmx01dmha58-L.png) [R](ai-scan/pmx01dmha58-R.png)

## MICHAL JACK IRON 23129 C3 - Transparent pink (`pmx01nu1e46`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | L | R |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 98.1 | 98.5 | 98.1 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 42.7 | 62.0 | 42.5 |
| Frame in one piece (pieces; 1 is right) | 1 | 1 | 1 |
| White marks on the frame (% of its solid dots; dark frames only) | - | - | - |
| Rim above the LEFT lens (dots) | - | 11 | - |
| Rim below the LEFT lens | - | 7 | - |
| Rim at the LEFT lens' outer side | - | 16 | - |
| Rim above the RIGHT lens | - | 11 | - |
| Rim below the RIGHT lens | - | 10 | - |
| Rim at the RIGHT lens' outer side | - | 17 | - |
| Bridge bar thickness | - | 26 | - |
| Gap between the lens openings | - | 101 | - |
| Thinnest part of the frame | 2.0 | 7.2 | 2.0 |
| Usual thickness | 13.6 | 12.0 | 14.0 |
| Thickest part | 26.0 | 26.0 | 26.0 |
| Half see-through dots (%) | 10.7 | 22.6 | 10.8 |
| Against A: 95% of the outline within (dots) | - | 4.1 | 0.0 |
| Against A: outline more than 3 dots away (%) | - | 17.2 | 0.0 |
| Against A: frame area (%; 100 = same thickness) | - | 112.9 | 100.2 |
| The robot's own checks | REJECT: Robot check: the rim came out broken (a lens is open to the  | REJECT: Robot check: the rim came out thinner on the right lens (bot | REJECT: Robot check: the rim came out broken (a lens is open to the  |
| Time for the cut (s) | 60 | 41 | 87 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, L, R.

- **R**: 1 lens opening(s) found in Lucida's rim.

![MICHAL JACK IRON 23129 C3](ai-scan/pmx01nu1e46.jpg)

Each cut-out by itself: [A](ai-scan/pmx01nu1e46-A.png) [L](ai-scan/pmx01nu1e46-L.png) [R](ai-scan/pmx01nu1e46-R.png)

## MICHAL JACK IRON 23129 C2 - Transparent blue (`pmx01p67l77`)

Photo the robot cuts from: the photo AS TAKEN (grey copy).

| measured on the photo (1400x788) | A | L | R |
|---|---|---|---|
| **Outline on a real edge of the photo (fair mark, %)** | 88.1 | 100.0 | 88.6 |
| Real edges of the frame in the photo that the cut follows (%; a lost rim lowers it) | 28.7 | 48.6 | 28.6 |
| Frame in one piece (pieces; 1 is right) | 1 | 3 | 1 |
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
| Usual thickness | 2.0 | 8.0 | 2.0 |
| Thickest part | 33.0 | 20.4 | 31.6 |
| Half see-through dots (%) | 3.4 | 25.1 | 3.4 |
| Against A: 95% of the outline within (dots) | - | 33.4 | 1.0 |
| Against A: outline more than 3 dots away (%) | - | 29.0 | 0.4 |
| Against A: frame area (%; 100 = same thickness) | - | 19.5 | 100.2 |
| The robot's own checks | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo | REJECT: Robot check: the glass did not clear fully -- part of a demo |
| Time for the cut (s) | 51 | 35 | 77 |

**None of these cuts passes the robot's checks.**

Passes the robot's checks: none. Refused: A, L, R.

- **R**: 1 lens opening(s) found in Lucida's rim.

![MICHAL JACK IRON 23129 C2](ai-scan/pmx01p67l77.jpg)

Each cut-out by itself: [A](ai-scan/pmx01p67l77-A.png) [L](ai-scan/pmx01p67l77-L.png) [R](ai-scan/pmx01p67l77-R.png)

