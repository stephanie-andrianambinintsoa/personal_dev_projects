# Autunno cardigan calculator

## What changed

- Swatch is **18 stitches × 10 rows** (not 15 rows).
- Designer's example swatch dimensions are **10 cm × 8.5 cm**.
- All row counts use the user's blocked swatch directly: `rows/cm = 10 / swatch_height`.
- Removed finished-panel calibration (`panel_rows`, `panel_height`) and any stretch factor.
- Both body and sleeve rows round to the nearest multiple of five, as in the original logic.
- Designer example: back **90 + 2 chains, 45 rows**; front **42 + 2 chains, 45 rows**; sleeve **72 + 2 chains, 60 rows**. This does **not** force the previous 50 body rows.

## Test

Run `python -m unittest -v` in this folder, then `python -m http.server 8000` and visit `http://localhost:8000/`.

## Important branding paths

The original relative paths were preserved:
- `../../images/branding/logo.jpeg`
- `../../images/branding/items_photos/autunno_cardigan.jpeg`
- `../../images/branding/logo_rose.png`

They will work only if your website is deployed within the same directory structure. These images were **not supplied**, so they are not included in this ZIP. Copy them into the appropriate folders or change the paths to match your repository.

## Publish

Replace the corresponding `index.html`, `app.js`, `calculator.py`, and `style.css` files in your existing repository. Commit to the GitHub Pages publishing branch. Keep the branding image paths valid.
