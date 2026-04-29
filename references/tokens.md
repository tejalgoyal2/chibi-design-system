# Chibi Design Tokens

The complete token system. Copy these into every Chibi project.

## Font Loading

Default pairing: Cormorant Garamond (display) + Satoshi (body). Use this unless Tejal specifies otherwise.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,400;1,600&display=swap" rel="stylesheet">
<link href="https://api.fontshare.com/v2/css?f[]=satoshi@300,400,500,700&display=swap" rel="stylesheet">
```

### Alternative Pairings (only if Tejal requests a different feel)

| Scenario | Display Font | Body Font | Feel |
|---|---|---|---|
| **Default** | Cormorant Garamond (Google) | Satoshi (Fontshare) | Cinematic editorial |
| **Bolder** | Playfair Display (Google) | General Sans (Fontshare) | Bold architectural |
| **Modern warmth** | Instrument Serif (Google) | DM Sans (Google) | Clean but personal |
| **Maximum drama** | Libre Baskerville (Google) | Work Sans (Google) | High contrast |

## CSS Variables — Full Token Set

```css
:root, [data-theme="dark"] {
  /* === FONTS === */
  --font-display: 'Cormorant Garamond', 'Georgia', serif;
  --font-body:    'Satoshi', 'Inter', sans-serif;

  /* === SURFACES (warm near-black, not cold) === */
  --color-bg:               #0f0e0d;
  --color-surface:          #161514;   /* Cards, panels */
  --color-surface-2:        #1c1b1a;   /* Elevated cards, dropdowns */
  --color-surface-offset:   #222120;   /* Hover states, subtle fills */
  --color-surface-dynamic:  #2a2927;   /* Active states */
  --color-divider:          #2e2d2b;
  --color-border:           #363533;   /* Borders (default) */
  --color-border-strong:    #4a4845;   /* Emphasized borders, focus rings */

  /* === TEXT (warm off-white, not pure #fff) === */
  --color-text:             #f0ede8;   /* Primary */
  --color-text-muted:       #8a8782;   /* Secondary */
  --color-text-faint:       #4e4c49;   /* Tertiary, placeholders */
  --color-text-inverse:     #0f0e0d;   /* Text on accent/light surfaces */

  /* === ACCENT (warm cream-gold — use sparingly) === */
  --color-accent:           #e8dcc8;   /* Primary CTA surface/text tint */
  --color-accent-hover:     #f0e8d5;
  --color-accent-active:    #d4c8b0;
  --color-accent-border:    #c8bca4;

  /* === SEMANTIC === */
  --color-success:          #4a7c59;
  --color-error:            #8c3a3a;
  --color-warning:          #8c6a2a;

  /* === SHADOWS (warm-toned) === */
  --shadow-sm:  0 1px 2px rgba(15, 14, 13, 0.4);
  --shadow-md:  0 4px 16px rgba(15, 14, 13, 0.5);
  --shadow-lg:  0 16px 48px rgba(15, 14, 13, 0.6);
  --shadow-glow: 0 0 0 1px var(--color-border-strong);

  /* === TYPE SCALE (fluid) === */
  --text-xs:   clamp(0.75rem,  0.7rem  + 0.25vw, 0.875rem);
  --text-sm:   clamp(0.875rem, 0.8rem  + 0.35vw, 1rem);
  --text-base: clamp(1rem,     0.95rem + 0.25vw, 1.125rem);
  --text-lg:   clamp(1.125rem, 1rem    + 0.75vw, 1.5rem);
  --text-xl:   clamp(1.5rem,   1.2rem  + 1.25vw, 2.25rem);
  --text-2xl:  clamp(2rem,     1.2rem  + 2.5vw,  3.5rem);
  --text-3xl:  clamp(2.5rem,   1rem    + 4vw,    5rem);
  --text-hero: clamp(3rem,     0.5rem  + 7vw,    8rem);

  /* === SPACING (4px base) === */
  --space-1:  0.25rem;   /*  4px */
  --space-2:  0.5rem;    /*  8px */
  --space-3:  0.75rem;   /* 12px */
  --space-4:  1rem;      /* 16px */
  --space-5:  1.25rem;   /* 20px */
  --space-6:  1.5rem;    /* 24px */
  --space-8:  2rem;      /* 32px */
  --space-10: 2.5rem;    /* 40px */
  --space-12: 3rem;      /* 48px */
  --space-16: 4rem;      /* 64px */
  --space-20: 5rem;      /* 80px */
  --space-24: 6rem;      /* 96px */
  --space-32: 8rem;      /* 128px */

  /* === LAYOUT === */
  --content-narrow:  640px;
  --content-default: 960px;
  --content-wide:    1200px;

  /* === BORDER RADIUS === */
  --radius-sm:   0.375rem;  /*  6px — inputs, badges */
  --radius-md:   0.625rem;  /* 10px — cards, panels */
  --radius-lg:   1rem;      /* 16px — modals, large cards */
  --radius-xl:   1.5rem;    /* 24px — hero containers */
  --radius-full: 9999px;    /* pills, avatars */

  /* === EASING === */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out:   cubic-bezier(0.4, 0, 0.2, 1);
  --ease-spring:   cubic-bezier(0.34, 1.56, 0.64, 1); /* Use rarely */
}

[data-theme="light"] {
  --color-bg:               #f5f2ec;
  --color-surface:          #faf8f4;
  --color-surface-2:        #ffffff;
  --color-surface-offset:   #ede9e2;
  --color-surface-dynamic:  #e4dfd6;
  --color-divider:          #d8d3ca;
  --color-border:           #cdc8be;
  --color-border-strong:    #b8b3a8;
  --color-text:             #1a1917;
  --color-text-muted:       #6b6863;
  --color-text-faint:       #a8a49e;
  --color-text-inverse:     #f5f2ec;
  --color-accent:           #1a1917;
  --color-accent-hover:     #2e2d2b;
  --color-accent-active:    #0f0e0d;
  --color-accent-border:    #1a1917;
  --shadow-sm:  0 1px 2px rgba(26, 25, 23, 0.06);
  --shadow-md:  0 4px 16px rgba(26, 25, 23, 0.08);
  --shadow-lg:  0 16px 48px rgba(26, 25, 23, 0.12);
  --shadow-glow: 0 0 0 1px var(--color-border-strong);
}
```

## Type Usage Rules

- **Display font** (`--font-display`) — headings at `--text-xl` and above ONLY. Never for body text, buttons, or UI chrome.
- **Body font** (`--font-body`) — all body text, UI labels, buttons, nav links.
- **Italic display** — use once per page max. One word or phrase in italic within a heading creates the "Unseen Studio" contrast moment.
- **Section labels** — `letter-spacing: 0.12em; text-transform: uppercase; font-family: var(--font-body); font-size: var(--text-xs);` for metadata and section markers.
- **Max 4 type style combinations per page** (size + weight + style). More creates chaos.
- **Never** use display font below `--text-xl` (~24px).
- **Never** use all-caps on display font — it kills the thick-thin stroke contrast that makes it beautiful.

## Dark/Light Toggle (Always Include)

```html
<button class="theme-toggle" onclick="toggleTheme()" aria-label="Toggle theme">
  <span id="theme-icon">☀</span>
</button>

<script>
function toggleTheme() {
  const html = document.documentElement;
  const icon = document.getElementById('theme-icon');
  if (html.getAttribute('data-theme') === 'dark') {
    html.setAttribute('data-theme', 'light');
    icon.textContent = '☾';
  } else {
    html.setAttribute('data-theme', 'dark');
    icon.textContent = '☀';
  }
}
</script>
```

Toggle styling:
```css
.theme-toggle {
  position: fixed;
  top: var(--space-6);
  right: var(--space-6);
  z-index: 100;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-full);
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 1.1rem;
  color: var(--color-text-muted);
  transition: border-color 180ms var(--ease-out-expo),
              box-shadow 180ms var(--ease-out-expo);
}
.theme-toggle:hover {
  border-color: var(--color-border-strong);
  box-shadow: var(--shadow-glow);
}
```
