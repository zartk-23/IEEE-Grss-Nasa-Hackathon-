# Save Groundwater Level

This repository contains a responsive single-page website that visualizes taluk-level groundwater static water levels (2013–2022) for Karnataka.

Files:
- `index.html` — main website (embedded ArcGIS JS API)
- `styles.css` — styling and responsive layout
- `gw-levels-with-coordinates.csv` — dataset (must be present in repo root)
- `img/` — place your images here (filenames used in HTML):
  - underwater1.jpg
  - haha1.png
  - haha2.png
  - haha6.png

Notes:
- Replace `esriConfig.apiKey = "YOUR_ARCGIS_API_KEY_HERE";` in `index.html` with your ArcGIS API key before deploying.
- Deploy to Vercel or GitHub Pages; Vercel is recommended for direct CSV access.
