---
name: ood-bench-branding
description: "OOD-Bench brand guidelines — colors, typography, logos, icons, and assets. Only use when explicitly asked to apply OOD-Bench branding."
---

# OOD-BENCH BRANDING SKILL

Only use this skill when explicitly asked to apply OOD-Bench branding. Follow all rules below exactly.

---

## Brand Philosophy

OOD-Bench is a model-robustness evaluation harness. The visual identity is themed on the Ood from Doctor Who: calm telepathic beings with tentacled faces, black eyes, and a handheld translator sphere that makes the external mind visible. Aesthetic: clinical, eerie, methodical. A lab notebook crossed with séance documentation. The brand is observational, not alarmist. Failure is rendered in calm geometry, not horror. Light bone surfaces, ink type, restrained accent. Red appears only when something has actually gone wrong.

---

## Color Palette

```css
:root {
  --ood-void:        #0B0D10;  /* Headers, footer, inverted UI surfaces */
  --ood-bone:        #ECE7DD;  /* Primary background */
  --ood-paper:       #F6F3EC;  /* Cards, secondary surfaces */
  --ood-ink:         #14171C;  /* Primary text (never pure black) */
  --ood-mute:        #9A958C;  /* Secondary text, captions */
  --ood-line:        #D6D0C4;  /* Borders, dividers */
  --ood-signal:      #4FB3A9;  /* Stable / pass / accent / primary action */
  --ood-signal-soft: #C7E5E1;  /* Signal background tint */
  --ood-corrupt:     #C8333A;  /* Failure states ONLY */
  --ood-corrupt-soft:#F1D4D6;  /* Corrupt background tint */
}
```

Red discipline: `--ood-corrupt` only appears for genuine failure states (failed runs, hallucinated/echoed/garbage flags, destructive actions). Never decorative.

---

## Typography

- **Display / Headlines:** Fraunces — soft serif with optical-size variation, distinctive italic. Use weights 300, 400, 500. Lean on the italic for accent words.
- **Body / UI / Data:** JetBrains Mono — establishes the lab-instrument tone. Use 400 for body, 500 for emphasis, 600 for buttons.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,400;9..144,500;9..144,600;9..144,700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```

```css
:root {
  --ood-font-display: 'Fraunces', Georgia, serif;
  --ood-font-mono:    'JetBrains Mono', ui-monospace, Menlo, monospace;
}
```

Headline pattern: large Fraunces, mostly weight 300-400, with one italicized accent word in `--ood-signal`.

---

## Logo & Icon Assets

### Logo Mark

Use the generated Ood creature mark as the primary logo. It must read as an Ood first: pale bald head, black eyes, facial tentacles, and a translator sphere/cord cue. The older abstract orb mark can remain as a secondary motif, but it should not be the favicon, header logo, or primary lockup.

| Use Case | Path | Notes |
|---|---|---|
| Primary creature mark | `assets/generated/ood-mark.png` | Square PNG, best cropped circular for app/header/favicon use |
| Hero / editorial media | `assets/generated/ood-hero.png` | Ood-like alien researcher, use with dark overlay and left text space |
| Subtle signal texture | `assets/generated/ood-texture.png` | Use as a paper/lab background under translucent bone overlays |

Wordmark: lowercase `ood-bench` in Fraunces 400, letter-spacing -0.02em. The hyphen reads as "ood" + "bench". Do not capitalize. Do not use period substitutions inside the wordmark.

### Icon Set

| Icon | URL | Background | Works On | Use |
|---|---|---|---|---|
| Orb | https://v3b.fal.media/files/b/0a9909e5/QIcZlta6gA5hUF4TPoF0T_image.svg | Transparent | Light + Dark | Run / mark / brand glyph |
| Wave-Stable | https://v3b.fal.media/files/b/0a9909e5/uA1ejvLUQh7gpOWLNfvhe_image.svg | Transparent | Light + Dark | Coherent response indicator |
| Wave-Break | https://v3b.fal.media/files/b/0a9909e6/HDqvurSIhELmFVJt9xwa7_image.svg | Transparent | Light + Dark | OOD response indicator |
| Iris | https://v3b.fal.media/files/b/0a9909e6/Z-Vr5y3OW4yTvuY90iGw-_image.svg | Transparent | Light + Dark | Corrupted state, eye-of-the-Ood |
| Fork | https://v3b.fal.media/files/b/0a9909e7/iyw3YcbahHhATBx04mSmP_image.svg | Transparent | Light + Dark | Calibration, settings |
| Branch | https://v3b.fal.media/files/b/0a9909e7/HbqSsdGTcb4F7qQ24CR2e_image.svg | Transparent | Light + Dark | Drift / divergence / decision tree |

All icons are SVG, monochromatic ink. Tint to other palette colors via CSS filter or by editing the `fill` attribute directly.

### Brand Reference Sheet

| Asset | URL |
|---|---|
| Brand reference sheet (2K) | https://v3b.fal.media/files/b/0a9909cc/wNLS_rch6YdroiytuOQfY_XPUU68JT.png |

---

## Layout Patterns

### Hero

Void background. Massive Fraunces headline with one italic accent word in signal teal. Tagline below in italic Fraunces, smaller, paler. Optional decorative orb-mark floating to the right at large scale and reduced opacity. No buttons in hero unless explicitly needed; the hero exists to set tone.

### Content Sections

Alternate `--ood-bone` and `--ood-paper` for surface variation. Each section opens with an eyebrow (mono uppercase, mute) above an h2 (Fraunces, weight 400). Section number on the right in mono, mute. Single horizontal line below the head as divider.

### Data Display

Tables and matrices use `--ood-paper` for header cells, white for data cells, `--ood-line` for borders. Score values use Fraunces, weights 500–600, sized larger than surrounding type. Color the cell background by score band — never the text alone.

### Footer

Void background. Wordmark at extreme display size (~96px) on the left, meta block on the right (mono, mute). Single italic accent word in signal teal. Minimal — no link grid.

### Buttons

```css
.btn {
  font-family: var(--ood-font-mono);
  font-size: 13px;
  font-weight: 500;
  padding: 10px 20px;
  border: 1px solid var(--ood-ink);
  background: var(--ood-ink);
  color: var(--ood-bone);
  border-radius: 3px;
  cursor: pointer;
}
.btn-secondary {
  background: transparent;
  color: var(--ood-ink);
}
.btn-signal {
  background: var(--ood-signal);
  border-color: var(--ood-signal);
  color: var(--ood-void);
}
.btn-corrupt {
  background: var(--ood-corrupt);
  border-color: var(--ood-corrupt);
  color: #fff;
}
```

### Tags / Badges

```css
.tag {
  font-family: var(--ood-font-mono);
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 3px 9px;
  border-radius: 99px;
}
.tag.signal  { background: var(--ood-signal-soft); color: #1F5E58; }
.tag.corrupt { background: var(--ood-corrupt-soft); color: var(--ood-corrupt); }
.tag.mute    { background: var(--ood-bone); color: var(--ood-mute); border: 1px solid var(--ood-line); }
```

---

## Generating Further Assets

When new assets are needed beyond what's in this skill, use the `imagegen` skill and built-in image generation / Images 2.0 with these prompts as a starting point:

- **On-brand image generation**: "OOD-Bench style: clinical, eerie, methodical aesthetic. Bone background #ECE7DD with ink type #14171C. Sparse compositions. Mono geometry with restrained teal #4FB3A9 accent. Lab notebook crossed with séance documentation. [Specific scene or element needed.]"
- **Icon generation**: "Flat monochromatic vector icon in deep near-black #14171C on transparent background. Simple geometric shapes. Style consistent with the OOD-Bench reference sheet." Pass the brand reference sheet as a reference image.
- **Reference image for ref-based generation**: `assets/generated/ood-mark.png` and `assets/generated/ood-hero.png`

---

## Do Not

- No purple gradients, neon glows, or "AI slop" styling
- No Inter, Roboto, Space Grotesk, or any default-looking sans
- No Playfair Display or Syne — both overused in AI products
- No pure black `#000000` — always use `--ood-ink` `#14171C`
- No drop shadows or 3D effects on icons or marks
- Do not use the abstract orb as the primary logo; it does not read as the Ood by itself
- No emoji in UI
- Never use `--ood-corrupt` red as decoration — it indicates an actual failure state
- Never capitalize the wordmark; "ood-bench" is always lowercase
- No editorial pull-quote layouts or sparse-as-design whitespace gimmicks
- No light/dark theme toggle — the brand is light-mode by intent, with void-surface inversions used purposefully (header, footer, code blocks)
