# CSE 763 (Advanced Bioinformatics) — Quiz 4

## PCA-Based Gene Selection (GSE6613)

This repository contains a comprehensive **PCA-based gene selection** workflow implemented in the notebook:

- `quiz4_1000055820.ipynb`

The analysis:
- Downloads and parses **GSE6613** from NCBI GEO (whole-blood expression data)
- Builds an expression matrix, standardizes features, and runs PCA (retaining **95%** variance)
- Computes variance diagnostics and explores phenotype trends in PC space
- Ranks genes using **variance-weighted absolute PCA loadings** (top 5 PCs vs top 10 PCs)

> Note: The notebook uses probe-level columns from GEO and refers to them as “genes” in places (matching the assignment’s phrasing). If you want true gene symbols, you’d typically map probes → genes using the platform annotation.

---

## Run on Google Colab

### Option A — Open directly from GitHub (recommended)

1. Push this repository to GitHub.
2. In your browser, open:

   `https://colab.research.google.com/github/<YOUR_GITHUB_USERNAME>/<YOUR_REPO_NAME>/blob/main/quiz4_1000055820.ipynb`

3. In Colab: **Runtime → Run all**.

You can also add this badge to your GitHub repo page once you know the final URL (edit `<...>`):

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<YOUR_GITHUB_USERNAME>/<YOUR_REPO_NAME>/blob/main/quiz4_1000055820.ipynb)

### Option B — Upload the notebook to Colab

1. Go to https://colab.research.google.com
2. **File → Upload notebook**
3. Select `quiz4_1000055820.ipynb`
4. **Runtime → Run all**

---

## Dependencies

The notebook installs/imports:
- `GEOparse`
- `pandas`, `numpy`
- `matplotlib`
- `scikit-learn`

In Colab, the first code cell already runs:

- `%pip install GEOparse pandas --quiet`

If you ever need to install everything explicitly in Colab, you can run:

- `%pip install GEOparse pandas numpy matplotlib scikit-learn --quiet`

---

## Notes / Troubleshooting

- **Internet required**: The notebook downloads data from NCBI GEO.
- **If GEO download fails**: Re-run the download cell; transient GEO/network failures can happen.
- **Reproducibility**: PCA is run with `random_state=42`.

---

## License

MIT License — see `LICENSE`.
