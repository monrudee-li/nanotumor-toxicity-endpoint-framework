# Bridging nanotumor pharmacokinetics and transcriptomic toxicity responses — code and data

This repository contains the datasets and analysis code for the two-stage machine-learning
framework described in the manuscript *"Bridging Nanotumor Pharmacokinetics and
Transcriptomic Toxicity Responses via Predicted Tumor Delivery Efficiency: A Machine
Learning Framework for Nanosafety Endpoint Classification"* (NanoImpact,
IMPACT-D-26-00517).

All modelling uses a fixed random seed (`SEED = 42`).

> **This revision.** The applicability-domain filter now also excludes monocyte-derived
> dendritic cells (**MDDC**), completing the blood/immune lineage exclusion. The analytical
> transcriptomics set is **119 conditions / 1,071 record–endpoint observations** (118 per
> endpoint). Model B is applied with the **consistent transfer** (natural-log of the
> transcriptomics core size in place of hydrodynamic diameter, and the **magnitude** of the
> signed zeta potential), matching the representation Model B was trained on. See
> `data/MAPPING_AND_FALLBACK_NOTES.md` and the manuscript for details.

## What the framework does
- **Stage 1 — delivery model.** A bagged gradient-boosted tree ensemble (XGBoost in a
  10-estimator `BaggingRegressor`) predicts tumour **delivery efficiency (DEmax)** from
  nanoparticle physicochemical and tumour descriptors. Model A uses 10 features; Model B is
  a transferable 4-feature variant (`HD, Zeta, Shape, CT`). *(Trained on the nanotumor
  delivery database, n = 288; unaffected by the transcriptomics exclusions.)*
- **Stage 2 — endpoint classification.** Predicted delivery efficiency is transferred to a
  curated transcriptomics dataset (consistent transfer) and used, with physicochemical
  descriptors, to screen nine binary toxicity endpoints. Associations are tested with
  two-sided Mann–Whitney tests (rank-biserial effect sizes), Benjamini–Hochberg (and
  Bonferroni) multiplicity correction, a pooled GEE interaction test, a DEmax_pred ablation,
  group-aware cross-validation, and CT-imputation / inclusion-rule / CT-encoding sensitivity
  analyses. After correction, **three** endpoints are significant: adhesion/ECM,
  angiogenesis and inflammation/immune (adhesion/ECM and inflammation robust across all
  sensitivity checks; angiogenesis exploratory). Metal-ion is non-significant after
  correction.

## Repository layout
```
.
├── README.md
├── requirements.txt
├── LICENSE
├── code/
│   ├── 01_delivery_model_comparison_and_selection.ipynb
│   └── 02_endpoint_classification_and_statistics.ipynb
├── data/
│   ├── AI_nano.xlsx                              # Stage-1 delivery dataset
│   ├── Literature_transcriptomics_review.xlsx   # Stage-2 endpoint dataset (245 conditions × 9)
│   ├── cellline_to_CT_mapping.csv               # Table S3 lookup
│   ├── MAPPING_AND_FALLBACK_NOTES.md            # mapping + fallback + exclusions (incl. MDDC)
│   └── DATA_DICTIONARY.md
└── models/                                       # produced by notebook 02 (see below)
    ├── model_Demax_full.joblib
    ├── model_Demax_full_gridsearch.joblib
    ├── scaler_X_full.joblib
    ├── scaler_Y_full.joblib
    ├── model_Demax_B.joblib
    ├── scaler_X_B.joblib
    └── scaler_Y_B.joblib
```

## How to run (Google Colab)
Both notebooks are written to run top-to-bottom on **Google Colab** (Python 3.10+). Each
notebook begins with a markdown **output map** listing which cells produce which manuscript
table/figure.

1. Upload the `data/` files to your Google Drive (default path used by the notebooks:
   `/content/drive/MyDrive/datasets/`), or edit the path cell at the top of each notebook to
   point at the folder holding `AI_nano.xlsx` and `Literature_transcriptomics_review.xlsx`.
2. Install dependencies if running outside Colab: `pip install -r requirements.txt`.
   For an exact reproduction, pin the versions from the environment that produced the results
   (`pip freeze`).
3. Run the notebooks (the two are independent; this is the logical reading order):
   - **`code/01_…`** — five-model comparison across the pharmacokinetic targets
     (manuscript **Table S2**), hyperparameter tuning, the dose-independence check, and the
     leakage-free / group-aware cross-validation re-run (**Table S17**). *All results here are
     delivery-model only and do not change under the transcriptomics exclusions.*
   - **`code/02_…`** — the full endpoint pipeline (MDDC-excluded): trains and **saves** the
     delivery models, applies the cell-line → CT mapping, generates `DEmax_pred` via the
     consistent transfer, runs the ΔDEmax screen and multiplicity correction (**Table 2 /
     Table S6**), the classifier tables (**S9**), group-aware CV (**S10**), the sensitivity
     analyses (**S11, S12, S13**), the DEmax_pred ablation (**S14**), the pooled GEE
     (**S16**), and the validation tables (**S17, S18**), plus **Figures 6–7**.

## Regenerating the trained model artifacts (`models/`)
**The `.joblib` files are produced by running `code/02_…` in Colab — they are not stored by
hand** (the `models/` folder ships with a placeholder only).

To generate them:
1. Open `02_endpoint_classification_and_statistics.ipynb` in Google Colab.
2. Set the data path (see "How to run") and choose **Runtime → Run all**.
3. The `joblib.dump(...)` cells write the seven artifacts
   (`model_Demax_full`, `model_Demax_full_gridsearch`, `scaler_X_full`, `scaler_Y_full`,
   `model_Demax_B`, `scaler_X_B`, `scaler_Y_B`) to the working directory. Download them into
   `models/` before uploading the archive, or leave the placeholder and let users regenerate
   them.

The scalers (`scaler_X_*`, `scaler_Y_*`) are **required** — the models predict on
standardised inputs and are unusable without them. The nine endpoint classifiers are
retrained in-notebook under `SEED = 42` rather than saved.

## Data provenance
`AI_nano.xlsx` is curated/derived from the published nanoparticle tumour-delivery studies of
Lin et al. 2022 (*Int. J. Nanomedicine* 17:1365–1379) and Cheng et al. 2020 (*ACS Nano*
14:3075–3095), building on the Nano-Tumor Database lineage (Wilhelm et al. 2016; Cheng et al.
2020). See `data/DATA_DICTIONARY.md` for column definitions and
`data/MAPPING_AND_FALLBACK_NOTES.md` for the cell-line → CT mapping, the fallback rule, and
the applicability-domain exclusions (including MDDC).

## Citation
If you use this material, please cite the manuscript and this archive (Zenodo DOI added on
release).
