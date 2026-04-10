---
name: ptm-plot-volcano
description: Draw a volcano plot from PTM DEA results, coloured by modification category. Requires results.ptm in the R session.
---

Draw a volcano plot from PTM DEA results, coloured by modification category.

## Arguments

$ARGUMENTS may optionally include cutoff overrides:
- `logFC=2` — override the default logFC cutoff (default: 1.5)
- `pval=0.01` — override the default adjusted p-value cutoff (default: 0.05)

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"results.ptm"` is missing, tell the user to run `ptm-run-dea` first and stop.

3. Parse any cutoff arguments from $ARGUMENTS (use defaults if not provided).

4. Call `r.execute` with code that sets overrides then sources the script:
   ```
   LOGFC_CUTOFF <- <logFC_cutoff>
   PVAL_CUTOFF  <- <pval_cutoff>
   source("<openbio_dir>/R_scripts/ptm_workflow_04_volcano.R")
   ```

5. The plot is rendered inline automatically from the tool response.

## Notes

- Points are coloured by modification category parsed from the `Full.Sequence` bracket notation
- If R exits with an error, show the full stderr output
