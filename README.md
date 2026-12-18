# macrophenology_variation
Files associated with an analysis of flowering phenology at 42 NEON sites

## File Descriptions
* **`DMW_NEON_clean_202161218.Rmd`** — Reproducible R Markdown code in two major parts. The first part downloads and processes NEON phenology data and land use/land cover, biotic, and climate predictors to create an intermediate data archive. Running this section creates the most comprehensive version of the data with species- and year-specific metrics, but requires large downloads using NEONutilities. This first part of the code also generates methods and data figures that require year- and species-specific data. At the end of the first section, an intermediate data archive is saved with predictors and response variables, one row per site (n = 42). The second half of the code can run only from this intermediate data archive. This code generates all of the other figures present in the manuscript and supplement, runs random forest models, and Moran's *I* diagnostics.
* **`DMW_NEON_clean_202161218.html`** — HTML markdown containing code, figure outputs, and statistical outputs. Can be downloaded and viewed in a web browser without running R script, saving time on downloads. 
* **`NEON_phenology_master_tree_S3.tre`** — Ultrametric phylogenetic tree (Newick format) built with `V.PhyloMaker2` (Scenario 3, `GBOTB.extended.TPL` backbone).
* **`data/NEON_phenology_site_summary_2021_2025.csv`** — Intermediate 24-column archive (*n* = 42 NEON sites) with spatial coordinates, 5 phenology response metrics, and land use/land cover, climate, and biotic predictors.
* **`.zenodo.json`** — Metadata (authors, ORCIDs, affiliations, license, keywords) for Zenodo conversion.
* **`LICENSE`** - MIT license document
