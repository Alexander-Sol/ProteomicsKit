---
name: opencode-plot-rla
description: Plot a Relative Log-Abundance (RLA) boxplot at the peptide level for the active R session.
---

Plot a Relative Log-Abundance (RLA) boxplot at the peptide level for the active R session.

## Steps

1. Determine `<project_dir>` (the user's project directory) and `<openbio_dir>` (absolute path to the openbio repo root).

2. Call the `r.execute` tool with `code: "ls()"` and `directory: <project_dir>`.
   Check that `"dat"` appears in the output. If it does not, tell the user to run `load-peptide-quant-data` first and stop.

3. Call the `r.execute` tool with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/qc_05_rla_plot.R\")"`
   - `directory`: `<project_dir>`

4. Confirm the RLA boxplot was rendered inline.

## Notes

- If R exits with an error, show the full stderr output. Common cause: `dat` or `meta` missing from the session (run `load-peptide-quant-data` first)
