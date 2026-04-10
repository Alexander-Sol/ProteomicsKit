---
name: limpa-run-dea
description: Run limpa differential expression analysis on protein-level data. Requires dat.protein, design, and contrast.matrix in the R session.
---

Run differential expression analysis using limpa and limma on protein-level data.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"dat.protein"` is missing, tell the user to run `limpa-summarize-proteins` first and stop.
   - If `"design"` or `"contrast.matrix"` is missing, tell the user to run `build-design` first and stop.

3. Call `r.execute` with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/workflow_04_run_dea.R\")"`
   - `directory`: `<project_dir>`

4. Report the DE summary (UP / DOWN / NotDE counts) from stdout and confirm `fit` and `results` are set in `.GlobalEnv`.

## Notes

- If R exits with an error, show the full stderr output
