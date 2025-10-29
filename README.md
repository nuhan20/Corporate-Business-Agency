Project review & lightweight improvements

What I changed
- Added CSS custom properties in `css/style.css` to centralize the theme color:
  - `--primary: #005b96`
  - `--primary-rgb: 0, 91, 150`
  - helper variables for rgba overlays
- Confirmed the navbar bottom border is now `#005b96` and JS donut color in `js/circular.js` uses `'#005b96'`.

Why this helps
- Using `--primary` makes future color updates trivial (change once, affect entire stylesheet).
- `--primary-rgb` helps produce rgba(...) overlays consistently.

Suggested next steps (optional)
1. Replace the existing `#005b96` occurrences in `css/style.css` with `var(--primary)` to complete the centralization.
   - This is low-risk but touches many lines; I can do it on request.
2. Make JavaScript read the CSS variable so dynamic components (donut charts) use the same canonical color.
   - Simple approach: compute `getComputedStyle(document.documentElement).getPropertyValue('--primary')` and pass it to chart init.
3. Optimize images (compress / create responsive sizes) and serve minified CSS/JS in production.
4. Add a small build step (npm + simple scripts) if you want to support theming or pre-processing in future.

How to preview locally
- Open `index.html` or `index-2.html` in a browser (no server required for static preview).

If you'd like, I can:
- Replace all `#005b96` occurrences with `var(--primary)` now.
- Update `js/circular.js` to read the CSS variable.
- Add a small script to serve the folder locally (e.g., `npx http-server`), and open a preview.

Tell me which of the optional steps you'd like me to take next.
