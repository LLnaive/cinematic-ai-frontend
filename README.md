# cinematic-ai-frontend

**An open-source Agent Skill for building anti-slop, SpaceX-inspired cinematic AI & RAG web frontends.**

[English](./README.md) | [简体中文](./README.zh-CN.md)

[![Agent Skill](https://img.shields.io/badge/Agent-Skill-111827?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](./LICENSE)
[![Works With](https://img.shields.io/badge/Compatible-Grok%20Build%20%7C%20Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20Gemini%20CLI-059669?style=flat-square)](#installation)

---

## Why This Skill Exists

AI-generated web frontends usually fail in one of two ways:

1. **Cheap "AI Slop"**: Glowing status-dot pills, saturated cyan/purple neon borders, dot-grid wallpaper, 4-level nested boxes, and walls of filler disclaimer text.
2. **Sterile Bare-Box Minimalism**: Stripping away every visual cue until the app becomes a lifeless black screen with a plain `<input>`.

**`cinematic-ai-frontend`** encodes a battle-tested workflow distilled from six real-world design & performance iterations of a live medical RAG console. It teaches coding agents how to keep information architecture radically minimal while delivering flagship materiality, real looping 1080p video backdrops, locked 60fps GPU transitions, authoritative bilingual typography, and a real-browser Playwright finish gate.

---

## What This Skill Enforces

| Dimension | Typical Pitfall | Enforced Standard |
| :--- | :--- | :--- |
| **Page Structure** | Cluttered dashboards & redundant copy on load | **Three-Act Narrative**: Single-console landing (`680px`) → Live wide SSE execution theater (`964–1020px`) → Smooth accordion fold + report & slide-over evidence drawer |
| **Motion Backdrop** | Heavy low-color `.gif`, watermarked stock previews, or dead black blur on subpages | Local royalty-free **1080p MP4 + poster frame** (`<video autoplay muted loop playsinline>`), visual thumbnail vetting, `.gif` swap compatibility, and crisp darkened video kept alive behind subpages |
| **Color Grading** | Desaturating live-action people into grey skin, or rotating blue CGI into muddy brown | Materiality-matched CSS grading: natural low-key exposure for daylight live-action (`saturate(0.84) contrast(1.06) brightness(0.76)`) vs. restrained obsidian-slate for saturated dark CGI |
| **60fps Transitions** | Animating `filter: blur()` over live 1080p video or `clip-path` over `backdrop-filter` | **GPU-only compositing**: static video filter + pure `opacity` dim veil, bounded `<Transition :duration="{ enter: 240, leave: 160 }">`, and CSS Grid `0fr ↔ 1fr` panel fold |
| **Typography & Details** | Narrow quirky serifs in English tech UI; `overflow: hidden` clipping headline drop-shadows | **Upright bold bilingual stack** (`Plus Jakarta Sans` + `Inter` + `Noto Sans SC`, weight `700`), outer-element unclipped shadows, wide desktop workspace proportions |
| **Verification Gate** | Declaring "done" after `vite build` without inspecting rendered pixels | Mandatory **Playwright real-browser check** (GPU enabled): desktop EN/ZH landing, active pipeline, report reveal, mobile `390×844`, `video.readyState >= 3`, and `0` console errors |

---

## Repository Structure

```text
cinematic-ai-frontend/
├── SKILL.md                           # Main skill trigger & 5-phase agent runbook
├── references/
│   └── patterns-and-pitfalls.md       # Concrete CSS/Vue recipes, grading formulas & Playwright gate
├── README.md                          # English documentation
├── README.zh-CN.md                    # Simplified Chinese documentation
└── LICENSE                            # MIT License
```

The skill uses **progressive disclosure**: agents load only the short YAML frontmatter at startup, read the concise 75-line `SKILL.md` when triggered, and pull `references/patterns-and-pitfalls.md` only when writing code.

---

## Installation

### Antigravity 2.0 (Global — available across all workspaces)

```bash
git clone https://github.com/LLnaive/cinematic-ai-frontend.git ~/.gemini/config/skills/cinematic-ai-frontend
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/LLnaive/cinematic-ai-frontend.git "$env:USERPROFILE\.gemini\config\skills\cinematic-ai-frontend"
```

### Other Agent CLIs & Project-Local Installs

Copy or clone this repository into the corresponding skills directory:

| Tool | Global Path | Project-Local Path |
| :--- | :--- | :--- |
| **Grok Build** | `~/.grok/skills/cinematic-ai-frontend` | `.agents/skills/cinematic-ai-frontend` |
| **Antigravity 2.0** | `~/.gemini/config/skills/cinematic-ai-frontend` | `.agents/skills/cinematic-ai-frontend` |
| **Claude Code** | `~/.claude/skills/cinematic-ai-frontend` | `.claude/skills/cinematic-ai-frontend` |
| **Codex** | `~/.agents/skills/cinematic-ai-frontend` | `.agents/skills/cinematic-ai-frontend` |
| **Gemini CLI** | `~/.gemini/skills/cinematic-ai-frontend` | `.gemini/skills/cinematic-ai-frontend` |
| **OpenCode** | `~/.config/opencode/skills/cinematic-ai-frontend` | `.opencode/skills/cinematic-ai-frontend` |

---

## Usage

Once installed, the skill activates automatically on matching prompts, or you can invoke it explicitly:

```text
Use the cinematic-ai-frontend skill to redesign our RAG web app with a SpaceX-style
full-bleed looping video landing page, smooth 60fps SSE pipeline transitions, and
Playwright screenshot verification.
```

```text
Remove the cheap AI neon look from this frontend while keeping rich frosted-glass
materiality, upright bold typography, and a wider desktop results layout.
```

---

## Recommended Companion Skills (Optional)

`cinematic-ai-frontend` works standalone and composes cleanly if you also have these installed:

- `design-taste-frontend` — copy restraint & layout craft
- `gsap-core` & `gsap-performance` — motion timelines & GPU hygiene
- `ponytail` — lean, minimal diffs without dead scaffolding
- **Playwright MCP** — required for automated real-browser screenshot verification

---

## License

Released under the [MIT License](./LICENSE).
