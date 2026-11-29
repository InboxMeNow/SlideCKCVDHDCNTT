# LightWaveDehaze Final Presentation (`slideck`)

Editable 26-slide English Beamer deck continuing directly from the midterm presentation (`slidegk`), styled with the VNU-UET Classic Monochrome Academic theme (`beamerthemeUET.sty`) and structured with the ultra-sparse, visual-first rhythm of the reference deck (`LIGHTWAVEDEHAZE.pdf`).

## Key Files
- `slides/main.tex` — Main XeLaTeX source
- `slides/beamerthemeUET.sty` — Shared VNU-UET Monochrome Academic theme (unmodified)
- `slides/figures/` — Editable vector diagrams and charts
- `slides/assets/` — Logos, real hazy/restored & subband thumbnails, English Frequency-Swap & LFRN figures, and SOTS-ITS PSNR/SSIM/MSE training curves
- `output/pdf/lightwavedehaze-final-uet-en-with-intro.pdf` — Final presentation PDF with intro slides (33 pages)
- `output/source/lightwavedehaze-final-uet-en-latex.zip` — Self-contained Overleaf bundle (set compiler to **XeLaTeX**)

## Build Locally
```bash
cd slides
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```
