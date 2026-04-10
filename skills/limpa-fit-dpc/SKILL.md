---
name: limpa-fit-dpc
description: Fit the Detection Probability Curve (DPC) for the limpa protein DEA workflow. Skip if opencode-plot-dpc QC skill has already been run.
---

Fit the Detection Probability Curve (DPC) for use in downstream limpa DEA.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"dpcfit"` is already present, inform the user that the DPC was already fitted (likely by the `opencode-plot-dpc` QC skill) and skip to step 4.
   - If `"dat"` is not present, tell the user to run `load-peptide-quant-data` first and stop.

3. Call `r.execute` with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/workflow_01_fit_dpc.R\")"`
   - `directory`: `<project_dir>`

4. Report the DPC coefficients printed to stdout and confirm `dpcfit` is set in `.GlobalEnv`.

## Notes

- If R exits with an error, show the full stderr output
