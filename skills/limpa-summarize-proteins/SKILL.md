---
name: limpa-summarize-proteins
description: Summarize peptide-level data to protein level using DPC-weighted quantification (limpa dpcQuant). Requires dat and dpcfit in the R session.
---

Summarize peptide-level data to protein level using DPC-weighted quantification.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`.

2. Call `r.execute` with `code: "ls()"` to check the session.
   - If `"dat"` is missing, tell the user to run `load-peptide-quant-data` first and stop.
   - If `"dpcfit"` is missing, tell the user to run `limpa-fit-dpc` first and stop.

3. Call `r.execute` with:
   - `code`: `"source(\"<openbio_dir>/R_scripts/workflow_02_summarize_proteins.R\")"`
   - `directory`: `<project_dir>`

4. Report the number of proteins retained after the >= 2 peptides filter and confirm `dat.protein` is set in `.GlobalEnv`.

## Notes

- If R exits with an error, show the full stderr output
