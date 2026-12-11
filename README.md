# A co-scientist for protein design

Towards open-weight AI for accelerated scientific discovery.

A talk by **Kristina Gagalova**, Research Fellow, Centre for Crop and Disease Management (CCDM), Curtin University.

## View the talk

**https://kristinagagalova.github.io/co-scientist-protein-design/**

Arrow keys or swipe. Slides with build animations show dots beside the section
name in the footer: the right arrow advances one build at a time, the down arrow
skips to the next slide. Press `O` for the thumbnail overview and use the
Fullscreen button to present. A PDF of the slides is linked in the footer.

## What the talk covers

| Section | Slides |
|---|---|
| Intro and bioinformatics | 3–5 |
| Breakthrough in protein design | 6–10 |
| Protein design for crop research | 11–13 |
| Co-scientist pipeline | 14–20 |
| Perspectives on AI for research | 21–25 |

The core argument: in a generative protein-design campaign most candidates are
discarded at the filtering step, and with them the only measurements that say
where the design space *fails*. Treating that cutoff as a label rather than a
dead end turns each round into training data for the next. A simulated
RFdiffusion binder campaign in the talk goes from a 7% hit rate in round 1 to
93% in round 2 on that basis alone.

The second half argues for running this on open-weight models under local
control, for reasons of intellectual property, reproducibility, validation
against real assays, and compute budget.

## Repository contents

```
index.html     the slide player (self-contained, no build step, no dependencies)
slides/        44 rendered frames, the diffusion GIF and the 7B1I video
thumbs/        25 slide thumbnails for the overview grid
*.pdf          the deck as a PDF
```

The 44 frames come from 25 slides: seven slides carry PowerPoint build
animations, and each build state is rendered as its own frame so the browser can
replay them. The embedded video and GIF are overlaid on their slides at the
position and size of the original shapes, because a PDF render cannot hold
moving images.

## Serving it elsewhere

Static files, nothing to build:

```sh
python3 -m http.server 8000
```
