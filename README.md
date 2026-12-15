# Transcriptomics and Systems Biology of Helicobacter pylori-Positive Gastric Cancer: Research Data, Computational Scripts, and Reproducibility Resources

**Code companion to the Zenodo reproducibility collection (version 1.0.0).**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25221576.svg)](https://doi.org/10.5281/zenodo.25221576)

- Full research data, analytical outputs and reproducibility archives: [Zenodo, version 1.0.0](https://doi.org/10.5281/zenodo.25221576)
- Code repository: [https://github.com/negmot/Hp-Gastric-Cancer-Transcriptomics](https://github.com/negmot/Hp-Gastric-Cancer-Transcriptomics)
- First creator and repository contact: Negar Mottaghi-Dastjerdi, Iran University of Medical Sciences (mottaghi.n@iums.ac.ir; [ORCID](https://orcid.org/0000-0001-8386-774X)).

## Creators

Negar Mottaghi-Dastjerdi; Ghazaleh Yaghoot; Hamed Montazeri; Mohammad Soltany-Rezaee-Rad; Setareh Hajivand.

The collection-level creator order is distinct from manuscript authorship. Cite the versioned Zenodo dataset using `CITATION.cff`.

## Study design

Discovery used paired epithelial pseudobulk analysis of GSE150290 (15 retained patient pairs); independent replication used GSE13195 (nine matched patient pairs with documented H. pylori positivity). Secondary analyses examined 14 recorded-negative pairs and a tissue-by-recorded-status interaction across 23 pairs. PRJNA1013242 was audited for feasibility but was not used for differential expression testing. STRING, Cytoscape, cytoHubba, MCODE and Enrichr supplied exploratory network and functional evidence. UALCAN and UCSC Xena provided complementary TCGA-STAD clinical and tissue-discrimination assessments. These two TCGA-based assessments are not independent of each other. Recorded infection status is not equivalent to tissue-level confirmation, and the absence of a significant interaction does not establish equivalence or infection independence. Tissue ROC performance is not established clinical diagnostic performance.

## Repository layout

The checkpoint directories contain original computational source files and selected documentation/environment records, extracted without modifying their contents. The full checkpoint archives, frozen inputs, complete outputs, reports, network session files, portal exports and data are available at the versioned Zenodo DOI. The original source path and SHA-256 digest of every copied file are recorded in `SOURCE_MANIFEST.tsv`.

| GitHub directory | Zenodo archive | Purpose |
| --- | --- | --- |
| `03A/` | `Ghazaleh_Checkpoint03A_Reproducibility.zip` | Dataset screening and paired-sample eligibility |
| `03B/` | `Ghazaleh_Checkpoint03B_Reproducibility.zip` | Epithelial scRNA-seq discovery and pseudobulk differential expression |
| `03C/` | `Ghazaleh_Checkpoint03C_Reproducibility.zip` | Independent paired microarray replication and robustness |
| `03D/` | `Ghazaleh_Checkpoint03D_Reproducibility.zip` | Additional cohort screening |
| `03D1/` | `Ghazaleh_Checkpoint03D1_Reproducibility.zip` | PRJNA1013242 eligibility audit (no DEG model) |
| `03E0/` | `Ghazaleh_Checkpoint03E0_Reproducibility_v1.0.0.zip` | GSE13195 infection-stratified eligibility audit |
| `03E/` | `Ghazaleh_Checkpoint03E_Reproducibility_v1.0.0.zip` | Hp-negative DEG and tissue-by-recorded-status interaction |
| `03F/` | `Ghazaleh_Checkpoint03F_Full_v1.0.0.zip` | Tumor-only comparison by recorded Hp status |
| `04_0/` | `Ghazaleh_Checkpoint04_0_Zenodo_v1.0.0.zip` | Initial gene/protein mapping audit |
| `04_0A/` | `Ghazaleh_Checkpoint04_0A_Reproducibility_v1.0.0.zip` | Final STRING mapping adjudication |
| `08_ROC/` | `Ghazaleh_TCGA_STAD_ROC_AUC_Final.zip` | TCGA-STAD tissue ROC and patient-level bootstrap |

## Interactive network and clinical analyses

These stages primarily used web portals and graphical software. Their original results, settings/evidence, and applicable exports are stored in the complete Zenodo archives; no new scripts are claimed for them.

| Zenodo archive | Contents |
| --- | --- |
| `05_STRING.rar` | STRING input, association network and global functional enrichment exports. |
| `06_Cytoscape.rar` | Cytoscape session, cytoHubba rankings, MCODE modules, Enrichr custom-background results. |
| `07_UALCAN.rar` | UALCAN expression/survival exports, BH correction workbook, original p-value evidence. |

## Reproduction

1. Download the required complete archives and collection-level documentation from the versioned Zenodo record. Preserve the published archive filenames.
2. Verify the archive checksums using the `SHA256SUMS.txt` supplied in Zenodo. The copy named `ZENODO_SHA256SUMS.txt` here is a reference for those original files, not a checksum list for the GitHub subset.
3. Extract each full archive into its own working directory and follow its original README and environment instructions. Original scripts may depend on frozen inputs, metadata, outputs or relative paths that are deliberately not included in this lightweight repository. Do not execute the GitHub subset as a standalone complete pipeline.
4. Use the complete archives for replication; do not overwrite frozen inputs. Source resources may need to be retrieved under their original terms. No analysis was rerun to assemble this GitHub companion.

The checkpoint README files retain their original instructions and may refer to files that are present only in the full archives. Collection-level citation metadata in this repository supersedes checkpoint-specific citation metadata for the complete collection.

## License

Authorized original project software is distributed under the MIT License (`LICENSE`). Component-specific notices remain applicable. Third-party resources and data retain their source-specific conditions; see `THIRD_PARTY_NOTICES.md`. The complete mixed research-data deposit is not uniformly MIT-licensed.
