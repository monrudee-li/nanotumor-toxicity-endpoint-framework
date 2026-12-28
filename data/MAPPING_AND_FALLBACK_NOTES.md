# Cell-line → CT mapping and fallback logic

Model B transfers the delivery model to the transcriptomics records by supplying the
`CT` (**cancer type**) feature from the literature `Cell line` field. The mapping and the
fallback rules used are documented here so the transfer is fully reproducible.
(`cellline_to_CT_mapping.csv` in this folder is the lookup table, i.e. Table S3.)

## Transfer representation (consistent transfer)
Model B was trained on `log(HD)` (natural log of hydrodynamic diameter) and on the nanotumor
zeta potential, which is recorded as a **magnitude** (non-negative). The transcriptomics
sources instead report **core (primary) particle size** and a **signed** zeta potential. To
apply Model B in the representation it was trained on, at transfer each record's inputs are
converted:

- `HD`  ← `np.log(core size)`   (core size used in place of hydrodynamic diameter)
- `Zeta` ← `np.abs(signed zeta)`  (magnitude of the signed zeta potential)
- `Shape`, `CT` ← categorical, as mapped below.

This "consistent transfer" reproduces the published Table 2 (Model B test R² = 0.412).

## Step 1 — direct lookup
Each record's `Cell line` string is matched against the `CellLine identifier` column of
`cellline_to_CT_mapping.csv` to obtain the `Assigned CT` (a solid-tumour category:
Breast, Colon, Lung, Skin, Liver, Kidney, Prostate, Brain, Ovary, Pancreas, …).
Matching is **case-insensitive** and **whitespace-stripped**, and common alternate
spellings are included as separate rows (e.g. `MCF7` / `MCF-7`, `HT29` / `HT-29`,
`NCI-H1299` / `H1299`).

## Step 2 — fallback CT
If a `Cell line` string has no entry in the table, the record is assigned
`FALLBACK_CT = "Breast"` — the most frequent CT in the nanotumor delivery database.
After the applicability-domain exclusions below, this fallback applies to
**135 of 1,062 record–endpoint observations (12.7%)**; the CT-imputation sensitivity
analysis (Table S11) shows the robust associations do not depend on it.

## Case normalisation
The source Table S3 contains a few CT labels that differ only in case
(e.g. `Breast`/`breast`, `Prostate`/`prostate`, `Skin`/`skin`, `Brain`/`brain`).
These were learned by the encoder as distinct classes in the original run; the
CT-encoding sensitivity analysis (Table S12, produced by notebook `02`) consolidates them
and confirms the robust results are unchanged.

## Material-class fallback (unknown CT)
If a mapped CT is not present in Model B's fitted CT encoder (encoded as `CT = -1`),
`DEmax_pred` for that record is taken from the **material-class mean** DEmax
(`MaterialClass → DEmax_mean`) instead of the Model B prediction. In the deposited data this
branch is never exercised (every mapped CT, including the Breast fallback, is present in the
encoder).

## Excluded lineages (Table S4)
To keep the transcriptomics cell contexts within the solid-tumour training domain of the
delivery model, the following non-solid-tumour lineages are **excluded** before transfer
(**1,134 record–endpoint observations total; 126 unique conditions × 9 endpoints**):

| CellLine | Lineage | Cell type | Records |
|---|---|---|---|
| JURKAT-T | Blood / Immune | T-lymphocyte | 369 |
| HMDM | Blood / Immune | Macrophage | 360 |
| MDDC | Blood / Immune | Monocyte-derived dendritic cell | 324 |
| THP-1 | Blood / Immune | Monocyte | 54 |
| VSMC | Vascular | Smooth muscle | 27 |

This leaves **119 unique conditions / 1,071 record–endpoint observations** (118 labelled per
endpoint). The same single rule — no corresponding solid-tumour CT — would also exclude any
other blood/immune/vascular/endothelial line (e.g. HUVEC, HMEC, K562, U937, RAW264.7, PBMC,
HL-60), but no such line other than those listed occurs in the corpus.

**Endothelial representation** is limited to a single tumour-derived hybrid line,
**EA.hy926** (HUVEC × A549 lung-carcinoma hybrid), which carries a lung-tumour lineage, is
mapped to Lung, and contributes none of the angiogenesis-triggered records. Tissue-mappable
non-tumour lines with a solid-tumour tissue of origin (e.g. BEAS-2B, WI-38 → Lung; HaCaT →
Skin; HEK293/293T → Kidney; HMEC 184 → Breast) are retained and mapped by tissue; an
inclusion-rule sensitivity analysis excluding them (Table S13) confirms the robust
associations hold.

These exclusions are why the framework's scope is delivery-informed screening within
characterised solid-tumour cell contexts and is not extended to endothelial, immune,
dendritic or phagocytic lineages.
