# Grimes Tree & Land Services

Website for Grimes Tree & Land Services, a tree removal and land clearing crew in Lufkin, Texas.

## What's here

- `index.html`: the whole site in one file (styles and scripts included)
- `images/`: photos used by the site

Libraries (GSAP, Lenis, Three.js) and the Bricolage Grotesque font load from public CDNs, so there is no build step.

## Run it locally

Open the folder with any static file server, for example:

```
python3 -m http.server
```

then visit http://localhost:8000. Opening `index.html` directly from disk also works in most browsers, but the 3D tour needs a server to load its textures.

## Publish

Any static host works: GitHub Pages (Settings, Pages, deploy from the `main` branch), Netlify or Vercel.

## Before launch

- Replace the Facebook and Instagram `#` links in `index.html`
- Photos are AI-generated placeholders; swap in real job photos with the same file names in `images/`
