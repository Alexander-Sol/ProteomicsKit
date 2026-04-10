---
name: opencode-plot-missing
description: Plot per-run missing-value proportions for the active R session. Use after load-peptide-quant-data to visualize sample-level missingness.
---

Plot per-run missing-value proportions using the active R session.

## Steps

1. Determine `<project_dir>` (the user's project directory) and `<openbio_dir>` (absolute path to the openbio repo root).

2. Call the `r.execute` tool with `code: "ls()"` and `directory: <project_dir>`.
   Check that `"dat"` appears in the output. If it does not, tell the user to run `load-peptide-quant-data` first and stop.

3. Call the `r.execute` tool with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/qc_01_plot_missing_value_proportion.R\")"`
   - `directory`: `<project_dir>`

4. Report back:
   - Overall missingness percentage (printed by the script as `Overall missingness: X.X%`)
   - The plot will be rendered inline automatically from the tool response

## Notes

- If R exits with an error, show the full stderr output. Common cause: `dat` or `meta` missing from the session (run `load-peptide-quant-data` first)
