---
name: cinematic-ai-frontend
description: >-
  Builds anti-slop, SpaceX-inspired cinematic AI web frontends (single-console
  landing, real looping 1080p video backdrop, 60fps GPU-only view transitions,
  live SSE pipeline visualization, upright bold bilingual typography, and
  Playwright visual verification). Use when the user wants a high-craft dark
  or cinematic AI/RAG/medical/tech web app, asks to remove "AI slop" while
  keeping rich visual materiality, wants a SpaceX-style looping video homepage,
  or needs smooth 60fps transitions and browser screenshot verification.
---

# Cinematic AI Frontend Craft

End-to-end procedure for designing, building, and visually verifying flagship AI / RAG / tech-product web frontends that avoid both "cheap neon AI slop" and "empty bare-box minimalism".

## Dependencies

Reuse these already-installed global skills rather than reimplementing their rules:

- **`design-taste-frontend`**: Core visual craft, copy restraint, equal edges, and finish-gate discipline.
- **`gsap-core` & `gsap-performance`**: Transform/opacity-first animation discipline and `prefers-reduced-motion` handling.
- **`ponytail`**: Keep component code minimal, single-responsibility, and free of dead scaffolding.

For concrete CSS recipes, grading formulas, and battle-tested component patterns, read [patterns-and-pitfalls.md](./references/patterns-and-pitfalls.md).

## Workflow

### 1. Define a Three-Act Information Architecture
Avoid cluttered dashboards on first load. Structure AI/RAG interfaces into three clean acts:
1. **Act I — Single-Console Landing**: Floating transparent header + bold centered display headline + machined frosted-glass command console (`max-width: 680px`) + 3 concise quick-prompt pills. Zero glowing status badges, zero dot-grid wallpaper, zero redundant disclaimer micro-copy.
2. **Act II — Live Execution Theater**: Expand workspace generously on desktop (`max-width: 1020px`, cards & docked bar aligned at `~964px`). Stream real SSE steps with live timing and a crisp domain-relevant topology visualization.
3. **Act III — Smooth Fold & Result Reveal**: Smoothly fold the pipeline panel into a compact summary bar, reveal the structured answer cleanly below, and keep supporting sources in a slide-over frosted drawer. Always support a live/demo toggle for offline resilience.

### 2. Source & Visually Vet Full-Bleed Looping Video Backdrops
When building a SpaceX-style full-bleed motion homepage:
1. **Prefer local 1080p MP4/WebM + static first-frame `poster` over `.gif`** (`<video autoplay muted loop playsinline preload="auto">`), keeping automatic `<img>` fallback if the user later swaps in a `.gif`, plus a quiet bottom-right pause/play toggle and `prefers-reduced-motion` pause handling.
2. **Never trust stock titles blindly**: Always download thumbnails or extract frames and visually inspect them before recommending or installing. Reject watermarked paid previews (e.g. iStock), bright posing stock actors, low-poly sci-fi corridors, and oversized cluttered macro close-ups.
3. **Curate visual galleries when the user wants to pick**: Present 3–6 clearly distinct candidates with real embedded keyframe thumbnails and direct watch links rather than bare URLs.

### 3. Apply Materiality-Matched Color Grading (Zero Blur-on-Video Jank)
Calibrate the backdrop filter strictly to the footage type (see exact formulas in [patterns-and-pitfalls.md](./references/patterns-and-pitfalls.md)):
- **Real daylight live-action footage (people, clinics, labs)**: Keep natural skin tones (`saturate(0.84) contrast(1.06) brightness(0.76)`, zero `hue-rotate`), paired with a light top/bottom gradient and soft center radial cushion so the scene breathes clearly while text stays ≥ 10:1 contrast.
- **Saturated dark CGI footage**: Lower saturation (`0.24–0.35`), raise contrast (`1.2+`), and use only small hue shifts (`-10deg`). Never apply large `hue-rotate(175deg)` + `sepia()` on blue/purple footage (it produces muddy brown).
- **Active/Result views must stay visibly alive**: Never blur the background into a dead black void. Keep `<video>` `filter` **100% static** and cross-fade a separate pure-GPU `.cinema-dim-veil` (`opacity: 0 → 0.48`) so the darker moving video remains sharp and recognizable behind glass panels.

### 4. Enforce Locked-60fps Transitions & Crisp Typography
1. **Pure GPU transitions only**:
   - Never animate CSS `filter: blur(...)` over a playing 1080p `<video>`.
   - Never animate `clip-path` on an element that also uses `backdrop-filter: blur(...)`.
   - Use `<Transition name="stage-fade" mode="out-in" :duration="{ enter: 240, leave: 160 }">` (explicit `:duration` prevents Vue from waiting on longer nested child transitions).
   - Fold/expand collapsible panels with CSS Grid (`grid-template-rows: 0fr ↔ 1fr` + `opacity`) instead of abrupt `v-if` snaps.
   - Run GSAP entrance once on initial mount only; let Vue `<Transition>` own subsequent view switches to prevent double-animation clashes.
2. **Upright bold bilingual typography**:
   - Use **`Plus Jakarta Sans` + `Inter` + `Noto Sans SC` (weight `700`, `-0.03em` tracking)** for headlines, brand marks, and key UI labels instead of narrow decorative serifs.
   - Place text `drop-shadow` on the outer heading element, **never** inside an `overflow: hidden` reveal mask (which clips the shadow into a visible dark rectangle).

### 5. Run Real-Browser Visual & Functional Verification (Finish Gate)
Never declare a frontend change complete from code edits or `vite build` alone:
1. Run production build (`npm run build`) and confirm zero build errors.
2. Open the live dev server in Playwright (GPU enabled) and verify **all four views**:
   - Desktop Landing (`1440×900`, both primary languages if bilingual)
   - Desktop Active Pipeline (`1440×900`, confirm wide panel sizing & visible dark video backdrop)
   - Desktop Result Reveal (`1440×900`, confirm smooth fold, legible prose, and evidence drawer)
   - Mobile (`390×844`, confirm zero horizontal overflow and clean wrapping)
3. Programmatically assert `<video>` `readyState >= 3 && !paused`, `0` console errors, and `0` console warnings.
4. Visually inspect every captured screenshot via `read_file` and fix any contrast, shadow-clipping, tint, or proportion defect before replying to the user.

## Common Mistakes

- **Animating `filter: blur()` on live video**: Drops laptops to ~15fps during page transitions. Always use a static video filter + GPU `opacity` dim veil.
- **Over-darkening real-world footage**: Crushing daylight live-action below `brightness(0.6)` + heavy black scrim makes the homepage look gloomy and dead.
- **Keeping narrow `720px` containers on active workspaces**: Looks cramped on 1080p/2K monitors; keep landing compact (`680px`) but expand active/result workspaces to `960–1020px`.
- **Putting `drop-shadow` inside an `overflow: hidden` title mask**: Produces a visible rectangular box halo behind the headline.
- **Holding backend locks across SSE `yield` statements**: If pairing with a Python/FastAPI SSE backend, never hold `threading.Lock` across `yield` or browser reloads will permanently deadlock subsequent queries.
