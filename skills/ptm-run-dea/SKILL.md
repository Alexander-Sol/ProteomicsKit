---
name: ptm-run-dea
description: Run differential expression analysis on peptidoform fraction data (dpcDE -> eBayes). Requires dat.peptidoform, design, and contrast.matrix in the R session.
---

Run differential expression analysis on peptidoform fraction data.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"dat.peptidoform"` is missing, tell the user to run `ptm-normalize-to-protein` first and stop.
   - If `"design"` or `"contrast.matrix"` is missing, tell the user to run `build-design` first and stop.

3. Call `r.execute` with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/ptm_workflow_03_run_dea.R\")"`
   - `directory`: `<project_dir>`

4. Report the DE summary (UP / DOWN / NotDE counts) from stdout and confirm `fit.ptm` and `results.ptm` are set in `.GlobalEnv`.

## Notes

- If R exits with an error, show the full stderr output
