---
name: build-design
description: Interactively build the metadata, design matrix, and contrast matrix for a DEA workflow. Run after load-peptide-quant-data and before any DEA step.
---

Interactively walk the user through their experimental structure and produce the `meta`, `design`, and `contrast.matrix` objects required by DEA workflows.

## Prerequisites

`dat` must exist in the R session. If it does not, tell the user to run `load-peptide-quant-data` first and stop.

## Steps

### 1. Parse sample names

Call `r.execute` with `code: "colnames(dat$E)"` to retrieve the run/sample identifiers.
Present them to the user for review.

### 2. Elicit condition assignments

Ask the user which samples belong to which condition.
Accept either:
- A direct mapping described in the chat (e.g. "samples 1-5 are CTRL, samples 6-10 are ALS")
- A metadata CSV/TSV file path — if provided, load it with `read.csv` / `read.delim` and extract the `Condition` column

Once you have the mapping, construct `meta` as a data frame with at minimum:
- `Run`: colnames of `dat$E` (in order)
- `Condition`: condition label for each run

### 3. Elicit covariates (optional)

Ask whether any blocking variables are present (donor, batch, sex, etc.).
If yes, either parse them from sample names or ask the user to provide them.
Add as additional columns to `meta`.

### 4. Build the design matrix

Execute R code to:
```r
meta$Condition <- factor(meta$Condition)
design <- model.matrix(~0 + Condition, data = meta)
colnames(design) <- gsub("^Condition", "", colnames(design))
```
If covariates were provided, add them to the formula (e.g. `~0 + Condition + Batch`).
Assign `meta` and `design` to `.GlobalEnv`.

### 5. Build the contrast matrix

Ask the user which pairwise comparisons to make (e.g. "ALS vs CTRL").
Execute R code (limma) to construct the contrast matrix, e.g.:
```r
library(limma)
contrast.matrix <- makeContrasts(ALS - CTRL, levels = design)
```
Assign `contrast.matrix` to `.GlobalEnv`.

### 6. Confirm and summarize

Print the design matrix and contrast matrix back to the user so they can verify before proceeding to a DEA step.

## Notes

- Keep all R code in a single `r.execute` call per step where possible
- If the user provides a metadata file, verify it contains at minimum `Run` and `Condition` columns; warn if column names differ
- Design column names must be cleaned (strip `"Condition"` prefix) so contrast syntax is readable
- After this skill completes, `meta`, `design`, and `contrast.matrix` are set in `.GlobalEnv` and ready for any DEA workflow skill
