---
name: ptm-impute-peptides
description: Impute missing peptide intensities using the DPC model (dpcImpute). Requires dat and dpcfit in the R session.
---

Impute missing peptide intensities using the Detection Probability Curve model.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"dat"` is missing, tell the user to run `load-peptide-quant-data` first and stop.
   - If `"dpcfit"` is missing, tell the user to run `limpa-fit-dpc` (or the `opencode-plot-dpc` QC skill) first and stop.

3. Call `r.execute` with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/ptm_workflow_01_impute_peptides.R\")"`
   - `directory`: `<project_dir>`

4. Report the number of missing values filled and confirm `dat.imputed` is set in `.GlobalEnv`.

## Notes

- If R exits with an error, show the full stderr output
