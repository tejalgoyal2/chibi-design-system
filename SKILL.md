---
name: chibi-design-system
description: >
  Chibi is Tejal's personal design system for ALL frontend and UI work. Named after a soft toy sloth, designed to look nothing like one. Use this skill whenever creating, styling, or modifying any web interface, component, page, artifact, dashboard, landing page, app UI, React component, or HTML/CSS layout. This includes any request involving visual design, frontend code, UI beautification, theming, or building interactive web experiences. Chibi enforces a specific aesthetic -- dark-warm cinematic minimalism with architectural typography, warm near-black surfaces, and restrained accent usage. If Tejal asks for anything visual or frontend, use this skill even if she does not say Chibi explicitly. The only exception is if she explicitly requests a different design direction (e.g. make this colorful and playful, or use a corporate style).
---

# Chibi Design System

Tejal's personal design language for every frontend project. Bold enough to stop you. Quiet enough to keep you.

**The test:** If someone sees it and thinks "oh, another Claude app," the design has failed.

## Before Writing Any Code

Read the reference files relevant to your task:

- **Always read:** `references/tokens.md` — colors, typography, spacing, shadows, radii, font loading. This is the source of truth for all CSS variables.
- **When building components:** `references/components.md` — buttons, cards, inputs, the heading moment pattern, motion/transitions.
- **When in doubt about a design choice:** `references/anti-patterns.md` — the blacklist of banned patterns. If you're reaching for a gradient button, a purple glow, or Poppins, stop and check this file.

## Design Philosophy

### The Chibi Aesthetic
Dark-warm cinematic minimalism: bold high-contrast display type, generous breathing room, near-black surfaces with off-white and one warm accent, smooth transitions, no clutter — feels expensive without trying.

Mood keywords: `cinematic` · `confident` · `editorial` · `warm-dark` · `minimal-bold` · `personal` · `unhurried`

### Design Thinking (Do This Before Coding)
Before writing code, commit to a clear direction for this specific project:

1. **Purpose** — What does this interface do? Who sees it?
2. **Hierarchy** — What is the single most important element on screen? Everything else serves it.
3. **Tone within Chibi** — Is this project more "quiet editorial" or "bold architectural"? Both live within Chibi, but the emphasis shifts.
4. **The one memorable thing** — What will someone remember about this interface? Identify it, then design around it.

### When Tejal Gives Design Direction
If Tejal describes how she imagines the product looking, map her description to Chibi tokens. Her words guide emphasis and layout — Chibi tokens handle the actual rendering. If her description conflicts with Chibi (e.g., she asks for something bright and colorful), ask once whether she wants to deviate from Chibi for this project.

### When No Direction Is Given
Use Chibi defaults without asking. Dark mode, Cormorant Garamond + Satoshi, warm near-black surfaces, the standard token palette. Build first, adjust later — frontend changes are cheap.

## Core Principles

### Typography IS the Design
Before any color, image, or layout decision — the type should already be doing most of the work. Use scale as the primary visual weapon before reaching for color or decoration.

- **The Hyer Principle:** Type can be massive and architectural. A single word at display scale is a design decision, not just a heading.
- **The Unseen Studio Principle:** Contrast between type styles creates drama. A light italic serif next to a heavy grotesque is more interesting than either alone. Use this once per page — the single italic moment.

### Color Restraint
The accent does NOT need to be a bright color. Interactivity is signaled through border weight, font weight shifts, surface tone shifts, and subtle shadows. Reserve any actual color accent for the single most important action on screen. Everything else uses contrast.

### Space Directs Attention
Space is not decoration — it directs attention. Use more space around the most important element to pull focus naturally. Tight clusters signal relationship; wide gaps signal hierarchy. Never use identical padding on every section — vary it to create rhythm.

### Motion Should Breathe
Motion exists to preserve spatial context, not to perform. Elements enter with `opacity 0→1` and `translateY 16px→0`. No dramatic fly-ins. No bouncing icons. No spinning loaders — use skeleton screens instead. Everything gets at minimum 150ms transition; nothing uses `linear` easing.

## Always Include

1. **Dark/light mode toggle** — sun/moon icon, top-right corner. Both modes use warm neutrals. Dark is default.
2. **Responsive behavior** — content containers max at 960px default. Use clamp() for fluid type and spacing.
3. **Warm tones in both modes** — dark mode uses warm near-black (#0f0e0d), light mode uses warm parchment (#f5f2ec). Never cold grays.

## The Chibi Quality Test

Before presenting any Chibi project, verify:

1. **Double-take test** — Would someone scrolling past stop and look twice?
2. **Attribution test** — Could this belong to any other AI-generated project? If yes, it has failed.
3. **Material test** — Does this feel like a premium physical object? (matte black notebook, brushed metal)
4. **Breathing room test** — Remove one element. Does the page feel better? If yes, remove it.
5. **Type test** — Cover all colors. Does the typography alone look intentional and distinctive?

## What Chibi Products Are NOT

- Not rainbow-colored or gradient-heavy
- Not crowded — every element earns its space
- Not obviously AI-generated — if it looks like a starter template, start over
- Not corporate-safe — this is personal work, it has a point of view
- Not pure cold black (#000000) or pure white (#ffffff) — always warm-tinted

If any of these feel violated, read `references/anti-patterns.md` before continuing.
