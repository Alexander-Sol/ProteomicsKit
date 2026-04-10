---
name: limma-run-dea
description: Run limma differential expression analysis on protein-level data (lmFit -> contrasts.fit -> eBayes). Requires dat.protein, design, and contrast.matrix in the R session.
---

Run differential expression analysis using limma on protein-level data.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"dat.protein"` is missing, tell the user to run `limma-load-proteins` first and stop.
   - If `"design"` or `"contrast.matrix"` is missing, tell the user to run `build-design` first and stop.

3. Call `r.execute` with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/limma_workflow_03_run_dea.R\")"`
   - `directory`: `<project_dir>`

4. Report the DE summary (UP / DOWN / NotDE counts) from stdout and confirm `fit` and `results` are set in `.GlobalEnv`.

## Notes

- To visualize results, run `limpa-plot-volcano` (the volcano script is shared between workflows)
- If R exits with an error, show the full stderr output
