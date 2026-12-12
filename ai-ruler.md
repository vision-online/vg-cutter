# AI ruler test, second pass: the cut today, and the same cut with the AI's frame-only scan as a ruler

Run 11786, 12 Dec 2026 11:23 UTC. A test only: nothing was saved on any frame, the shop or the photo store.

**RED** = dots kept as frame that have the plain sheet's own colour (white stuck to the frame). The ruler is the scan of the free model BiRefNet HR-matting, which marks the frame alone, no lens: a pale dot the cut keeps where that scan has no frame is taken off, at three places in the cut. A dot of the frame's own colour is never touched.

## BYE BYE 260816 - Grey (`pmx1i9mo44`)

Photo the robot cuts from: the photo AS TAKEN (grey copy). Material typed in Admin: TR90; rim: Full rim.

| | today | with the AI ruler | the AI's frame-only scan |
|---|---|---|---|
| **White kept as frame (dots)** | 3129 | **215** | 1 |
| Dots kept as frame | 30491 | 26444 | 28668 |
| Typical thickness of the frame's lines (dots) | 14.0 | 12.0 | 10.0 |
| Robot's own checks | pass | pass | - |
| Seconds | 80 | 154 | - |

**Rim thickness, dot by dot against the photo** (72 lines out from the middle of each lens; "photo" = how many dots wide the rim is in the photo on that line, measured at half its own darkness):

| | today | with the AI ruler |
|---|---|---|
| Places where the cut keeps 1.5+ dots LESS rim than the photo has | **1 of 140** | **2 of 140** |
| Top of the rims: cut (photo), middle value in dots | 14.5 (photo 10.0) | 12.0 (photo 10.0) |
| Bottom of the rims | 15.5 (photo 10.5) | 11.5 (photo 10.5) |
| Sides of the rims | 16.0 (photo 12.5) | 13.5 (photo 12.0) |

What the ruler did:

- after the lens openings: 4303 dots of white taken off (the AI's frame-only scan has no frame there)
- after frame was put back from the photo: 436 dots of white taken off
- the frame's own dots made solid again along the rim: 128
- after the rim repair: 1 dots of white taken off

![ruler](ai-ruler/pmx1i9mo44-ruler.jpg)

## TOM HARDY FSURE 5108 - Silver (`pmwoni83s26`)

Photo the robot cuts from: the whitened photo (no photo-as-taken kept). Material typed in Admin: Metal; rim: Full rim.

| | today | with the AI ruler | the AI's frame-only scan |
|---|---|---|---|
| **White kept as frame (dots)** | 12886 | **588** | 147 |
| Dots kept as frame | 30903 | 16130 | 17204 |
| Typical thickness of the frame's lines (dots) | 11.2 | 6.0 | 4.4 |
| Robot's own checks | REJECT: Robot check: the rim came out thinner on the left lens (top, 30% of the other side). Not published -- needs a  | pass | - |
| Seconds | 44 | 156 | - |

**Rim thickness, dot by dot against the photo** (72 lines out from the middle of each lens; "photo" = how many dots wide the rim is in the photo on that line, measured at half its own darkness):

| | today | with the AI ruler |
|---|---|---|
| Places where the cut keeps 1.5+ dots LESS rim than the photo has | **1 of 124** | **2 of 135** |
| Top of the rims: cut (photo), middle value in dots | 14.5 (photo 2.5) | 4.5 (photo 2.5) |
| Bottom of the rims | 11.5 (photo 4.5) | 6.0 (photo 4.5) |
| Sides of the rims | 14.5 (photo 5.0) | 6.5 (photo 5.0) |

What the ruler did:

- after the lens openings: 10738 dots of white taken off (the AI's frame-only scan has no frame there)
- after frame was put back from the photo: 4753 dots of white taken off
- the frame's own dots made solid again along the rim: 148
- after the rim repair: 131 dots of white taken off

![ruler](ai-ruler/pmwoni83s26-ruler.jpg)

## INTACT 6075 - Transparent grey (`pmwoo0lkm8`)

Photo the robot cuts from: the whitened photo (no photo-as-taken kept). Material typed in Admin: TR90; rim: Full rim.

| | today | with the AI ruler | the AI's frame-only scan |
|---|---|---|---|
| **White kept as frame (dots)** | 8006 | **943** | 152 |
| Dots kept as frame | 51369 | 43809 | 43087 |
| Typical thickness of the frame's lines (dots) | 20.0 | 14.0 | 8.0 |
| Robot's own checks | pass | pass | - |
| Seconds | 41 | 152 | - |

**Rim thickness, dot by dot against the photo** (72 lines out from the middle of each lens; "photo" = how many dots wide the rim is in the photo on that line, measured at half its own darkness):

| | today | with the AI ruler |
|---|---|---|
| Places where the cut keeps 1.5+ dots LESS rim than the photo has | **0 of 139** | **1 of 140** |
| Top of the rims: cut (photo), middle value in dots | 18.0 (photo 12.0) | 14.5 (photo 12.0) |
| Bottom of the rims | 21.0 (photo 15.2) | 17.5 (photo 15.0) |
| Sides of the rims | 21.0 (photo 14.0) | 17.2 (photo 13.8) |

What the ruler did:

- after the lens openings: 5063 dots of white taken off (the AI's frame-only scan has no frame there)
- after frame was put back from the photo: 1438 dots of white taken off
- the frame's own dots made solid again along the rim: 281
- after the rim repair: 42 dots of white taken off

![ruler](ai-ruler/pmwoo0lkm8-ruler.jpg)

## All frames

| frame | white kept today | white kept with the ruler | checks today | checks with the ruler | rim thinner than the photo: places today | with the ruler |
|---|---|---|---|---|---|---|
| BYE BYE 260816 Grey | 3129 | 215 | pass | pass | 1 | 2 |
| TOM HARDY FSURE 5108 Silver | 12886 | 588 | REJECT | pass | 1 | 2 |
| INTACT 6075 Transparent grey | 8006 | 943 | pass | pass | 0 | 1 |

