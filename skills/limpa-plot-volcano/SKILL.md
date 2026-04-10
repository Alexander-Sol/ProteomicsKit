---
name: limpa-plot-volcano
description: Draw a volcano plot from DEA results (logFC vs -log10 adj.P.Val). Requires results in the R session. Optionally accepts logFC and p-value cutoff overrides.
---

Draw a ggplot2 volcano plot from DEA results.

## Arguments

$ARGUMENTS may optionally include cutoff overrides, e.g.:
- `logFC=2` — override the default logFC cutoff (default: 1.5)
- `pval=0.01` — override the default adjusted p-value cutoff (default: 0.05)

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"results"` is missing, tell the user to run `limpa-run-dea` first and stop.

3. Parse any cutoff arguments from $ARGUMENTS (use defaults if not provided).

4. Call `r.execute` with code that sets optional overrides then sources the script:
   ```
   LOGFC_CUTOFF <- <logFC_cutoff>
   PVAL_CUTOFF  <- <pval_cutoff>
   source("<openbio_dir>/R_scripts/workflow_05_volcano.R")
   ```

5. The volcano plot is rendered inline automatically from the tool response.

## Notes

- The volcano script is shared with the limma protein workflow
- If R exits with an error, show the full stderr output
