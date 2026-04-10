---
name: opencode-plot-dpc
description: Fit and plot the Detection Probability Curve (DPC) for the active R session.
---

Fit and plot the Detection Probability Curve (DPC) for the active R session.

## Steps

1. Determine `<project_dir>` (the user's project directory) and `<openbio_dir>` (absolute path to the openbio repo root).

2. Call the `r.execute` tool with `code: "ls()"` and `directory: <project_dir>`.
   Check that `"dat"` appears in the output. If it does not, tell the user to run `load-peptide-quant-data` first and stop.

3. Call the `r.execute` tool with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/qc_02_detection_probability_curve.R\")"`
   - `directory`: `<project_dir>`

4. Report back:
   - DPC coefficients (printed by the script as the output of `print(dpcfit$dpc)`)
   - Confirm that `dpcfit` is now set in `.GlobalEnv` for use by downstream workflow skills
   - The DPC plot will be rendered inline automatically from the tool response

## Notes

- If R exits with an error, show the full stderr output. Common cause: `dat` or `meta` missing from the session (run `load-peptide-quant-data` first)
