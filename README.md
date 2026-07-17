# Color Pop Studio

A single-file, imaginary creative-studio landing page built to feel lively, sunny, and fun. It combines glowing gradients, soft glass panels, and playful accents into one cheerful hero experience.

## Preview

Open `index.html` directly in any modern browser — no build step, no dependencies.

## Features

- **Soft glass cards** — Transparent, blurred panels give the layout a light, polished stage for the color palette.
- **Gradient accents** — Buttons, text, and swatches all use lively multi-color blends for a bright, welcoming energy.
- **Animated color blobs** — Softly floating blurred shapes in the background add subtle motion.
- **Color swatch poster** — A "Sunset Mix" panel showcasing four signature shades: Pink Glow, Sky Splash, Golden Pop, and Midnight Frame.
- **Responsive layout** — The hero and feature grids collapse gracefully to a single column on smaller screens.

## Structure

```
index.html   # Everything (HTML, CSS, no external JS) in one file
```

### Sections

| Section        | Description                                                        |
|----------------|---------------------------------------------------------------------|
| Hero           | Headline, intro copy, call-to-action buttons, and quick stats       |
| Poster         | Color swatch showcase card ("Sunset Mix")                           |
| Features       | Three-column highlights of the design's key visual techniques       |
| Footer note    | Simple closing line                                                 |

## Tech

- Pure HTML + CSS (no frameworks, no build tools)
- CSS custom properties (`:root` variables) for the color palette
- CSS Grid and Flexbox for layout
- `backdrop-filter` for the glassmorphism effect
- CSS keyframe animation for the floating background blobs
- Responsive breakpoints at `900px` and `600px`

## Customizing

All core colors live in the `:root` block at the top of the `<style>` tag:

```css
--pink: #ff5fa2;
--orange: #ffb347;
--yellow: #ffe66d;
--teal: #5fe3c2;
--blue: #6ea8ff;
```

Change these values to re-theme the entire page — gradients, swatches, and accents all reference these variables.

## License

Free to use and modify for personal or learning purposes.
