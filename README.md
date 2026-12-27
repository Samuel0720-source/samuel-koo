# samuel-koo.vercel.app

Personal portfolio of Samuel Koo, first-year Biomedical Engineering (Co-op) at the University of Waterloo.
Live at **https://samuel-koo.vercel.app**.

The homepage links to three projects through their results. Search all seven projects by title or technology, or use the Software, Bio or Hardware filter to show the relevant projects and résumé. The general résumé is the default. Research has a separate link in Contact.

- [Software projects](https://samuel-koo.vercel.app/?focus=sw#projects)
- [ClearCart](https://samuel-koo.vercel.app/#clearcart)
- [Software résumé](https://samuel-koo.vercel.app/Samuel_Koo_Resume_Software.pdf)

The ClearCart demo runs keyword search. Its comparison page uses saved model output. The synthetic search evaluation and A/A simulations do not measure live customer behavior. The BM25 timing in the résumés refers only to the inverted index benchmark in Samuel0720-source/clearcart#22.

The track is visible from the start. Tap an arrow key to select a section, hold to drive, then press Enter to open the highlighted section. Click any gate to jump directly. The optional 3D race loads only after a click. Fonts are served locally with the corresponding open font licenses in `fonts/`.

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
| `main.js` | The project search, role filters, track controls and video player |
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
cd resume-src && for f in *.tex; do pdflatex -halt-on-error "$f" && pdflatex -halt-on-error "$f" || exit 1; done && mv *.pdf ../
```

## Deploy

Pushing to `main` deploys to production on Vercel. Other branches get preview links.
