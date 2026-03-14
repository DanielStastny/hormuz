# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file interactive web article about the Strait of Hormuz crisis, written in Czech. The entire application lives in `index.html` (~1120 lines) — no build system, no package manager, no tests.

## Development

Open `index.html` directly in a browser. No build step or server required (though a local server is needed if testing features that require HTTP, e.g. `python3 -m http.server`).

## Architecture

The file is structured as one self-contained HTML document with three sections:

1. **`<style>` block (lines 10–136):** All CSS using custom properties defined in `:root`. Dark theme with color-coded actors (Iran red, USA blue, Saudi green, etc.). Responsive breakpoints at 700px. Class names are terse (`.tl-item` = timeline item, `.obf` = oil bar fill, `.sc-tab`/`.sc-p` = scenario tab/panel, `.at-tab`/`.at-panel` = actor tab/panel).

2. **HTML body (lines 138–~880):** 10 numbered sections (`#s1`–`#s10`) navigated via a sticky nav bar. Sections cover: geography, strategic importance, timeline, global shipping routes, strait anatomy, key actors (tabbed UI), current crisis, economic impact, European implications, and future scenarios (tabbed: optimistic/realistic/pessimistic).

3. **`<script>` block (lines ~880–1121):** Vanilla JavaScript handling:
   - **Leaflet maps** (`map1`, `map2`, `map3`) with custom markers, polylines, and popups for oil terminals, military bases, shipping lanes, and blockade zones
   - **Intersection Observer** for scroll-triggered animations (bar charts, stat counters, section highlighting in nav)
   - **Tabbed interfaces** for scenarios and actor profiles
   - **Expandable timeline items** (click to toggle `.open` class)
   - **Text-to-speech** (Web Speech API, Czech language) with per-section play/stop buttons and speed controls

## Key External Dependencies (loaded via CDN)

- **Leaflet 1.9.4** — interactive maps (CSS + JS)
- **Google Fonts** — Playfair Display, Lora, Source Sans 3, JetBrains Mono

## Conventions

- All content is in Czech (lang="cs")
- CSS class names are abbreviated (2–3 letter prefixes): `tl-` (timeline), `sc-` (scenario), `at-` (actor tabs), `ob-` (oil bars), `pm` (pulsing map markers)
- Color scheme uses CSS variables: `--accent` (red), `--accent2` (orange), `--accent3` (teal), `--oil` (gold)
- No framework or transpilation — everything is plain HTML/CSS/JS
