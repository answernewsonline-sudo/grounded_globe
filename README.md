# grounded_globe

Answer News Industrial landing page: magazine covers in scrolling rows that gather into a 3D globe over a floor grid, with a light-grey 3D city behind it.

Static site, no build step. Three.js r168 is vendored in `vendor/`.

## Run locally

ES modules do not load from `file://`, so serve the folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/

## Files

- `index.html` — page, styles and scripts
- `covers/` — 30 cover images (WebP)
- `img/` — logo and icons
- `vendor/three.module.js` — Three.js r168

The "Enter site" button links to `/index.html`; point it at the main site when deploying.
