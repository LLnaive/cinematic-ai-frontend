# Reference Patterns & Concrete Recipes

Concrete CSS, Vue, and verification recipes distilled from building `MedPulse`.

## 1. Full-Bleed Cinema Backdrop + Pure-GPU Dim Veil

Structure (`CinematicBackdrop.vue`):
- Layer 1: Static poster `<img>` (`is-hidden` once video `canplay` fires) prevents blank dark flash on initial load.
- Layer 2: `<video autoplay muted loop playsinline preload="auto" disablepictureinpicture>` (or `<img>` automatically when `src` ends in `.gif`/`.webp`/`.png`/`.jpg`).
- Layer 3: `.cinema-scrim` — static editorial gradient + subtle center radial legibility cushion.
- Layer 4: `.cinema-dim-veil` — pure `#05070a` overlay animated via **GPU `opacity` only** (`0` on landing → `0.48` on active/result views).
- Control: Quiet 34×34px frosted circular pause/play button tucked at `right: 28px; bottom: 24px`, honoring `prefers-reduced-motion: reduce`.

### Calibrated Filter Formulas

```css
/* Case A: Real daylight live-action footage (preserves natural human skin & room detail) */
.cinema-media--daylight {
  filter: saturate(0.84) contrast(1.06) brightness(0.76);
}

/* Case B: High-saturation dark CGI footage (tames neon blue/purple into restrained obsidian-slate) */
.cinema-media--dark-cgi {
  filter: saturate(0.26) contrast(1.24) brightness(0.54) hue-rotate(-10deg);
}

/* Pure GPU dim transition for active/report pages (NEVER animate blur on playing video) */
.cinema-dim-veil {
  position: absolute;
  inset: 0;
  background: rgba(5, 7, 10, 1);
  opacity: 0;
  transition: opacity 480ms cubic-bezier(0.22, 1, 0.36, 1);
  will-change: opacity;
}
.cinema-backdrop.is-dimmed .cinema-dim-veil {
  opacity: 0.48;
}
```

## 2. Locked-60fps Vue Transitions & Smooth Accordion Fold

```html
<!-- Explicit :duration prevents waiting on longer nested child transitions -->
<Transition name="stage-fade" mode="out-in" :duration="{ enter: 240, leave: 160 }">
  <section v-if="view === 'landing'" key="landing" class="landing">...</section>
  <section v-else key="active" class="active-flow">...</section>
</Transition>

<!-- Smooth CSS Grid panel fold instead of abrupt v-if snap -->
<div class="panel-fold" :class="{ 'is-open': theaterExpanded }">
  <div class="panel-fold-inner">
    <PipelineTheater ... />
  </div>
</div>
```

```css
.stage-fade-enter-active {
  transition: opacity 240ms cubic-bezier(0.22, 1, 0.36, 1), transform 240ms cubic-bezier(0.22, 1, 0.36, 1);
  will-change: opacity, transform;
}
.stage-fade-leave-active {
  transition: opacity 160ms ease-in, transform 160ms ease-in;
  will-change: opacity, transform;
}
.stage-fade-enter-from { opacity: 0; transform: translateY(12px); }
.stage-fade-leave-to   { opacity: 0; transform: translateY(-8px); }

.panel-fold {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  transform: translateY(-6px);
  pointer-events: none;
  margin-top: -12px;
  transition:
    grid-template-rows 380ms cubic-bezier(0.22, 1, 0.36, 1),
    opacity 280ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 340ms cubic-bezier(0.22, 1, 0.36, 1),
    margin-top 380ms cubic-bezier(0.22, 1, 0.36, 1);
}
.panel-fold.is-open {
  grid-template-rows: 1fr;
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
  margin-top: 0;
}
.panel-fold-inner {
  overflow: hidden;
  padding: 2px;
  margin: -2px;
}
```

## 3. Upright Bold Bilingual Typography & Unclipped Shadow

```html
<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&family=Noto+Sans+SC:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap"
  rel="stylesheet"
/>
```

```css
:root {
  --font-display: "Plus Jakarta Sans", "Inter", "Noto Sans SC", -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  --font-sans: "Inter", "Noto Sans SC", -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  --font-mono: "JetBrains Mono", "SF Mono", Consolas, monospace;
}

/* Put drop-shadow on outer heading, NEVER on inner element clipped by overflow: hidden */
.landing-title {
  font-family: var(--font-display);
  font-weight: 700;
  letter-spacing: -0.032em;
  filter: drop-shadow(0 4px 22px rgba(0, 0, 0, 0.45));
}
.title-mask { display: block; overflow: hidden; padding: 0.04em 0 0.14em; }
.title-inner {
  display: inline-block;
  background: linear-gradient(180deg, #ffffff 0%, #eef3f9 68%, #c7d2e0 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}
```

## 4. Responsive Scale Proportions

- **Landing console**: `max-width: 680px` centered vertically inside full-bleed cinema hero.
- **Active workspace (`stage`)**: `max-width: 1020px; padding: 0 28px;` (inner panels & follow-up dock flush at `964px`).
- **Smoked Liquid Glass surface**: `background: linear-gradient(180deg, rgba(14, 18, 25, 0.76) 0%, rgba(9, 12, 18, 0.84) 100%); backdrop-filter: blur(22px);` with `1px` specular bezel + `inset 0 1px 0 rgba(255, 255, 255, 0.09)`.

## 5. Playwright Verification Gate Checklist

Run in real Chromium (never `--disable-gpu`):
1. `1440×900` Landing (primary + secondary language): check video `readyState >= 3 && !paused`, display font loaded (`document.fonts.ready`), brightness & text contrast, zero shadow-box clipping.
2. `1440×900` Active Pipeline: check panel width (`~964px`), visible darkened video backdrop behind glass, crisp SVG topology alignment.
3. `1440×900` Clinical/AI Report: check smooth panel fold, readable body prose (`16px`), working source drawer.
4. `390×844` Mobile: check zero horizontal scroll, balanced quick-prompt wrapping, clear framing.
5. Assert `0` console errors and `0` console warnings across the entire session.
