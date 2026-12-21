<!--
 Copyright 2026 Simone Coniglio

 This work is licensed under the Creative Commons Attribution-ShareAlike 4.0
 International License. To view a copy of this license, visit
 http://creativecommons.org/licenses/by-sa/4.0/ or send a letter to Creative
 Commons, PO Box 1866, Mountain View, CA 94042, USA.
-->

# Box subdivision: talk material

This repository holds the material of a talk on the box-subdivision outer
approximation of
[gemseo-box-subdivision](https://github.com/SimoneConiglio/gemseo-box-subdivision).

## Links

| material | link |
|----------|------|
| Manuscript (PDF) | [main.pdf](https://github.com/SimoneConiglio/gemseo-box-subdivision-paper/blob/main/main.pdf) |
| Online Resource 1 (PDF) | [supplement.pdf](https://github.com/SimoneConiglio/gemseo-box-subdivision-paper/blob/main/supplement.pdf) |
| Slides of the talk (HTML) | [index.html](https://simoneconiglio.github.io/gemseo-box-subdivision-talk/presentation/index.html) |
| The method on one slide (PowerPoint) | [one-pager.pptx](https://github.com/SimoneConiglio/gemseo-box-subdivision-talk/raw/main/presentation/one-pager.pptx) |
| Narrated video (MP4, 27 min) | [box_subdivision.mp4](https://simoneconiglio.github.io/gemseo-box-subdivision-talk/video/box_subdivision.mp4) |
| Short video for social networks (MP4, 3 min, square) | [box_subdivision_short.mp4](https://simoneconiglio.github.io/gemseo-box-subdivision-talk/video/box_subdivision_short.mp4) |
| Code, documentation and experiments | [gemseo-box-subdivision](https://github.com/SimoneConiglio/gemseo-box-subdivision) |


| path | contents |
|------|----------|
| `presentation/index.html` | a 14-slide deck for a ten-minute talk, with its animations |
| `presentation/one-pager.html` | the method on a single slide, its animations as looping GIFs |
| `presentation/one-pager.pptx` | the same slide for PowerPoint, the GIFs playing in the slide show; built by `presentation/one-pager-pptx.js` |
| `video/box_subdivision.mp4` | the narrated video, 27 minutes, 1080p |
| `video/box_subdivision_short.mp4` | a short version, 3 minutes, 1080×1080, with captions, from `docs/video_short.py` of the code repository |

## Presenting

Open the [slides online](https://simoneconiglio.github.io/gemseo-box-subdivision-talk/presentation/index.html),
or download the repository and open `presentation/index.html` in a browser; the
slides need the `presentation/media/` folder beside them.

| key | action |
|-----|--------|
| → ↓ space, or a click on the right | next slide |
| ← ↑, or a click on the left third | previous slide |
| F | full screen |
| N | speaker notes |

The animation of a slide plays, looping, while the slide is shown. The fonts
come from Google Fonts; offline, the slides fall back to Georgia and Arial.

## Sources

The video and the animations are drawn with Manim by
[`docs/video.py`](https://github.com/SimoneConiglio/gemseo-box-subdivision/blob/main/docs/video.py)
of the code repository, whose docstring says how to render them.
