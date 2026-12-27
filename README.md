# samuel-koo.vercel.app

Personal portfolio of Samuel Koo, first-year Biomedical Engineering (Co-op) at the University of Waterloo.
Live at **https://samuel-koo.vercel.app**.

The page follows the same order, titles and numbers as the résumé.

| Project | Live | Code |
|---|---|---|
| ClearCart: Hybrid Product Search Engine | [demo](https://clearcart-beta.vercel.app) | not public yet |
| ResiliGuard: Self-Healing Server Platform (team of 3) | [demo](https://andrewoh077.github.io/Software-project/) | [repo](https://github.com/AndrewOh077/Software-project) |
| Camera-Based Hand Symptom Checker | [demo](https://finger-color.vercel.app) | [repo](https://github.com/Samuel0720-source/finger-color) |
| NEPHRON: Digital Twin for a Farm Drainage Filter (team of 2) | [video](https://samuel-koo.vercel.app/images/nephron-twin.mp4) | [repo](https://github.com/Samuel0720-source/Nephron) |
| Low-Cost 3D-Printed Grip Dynamometer (team of 2) | [demo](https://gripcheck.vercel.app) | [repo](https://github.com/nxtkim-1/hand-dynamometer) |
| Duri: Real-Time App for Two | [demo](https://duri-chrome-starter.vercel.app) | [repo](https://github.com/Samuel0720-source/duri-chrome-starter) |
| Biotron: Cycloidal Knee Drive Parts | | CAD not public |

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole page |
| `styles.css`, `tokens.css`, `base.css` | Styles; colours, type and spacing live in `tokens.css` |
| `main.js` | The 2D track map, the field switcher (it also swaps the résumé link) and the NEPHRON loop |
| `src/race3d.js` | Source of the 3D race (three.js) |
| `race3d.js` | The built 3D race, loaded only when a visitor presses "Play the 3D race" |
| `resume-src/` | LaTeX source of the five résumé PDFs (general, software, hardware, biotech, research) |
| `images/`, `reports/` | Screenshots, the share image and project reports |

## Run locally

It is a static site, so any local server works:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Rebuild the 3D race after editing `src/race3d.js`

```bash
npm install --no-save three esbuild
npx esbuild src/race3d.js --bundle --minify --format=esm --outfile=race3d.js
```

## Rebuild the résumé

```bash
cd resume-src && for f in *.tex; do pdflatex "$f"; done && mv *.pdf ../
```

## Deploy

Pushing to `main` deploys to production on Vercel. Other branches get preview links.
