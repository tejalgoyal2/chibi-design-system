# Chibi Component Patterns

Reusable component patterns that follow the Chibi design system. Every component uses tokens from `tokens.md` — never hardcode values.

## Buttons

Chibi buttons signal interactivity through contrast and border weight, not bright color. The accent color is reserved for the single most important action on screen.

```css
/* Primary — inverted contrast, pill shape */
.btn-primary {
  background: var(--color-text);
  color: var(--color-text-inverse);
  font-family: var(--font-body);
  font-size: var(--text-sm);
  font-weight: 500;
  padding: var(--space-3) var(--space-6);
  border-radius: var(--radius-full);
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 180ms var(--ease-out-expo);
  letter-spacing: 0.01em;
}
.btn-primary:hover {
  background: var(--color-accent-hover);
  box-shadow: var(--shadow-md);
}

/* Ghost — invisible until hover, border appears */
.btn-ghost {
  background: transparent;
  color: var(--color-text);
  font-family: var(--font-body);
  font-size: var(--text-sm);
  font-weight: 500;
  padding: var(--space-3) var(--space-6);
  border-radius: var(--radius-full);
  border: 1px solid var(--color-border);
  cursor: pointer;
  transition: all 180ms var(--ease-out-expo);
}
.btn-ghost:hover {
  border-color: var(--color-border-strong);
  background: var(--color-surface-offset);
  box-shadow: var(--shadow-glow);
}
```

## Cards

```css
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
  transition: box-shadow 180ms var(--ease-out-expo),
              border-color 180ms var(--ease-out-expo);
}
.card:hover {
  box-shadow: var(--shadow-md);
  border-color: var(--color-border-strong);
}
```

Cards use border-color shift and shadow depth on hover. No `translateY`, no gradient top-borders, no colored side-borders.

## Inputs

```css
.input {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: var(--space-3) var(--space-4);
  font-family: var(--font-body);
  font-size: var(--text-base);
  color: var(--color-text);
  transition: border-color 180ms var(--ease-out-expo),
              box-shadow 180ms var(--ease-out-expo);
}
.input:focus {
  outline: none;
  border-color: var(--color-border-strong);
  box-shadow: var(--shadow-glow);
}
.input::placeholder {
  color: var(--color-text-faint);
}
```

## The Chibi Heading Moment

One moment per page or major section where the display font is used at dramatic scale. This is the architectural centerpiece — everything else defers to it.

```css
.chibi-headline {
  font-family: var(--font-display);
  font-weight: 300;
  font-size: var(--text-3xl);   /* or --text-hero for hero sections */
  line-height: 1.05;
  letter-spacing: -0.02em;
  color: var(--color-text);
}
.chibi-headline em {
  font-style: italic;
  font-weight: 400;  /* Slightly heavier italic for contrast */
}
```

Usage: pick one word or short phrase in the heading to wrap in `<em>`. This creates the Unseen Studio contrast — roman weight meeting italic in a single heading. Do this once. Not twice.

## Section Labels

Small uppercase labels that identify sections without competing with headings.

```css
.section-label {
  font-family: var(--font-body);
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--color-text-faint);
}
```

## Motion & Transitions

### Timing
- Micro-interactions (hover, focus): **150–180ms**
- State transitions (tab switch, panel open): **250–320ms**
- Page/section entrances: **400–500ms**
- Never use `linear` easing — it feels mechanical

### Entry Animation
Elements enter subtly. No dramatic fly-ins.

```css
@keyframes chibi-enter {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}
.chibi-enter {
  animation: chibi-enter 480ms var(--ease-out-expo) both;
}
```

Stagger children with `animation-delay` in increments of 60–100ms. Keep total stagger under 400ms — the page should feel unhurried, not slow.

### What NOT to Animate
- No `translateY(-4px)` bounce-up on card hover — use shadow/border shifts instead
- No spinning loaders — skeleton screens only
- No bouncing/wiggling decorative elements
- No transition on non-interactive elements (paragraphs, headings)
- No instant show/hide — minimum 150ms for any visibility change

## Layout Defaults

### Body Reset
```css
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

body {
  background: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-body);
  font-size: var(--text-base);
  line-height: 1.6;
  min-height: 100vh;
  transition: background 320ms var(--ease-out-expo),
              color 320ms var(--ease-out-expo);
}
```

### Container
```css
.container {
  max-width: var(--content-default);  /* 960px */
  margin: 0 auto;
  padding: 0 var(--space-6);
}
```

### Section Spacing
Vary padding between sections to create rhythm:
- Hero sections: `clamp(var(--space-16), 10vw, var(--space-24))` top padding
- Content sections: `var(--space-12)` to `var(--space-16)`
- Never identical padding on every section

### Alignment
- **Hero headings:** can be centered OR left-aligned (left-aligned is more Chibi)
- **Body copy:** always left-aligned
- **Section labels:** left-aligned
- **Cards in grids:** left-aligned content within cards
