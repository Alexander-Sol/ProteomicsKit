---
name: ptm-normalize-to-protein
description: Compute peptidoform fractions by subtracting parent protein abundance from peptide intensity. Requires dat.imputed and dat.protein in the R session.
---

Compute peptidoform fractions: peptide log2 intensity minus parent protein log2 abundance.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"dat.imputed"` is missing, tell the user to run `ptm-impute-peptides` first and stop.
   - If `"dat.protein"` is missing, tell the user to run `limpa-summarize-proteins` first and stop.

3. Call `r.execute` with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/ptm_workflow_02_normalize_to_protein.R\")"`
   - `directory`: `<project_dir>`

4. Report the number of peptides retained after the PropObs >= 0.25 filter and confirm `dat.peptidoform` is set in `.GlobalEnv`.

## Notes

- If R exits with an error, show the full stderr output
