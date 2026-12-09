# AI steps test: which step leaves the white on the rim

Run 11342, 09 Dec 2026 09:48 UTC. A test only: nothing was saved on any frame, the shop or the photo store.

On every picture, **RED** = dots kept as frame that have the plain sheet's own colour (sheet stuck to the frame). The step where the red appears, or grows, is the step that leaves the white. On a see-through frame the rim itself is nearly the sheet's colour, so there the CHANGE from step to step is what counts, not the number itself.

Models: **A** = ROBOT TODAY (BiRefNet, 1024 dots); **B** = BiRefNet HR (2048 dots); **C** = BiRefNet HR-matting (2048 dots); **D** = BiRefNet V2 (new): BiRefNet-V2-DIS5K; **D2** = BiRefNet V2 (new): BiRefNet-V2-HRSOD; **E** = BEN2.

BiRefNet V2: Hugging Face lists 20 models by BiRefNet's author; with V2 in the name: ZhengPeng7/BiRefNet-V2-DIS5K, ZhengPeng7/BiRefNet-V2-HRSOD, ZhengPeng7/BiRefNet-V2-COD, ZhengPeng7/BiRefNet-V2_lite-DIS5K.

## BYE BYE 260816 - Grey (`pmx1i9mo44`)

Photo the robot cuts from: the photo AS TAKEN (grey copy). Material typed in Admin: TR90; rim: Full rim; treated as metal: no; lens step: yes.

**The robot today, step by step:**

| step | dots kept as frame | of them sheet-coloured (RED) | change |
|---|---|---|---|
| 1. The AI's own scan | 116776 | 82309 | - |
| 2. Edges made fine | 117728 | 82700 | +391 |
| 3a. Lens openings found in the photo | 31126 | 3685 | -79015 |
| 3b. Glass cleared by its colour | 31126 | 3685 | +0 |
| 3c. Lens shape cleared | 31075 | 3638 | -47 |
| 3d. Inner lens cleared | 30953 | 3545 | -93 |
| 3. Lens step finished | 30953 | 3545 | +0 |
| 4. Clean-ups | 30916 | 3545 | +0 |
| 5. Sheet ring peeled off | 30378 | 3274 | -271 |
| 5b. Outer edge taken from the AI | 29860 | 3151 | -123 |
| 6. Cropped and levelled | 30491 | 3129 | -22 |
| 7. FINISHED cut-out | 30491 | 3129 | +0 |

Most sheet-coloured dots are ADDED at: **2. Edges made fine** (+391). The AI's own scan starts with 82309; the finished cut-out has 3129.

**Each scanning model, its own raw scan and the robot's finished cut made from it:**

| model | raw scan: dots kept | raw scan: sheet-coloured | finished: dots kept | finished: sheet-coloured | robot's checks | seconds |
|---|---|---|---|---|---|---|
| A ROBOT TODAY (BiRefNet, 1024 dots) | 116776 | 82309 | 30491 | 3129 | pass | 76 |
| B BiRefNet HR (2048 dots) | 116745 | 82318 | 30647 | 3229 | pass | 122 |
| C BiRefNet HR-matting (2048 dots) | 28668 | 1 | 28367 | 2050 | pass | 125 |
| D BiRefNet V2 (new): BiRefNet-V2-DIS5K | 0 | 0 | 0 | 0 | REJECT: the cut stopped: Trimap did not contain foreground values (values >= 0 | 42 |
| D2 BiRefNet V2 (new): BiRefNet-V2-HRSOD | 0 | 0 | 0 | 0 | REJECT: the cut stopped: Trimap did not contain foreground values (values >= 0 | 42 |
| E BEN2 | 116119 | 82318 | 30578 | 3343 | pass | 35 |

![steps](ai-steps/pmx1i9mo44-steps.jpg)

![scans](ai-steps/pmx1i9mo44-scans.jpg)

## TOM HARDY FSURE 5108 - Silver (`pmwoni83s26`)

Photo the robot cuts from: the whitened photo (no photo-as-taken kept). Material typed in Admin: Metal; rim: Full rim; treated as metal: yes; lens step: yes.

**The robot today, step by step:**

| step | dots kept as frame | of them sheet-coloured (RED) | change |
|---|---|---|---|
| 1. The AI's own scan | 149458 | 109016 | - |
| 2. Edges made fine | 150132 | 109604 | +588 |
| 3a. Lens openings found in the photo | 29867 | 11470 | -98134 |
| 3b. Glass cleared by its colour | 29867 | 11470 | +0 |
| 3c. Lens shape cleared | 28973 | 11160 | -310 |
| 3d. Inner lens cleared | 28761 | 11032 | -128 |
| 3. Lens step finished | 28761 | 11032 | +0 |
| 4. Clean-ups | 28748 | 11032 | +0 |
| 5. Sheet ring peeled off | 26548 | 9452 | -1580 |
| 5b. Outer edge taken from the AI | 26463 | 9343 | -109 |
| 6. Cropped and levelled | 31421 | 13482 | +4139 |
| 6b. Rim repaired | 30903 | 12886 | -596 |
| 7. FINISHED cut-out | 30903 | 12886 | +0 |

Most sheet-coloured dots are ADDED at: **6. Cropped and levelled** (+4139). The AI's own scan starts with 109016; the finished cut-out has 12886.

**Each scanning model, its own raw scan and the robot's finished cut made from it:**

| model | raw scan: dots kept | raw scan: sheet-coloured | finished: dots kept | finished: sheet-coloured | robot's checks | seconds |
|---|---|---|---|---|---|---|
| A ROBOT TODAY (BiRefNet, 1024 dots) | 149458 | 109016 | 30903 | 12886 | REJECT: Robot check: the rim came out thinner on the left lens (top, 30% of th | 44 |
| B BiRefNet HR (2048 dots) | 149607 | 109011 | 30870 | 12944 | REJECT: Robot check: the rim came out thinner on the left lens (top, 23% of th | 126 |
| C BiRefNet HR-matting (2048 dots) | 17204 | 147 | 14845 | 832 | REJECT: Robot check: the rim came out thinner on the left lens (top, 7% of the | 134 |
| D BiRefNet V2 (new): BiRefNet-V2-DIS5K | 1784 | 75 | 1784 | 75 | REJECT: the cut stopped: Trimap did not contain foreground values (values >= 0 | 39 |
| D2 BiRefNet V2 (new): BiRefNet-V2-HRSOD | 1861638 | 1809266 | 1861638 | 1809266 | REJECT: the cut stopped: Trimap did not contain background values (values <= 0 | 38 |
| E BEN2 | 147552 | 108617 | 30724 | 12449 | pass | 38 |

![steps](ai-steps/pmwoni83s26-steps.jpg)

![scans](ai-steps/pmwoni83s26-scans.jpg)

## INTACT 6075 - Transparent grey (`pmwoo0lkm8`)

Photo the robot cuts from: the whitened photo (no photo-as-taken kept). Material typed in Admin: TR90; rim: Full rim; treated as metal: no; lens step: yes.

**The robot today, step by step:**

| step | dots kept as frame | of them sheet-coloured (RED) | change |
|---|---|---|---|
| 1. The AI's own scan | 177847 | 118132 | - |
| 2. Edges made fine | 177841 | 118081 | -51 |
| 3a. Lens openings found in the photo | 47673 | 6228 | -111853 |
| 3b. Glass cleared by its colour | 47673 | 6228 | +0 |
| 3c. Lens shape cleared | 47538 | 6113 | -115 |
| 3d. Inner lens cleared | 47441 | 6067 | -46 |
| 3. Lens step finished | 47441 | 6067 | +0 |
| 4. Clean-ups | 47423 | 6067 | +0 |
| 5. Sheet ring peeled off | 45974 | 5331 | -736 |
| 5b. Outer edge taken from the AI | 45974 | 5294 | -37 |
| 6. Cropped and levelled | 51369 | 8006 | +2712 |
| 7. FINISHED cut-out | 51369 | 8006 | +0 |

Most sheet-coloured dots are ADDED at: **6. Cropped and levelled** (+2712). The AI's own scan starts with 118132; the finished cut-out has 8006.

**Each scanning model, its own raw scan and the robot's finished cut made from it:**

| model | raw scan: dots kept | raw scan: sheet-coloured | finished: dots kept | finished: sheet-coloured | robot's checks | seconds |
|---|---|---|---|---|---|---|
| A ROBOT TODAY (BiRefNet, 1024 dots) | 177847 | 118132 | 51369 | 8006 | pass | 41 |
| B BiRefNet HR (2048 dots) | 177859 | 118149 | 49779 | 6779 | pass | 131 |
| C BiRefNet HR-matting (2048 dots) | 43087 | 152 | 52440 | 5051 | REJECT: Robot check: the rim came out thinner on the right lens (bottom, 42% o | 128 |
| D BiRefNet V2 (new): BiRefNet-V2-DIS5K | 537846 | 520865 | 65392 | 64927 | REJECT: Please re-take this photo: an arm shows beside the frame, so the phone | 60 |
| D2 BiRefNet V2 (new): BiRefNet-V2-HRSOD | 0 | 0 | 0 | 0 | REJECT: the cut stopped: Trimap did not contain foreground values (values >= 0 | 36 |
| E BEN2 | 176935 | 118033 | 51714 | 8417 | pass | 35 |

![steps](ai-steps/pmwoo0lkm8-steps.jpg)

![scans](ai-steps/pmwoo0lkm8-scans.jpg)

