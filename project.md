# ARC — Scroll Demo

A premium scroll-driven single-page website built around an AI-generated video.

## What it is
A fictional creative studio called "ARC" (tagline: *Where form meets force*). The site uses the video as a scroll-controlled experience — scrolling through the hero literally scrubs the video forward/backward. Text overlays appear and dissolve in sync with the water arc in the video.

## Client
None — personal demo / experiment.

## Tech Stack
- Plain HTML/CSS/JS (single file, no framework)
- Google Fonts: Cormorant (serif headlines) + DM Sans (body)
- Scroll-driven video via `currentTime` + Intersection Observer for section reveals

## File Structure
```
arc-scroll-demo/
├── index.html   ← everything in one file
├── video.mp4    ← the Higgsfield AI video (local asset)
└── project.md   ← this file
```

## Key Decisions
- 700vh hero so scrolling through it gives a slow cinematic scrub of the 7-second video
- `mix-blend-mode: difference` on nav so it stays readable over any background (white on dark, dark on light)
- Three sections after the hero: editorial quote → dark pillars (Form/Force/Flow) → second video moment → big CTA
- No JS frameworks — keeps it fast and deployable as a static site on Vercel

## Links
- GitHub: https://github.com/CrazyDave12/arc-scroll-demo
- Vercel: https://arc-scroll-demo.vercel.app
