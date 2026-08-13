# Brand Extraction (the 60-second read)

Goal: get a usable palette + font stack from a website without a 30-minute color-picking session.

## Procedure (site URL)

1. **Fetch the homepage** (and one subpage if the homepage is a shell): `curl -sL <url>` or agent-reach `get web <url>`.
2. **Find the CSS.** Look for `<link rel="stylesheet">` and inline `<style>` blocks. Fetch the stylesheet(s).
3. **Extract the palette:**
   - Search for `:root` custom properties (`--bg`, `--text`, `--accent`, `--primary`, `--muted`, `--border`, `--surface`). Prefer these; they are the brand's own tokens.
   - If no custom properties, take the most frequent `background-color` and `color` values in the CSS, plus the first saturated color used for links/buttons/accents.
   - If needed, read computed styles from the live page (headless browser): `getComputedStyle(document.body).color/backgroundColor` plus the primary button's background.
4. **Extract fonts:** `font-family` on `body` and headings (`h1-h3`). Keep the full stack. If Google Fonts is linked, keep the family names.
5. **Derive the working tokens:**
   - `--ink` (primary text), `--muted` (secondary text), `--bg` (page bg), `--surface` (card bg), `--line` (borders), `--accent` (brand color), `--accent-ink` (text on accent).
   - Missing token derivations: muted = ink at 60-70% opacity on bg; surface = bg ±4%; line = ink at 12-15%.
6. **Propose a diff** against the current style-guide tokens and write the customized tokens into the skill's style-guide file (or the project's token file).

## Other onboarding flows
- **From a skill:** ask which installed skill; read its SKILL.md / CSS / token files; map to semantic roles.
- **From a folder:** ask for the path; glob for CSS/JSON/MD token files; map to semantic roles.
- **Pasted tokens:** accept the user's values directly.

## Rules

- Never invent a brand palette when a real source exists. Extraction is the default path.
- Keep the accent singular. Multiple accent colors: pick the primary CTA color as `--accent`; mention others as optional secondaries.
- Preserve the site's background mode: dark site → dark variants by default; light site → light.
- Timebox: one fetch pass + one computed-style pass max. If it takes longer, ship with the site's `:root` tokens or ask.

## Example output (as CSS tokens)

```css
:root {
  --ink: #111827;        /* body text */
  --muted: #6b7280;      /* secondary text */
  --bg: #ffffff;         /* page background */
  --surface: #f9fafb;    /* card background */
  --line: #e5e7eb;       /* borders */
  --accent: #2563eb;     /* primary CTA color */
  --accent-ink: #ffffff; /* text on accent */
  --font-display: 'Syne', sans-serif;
  --font-body: 'Space Grotesk', sans-serif;
}
```