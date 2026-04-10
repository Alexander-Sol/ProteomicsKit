---
name: limma-load-proteins
description: Load a QuantifiedProteins.tsv into a protein-level matrix for limma DEA. Assigns dat.protein and meta to the R session.
---

Load a QuantifiedProteins.tsv file into the R session for limma DEA.

## Arguments

$ARGUMENTS should be the path to a `QuantifiedProteins.tsv` file.
If no argument is provided, ask the user to supply a file path.

## Steps

1. Determine `<project_dir>` and `<openbio_dir>`. Resolve the provided file path to an absolute path and verify it exists.

2. Call `r.execute` with:
   ```
   PROTEINS_FILE <- "<abs_path>"
   source("<openbio_dir>/R_scripts/limma_workflow_01_load_proteins.R")
   ```

3. Report back:
   - Number of proteins and samples loaded
   - Sample names (column names from the file)
   - Remind the user to run `build-design` to assign conditions before DEA

## Notes

- Expects `Intensity_*` columns in the TSV and a protein group identifier column (`ProteinGroup`, `Protein Group`, or `Accession`)
- Zeros are converted to NA and intensities are log2-transformed
- If R exits with an error, show the full stderr output
