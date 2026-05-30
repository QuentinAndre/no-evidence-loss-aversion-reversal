# Agent & LLM Guide

This repository holds the data and analysis code for a published research paper.
If you are an AI agent or LLM working in this repo, start here.

## What this is

- **Paper:** No Evidence for Loss Aversion Disappearance and Reversal in Walasek and Stewart (2015)
- **Authors:** Quentin André, Bart de Langhe
- **Published in:** Journal of Experimental Psychology: General (2020)
- **DOI:** https://doi.org/10.1037/xge0001052
- **Paper page:** https://quentinandre.net/publications/reanalysis-ws/
- **OSF:** https://osf.io/67ng8/
- **Citation:** see `CITATION.cff` — cite the **article**, not the repository.

## Layout

`README.md` is the authoritative description of the contents. In brief:
`Analysis.ipynb` is the main reanalysis; `Response to WMS.ipynb` holds the
supplementary analyses from the response to Walasek, Mullett & Stewart;
`Original Data/` holds the reanalyzed data; `Figures/` and `Buffer/` hold the
figures and cached intermediate computations (both with `.html` exports).

## Reproducing the analysis

Python (Jupyter). `conda env create --file environment.yml`, activate it, then
run `Analysis.ipynb`. See `README.md` for details.

## Conventions & gotchas for agents

- **Office/PDF files:** `.docx` and `.pdf` are binary — do not read them
  directly. Convert first (e.g., `pandoc file.docx -t markdown`, or a
  PDF-to-markdown tool) and read the output.
- **This is a reanalysis:** no new participants were collected. `Original Data/`
  is the publicly available data of Walasek & Stewart (2015) — not the authors'
  own data. See the License section before reusing it.
- **Caching:** `Buffer/` holds intermediate computations that the notebooks
  regenerate if absent.

## License

- Original **code** by the authors: MIT (see `LICENSE`).
- Original **text and figures**: CC-BY-4.0 (see `LICENSE-CC-BY-4.0.txt`).
- The **Walasek & Stewart (2015)** data in `Original Data/` remains under its
  original license and terms.
