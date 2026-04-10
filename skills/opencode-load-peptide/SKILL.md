---
name: opencode-load-peptide
description: Load a FlashLFQ/MetaMorpheus AllQuantifiedPeptides.tsv into a limpa-compatible EList. Use when the user wants to load or reload proteomics quantification data before QC or analysis.
---

Load peptide-level quantification data into the active R session.

## Arguments

$ARGUMENTS should be one or two file paths:

- First path: `AllQuantifiedPeptides.tsv` (MetaMorpheus) or `QuantifiedPeptides.tsv` (FlashLFQ)
- Second path: `ExperimentalDesign.tsv` (optional — if omitted, look for one in the same directory as the peptides file)

If no arguments are provided, use the bundled sample data. Resolve the sample data directory as follows:
- If the environment variable `OPENBIO_RESOURCE_DIR` is set, use `$OPENBIO_RESOURCE_DIR/sample-data/TenFileMiniSearchQuant/`
- Otherwise fall back to `<project_dir>/OpenBio/SampleData/TenFileMiniSearchQuant/Task1-SearchTask/`

Then:
- Peptides: `<resolved_dir>/AllQuantifiedPeptides.tsv`
- Design: `<resolved_dir>/ExperimentalDesign.tsv`

## Steps

1. Resolve `PEPTIDES_FILE` and `DESIGN_FILE` as absolute paths. Verify both files exist before proceeding.

2. Call the `r.execute` tool with:
   - `code`: `"PEPTIDES_FILE <- \"<abs_path>\"\nDESIGN_FILE <- \"<abs_path>\"\nsource(\"<openbio_dir>/R_scripts/01_load_data.R\")"`
   - `directory`: `<project_dir>`

   Where `<openbio_dir>` is the absolute path to the openbio repo root.

3. Report back from the output:
   - Number of peptides loaded
   - Number of samples
   - Conditions found and sample counts per condition

## Notes

- `dat` and `meta` will persist in `.GlobalEnv` for downstream scripts — no `.rds` file is written
- If R exits with an error, show the full stderr output. Common cause: file format mismatch — the peptides file must have `Intensity_*` columns (FlashLFQ/MetaMorpheus output)
- If the user re-runs this skill, it overwrites `dat` and `meta` in the session
