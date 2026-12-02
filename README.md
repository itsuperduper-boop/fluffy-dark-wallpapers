# Fluffy Icons DARK Wallpapers (CandyBar)

Wallpaper repo for the Fluffy Icons DARK app (CandyBar dashboard).
Same setup as the light app's `fluffy-wallpapers` repo.

## Contents
- `wallpapers.json` — the wallpaper list CandyBar loads (top-level array)
- `wallpapers/` — full wallpapers (JPG, 1440x2560)

## Setup
1. Create a public GitHub repo named `fluffy-dark-wallpapers` and push this folder's contents to it.
2. In the Android app project, open `app/src/main/res/values/dashboard_configuration.xml` and set:
   `<string name="wallpaper_json">https://raw.githubusercontent.com/itsuperduper-boop/fluffy-dark-wallpapers/refs/heads/main/wallpapers.json</string>`
3. Rebuild the app. The Wallpapers tab loads from that URL.
4. To add a wallpaper later: push the image, add one entry to `wallpapers.json` — no app update needed.

Notes: filenames are URL-safe (no spaces) so no %20 encoding is needed. thumbUrl is the same as url, matching the light app's setup.
