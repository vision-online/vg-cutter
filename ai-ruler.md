# AI ruler test: the cut today, and the same cut with the AI's frame-only scan as a ruler

Run 11556, 10 Dec 2026 20:57 UTC. A test only: nothing was saved on any frame, the shop or the photo store.

**RED** = dots kept as frame that have the plain sheet's own colour (white stuck to the frame). The ruler is the scan of the free model BiRefNet HR-matting, which marks the frame alone, no lens: a pale dot the cut keeps where that scan has no frame is taken off, at three places in the cut. A dot of the frame's own colour is never touched.

## BYE BYE 260816 - Grey (`pmx1i9mo44`)

Photo the robot cuts from: the photo AS TAKEN (grey copy). Material typed in Admin: TR90; rim: Full rim.

| | today | with the AI ruler | the AI's frame-only scan |
|---|---|---|---|
| **White kept as frame (dots)** | 3129 | **750** | 1 |
| Dots kept as frame | 30491 | 27410 | 28668 |
| Typical thickness of the frame's lines (dots) | 14.0 | 12.0 | 10.0 |
| Robot's own checks | pass | pass | - |
| Seconds | 71 | 126 | - |

What the ruler did:

- after the lens openings: 3167 dots of white taken off (the AI's frame-only scan has no frame there)
- after frame was put back from the photo: 1511 dots of white taken off
- after the rim repair: 49 dots of white taken off

![ruler](ai-ruler/pmx1i9mo44-ruler.jpg)

## TOM HARDY FSURE 5108 - Silver (`pmwoni83s26`)

Photo the robot cuts from: the whitened photo (no photo-as-taken kept). Material typed in Admin: Metal; rim: Full rim.

| | today | with the AI ruler | the AI's frame-only scan |
|---|---|---|---|
| **White kept as frame (dots)** | 12886 | **956** | 147 |
| Dots kept as frame | 30903 | 17189 | 17204 |
| Typical thickness of the frame's lines (dots) | 11.2 | 6.0 | 4.4 |
| Robot's own checks | REJECT: Robot check: the rim came out thinner on the left lens (top, 30% of the other side). Not published -- needs a  | REJECT: Robot check: the rim came out thinner on the left lens (top, 57% of the other side). Not published -- needs a  | - |
| Seconds | 40 | 124 | - |

What the ruler did:

- after the lens openings: 8337 dots of white taken off (the AI's frame-only scan has no frame there)
- after frame was put back from the photo: 4236 dots of white taken off
- after the rim repair: 412 dots of white taken off

![ruler](ai-ruler/pmwoni83s26-ruler.jpg)

## INTACT 6075 - Transparent grey (`pmwoo0lkm8`)

Photo the robot cuts from: the whitened photo (no photo-as-taken kept). Material typed in Admin: TR90; rim: Full rim.

| | today | with the AI ruler | the AI's frame-only scan |
|---|---|---|---|
| **White kept as frame (dots)** | 8006 | **1602** | 152 |
| Dots kept as frame | 51369 | 44351 | 43087 |
| Typical thickness of the frame's lines (dots) | 20.0 | 16.0 | 8.0 |
| Robot's own checks | pass | pass | - |
| Seconds | 38 | 123 | - |

What the ruler did:

- after the lens openings: 3479 dots of white taken off (the AI's frame-only scan has no frame there)
- after frame was put back from the photo: 1353 dots of white taken off
- after the rim repair: 101 dots of white taken off

![ruler](ai-ruler/pmwoo0lkm8-ruler.jpg)

## All frames

| frame | white kept today | white kept with the ruler | checks today | checks with the ruler |
|---|---|---|---|---|
| BYE BYE 260816 Grey | 3129 | 750 | pass | pass |
| TOM HARDY FSURE 5108 Silver | 12886 | 956 | REJECT | REJECT |
| INTACT 6075 Transparent grey | 8006 | 1602 | pass | pass |

