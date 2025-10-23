
# ds_king_kumar

This repository contains the assignment submission for **Junior Data Scientist – Trader Behavior Insights**.

## Structure (required)
- `notebook_1.ipynb` — Main Colab-ready notebook with EDA, preprocessing, analysis, visualizations, and a baseline model.
- `notebook_2.ipynb` — Optional additional notebook.
- `csv_files/` — Processed CSV outputs (to be generated when notebook runs).
- `outputs/` — Visual outputs (plots) saved by the notebook.
- `ds_report.pdf` — Short PDF report summarizing findings.
- `README.md` — This file.

## How to run
1. Open `notebook_1.ipynb` in Google Colab.
2. Run cells top-to-bottom. The notebook will attempt to download the datasets using `gdown`.
   - If download fails due to Drive permissions, manually upload the files into `csv_files/` in the Colab environment.
3. After successful run, check `csv_files/` and `outputs/` for saved CSVs and plots.

## Notes
- Candidate name used: king_kumar
- Make sure to set Colab runtime to Python 3 and enable GPU only if running heavy models (not required for this notebook).
