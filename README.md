# Comparative Molecular Docking and Binding-Site Analysis of EGFR and BRAF

**An independent computational biology project using molecular docking, redocking validation, and ligand–protein interaction analysis.**

## 1. Project Overview

This project investigates the predicted binding interactions of eight kinase inhibitors against two cancer-associated protein targets: Epidermal Growth Factor Receptor (EGFR) and B-Raf proto-oncogene (BRAF).

Using AutoDock Vina, molecular docking was performed to compare the predicted binding affinities of the selected compounds against both protein structures.

The project further evaluates docking reliability through native-ligand redocking validation and investigates the amino acid residues surrounding the docked ligands.

The overall objective was to explore differences in predicted ligand-binding behaviour and develop a computational workflow for comparative protein–ligand interaction analysis.

## 2. Objectives

- Perform molecular docking of eight selected kinase inhibitors against EGFR and BRAF.
- Compare predicted binding affinity scores across both protein targets.
- Validate docking poses through native-ligand redocking.
- Calculate heavy-atom RMSD between native and redocked ligand structures.
- Identify amino acid residues within 4 Å of docked ligands.
- Examine minimum ligand–residue distances and contact counts.
- Visualise predicted protein–ligand complexes and interaction patterns.

## 3. Protein Targets and Ligands

**Protein structures**

| Target | PDB ID | Native ligand |
|---|---|---|
| EGFR | 1M17 | AQ4 |
| BRAF | 1UWH | BAX |

**Selected ligands**

1. Gefitinib
2. Erlotinib
3. Afatinib
4. Osimertinib
5. Lapatinib
6. Vemurafenib
7. Dabrafenib
8. Sorafenib

A total of 16 protein–ligand docking combinations were investigated.

## 4. Methodology

The computational workflow consisted of the following stages:

1. **Protein preparation:** Protein structures were retrieved from the RCSB Protein Data Bank, and the binding pockets were identified using the native co-crystallised ligands.

2. **Ligand preparation:** Ligand structures were retrieved using PubChem and converted into docking-compatible PDBQT format.

3. **Molecular docking:** AutoDock Vina was used to perform docking with an exhaustiveness setting of 16 and a maximum of 9 output poses.

4. **Comparative analysis:** Predicted binding affinity scores were extracted and compared across the two protein targets.

5. **Redocking validation:** Native ligands AQ4 and BAX were extracted from their respective crystal structures, redocked into their original binding pockets, and compared with their native poses.

6. **Binding-residue analysis:** Amino acid residues within 4 Å of each docked ligand were identified. Minimum distances and atom-pair contact counts were calculated.

7. **Visualisation:** Protein–ligand complexes and ligand–residue distance heatmaps were generated.

## 5. Results

### 5.1 Comparative Molecular Docking

All 16 docking experiments were completed successfully.

The predicted binding affinity scores (kcal/mol) are presented below.

| Ligand | EGFR | BRAF |
|---|---:|---:|
| Gefitinib | -8.039 | -9.360 |
| Erlotinib | -7.456 | -8.115 |
| Afatinib | -8.655 | -9.924 |
| Osimertinib | -7.634 | -8.441 |
| Lapatinib | -9.471 | -11.499 |
| Vemurafenib | -9.890 | -9.915 |
| Dabrafenib | -9.484 | -10.358 |
| Sorafenib | -8.663 | -12.298 |

*More negative scores indicate more favourable predicted binding according to the AutoDock Vina scoring function.*

**Top-ranked compounds in this docking analysis:**

- **EGFR:** Vemurafenib (-9.890 kcal/mol).
- **BRAF:** Sorafenib (-12.298 kcal/mol).

Lapatinib also showed relatively favourable predicted binding scores against both targets.

### 5.2 Native-Ligand Redocking Validation

To assess the ability of the docking workflow to reproduce experimentally observed ligand-binding poses, native ligands were redocked into their original protein binding pockets.

| Protein | Native ligand | Heavy atoms mapped | RMSD |
|---|---|---:|---:|
| EGFR | AQ4 | 29 | 1.472 Å |
| BRAF | BAX | 32 | 1.071 Å |

Both redocking experiments produced RMSD values below 2 Å.

These results indicate that the docking workflow was able to reproduce the native ligand poses with relatively low structural deviation.

The BRAF–BAX redocking result showed a lower RMSD than EGFR–AQ4 in this analysis.

### 5.3 Binding-Residue Analysis

Binding-site residues were identified using a 4 Å distance cutoff from the docked ligand.

The analysis generated **109 ligand–residue records** across the 16 protein–ligand combinations.

For each identified residue, the following parameters were calculated:

- Protein and ligand identity.
- Amino acid residue and residue number.
- Minimum distance from the ligand.
- Number of heavy-atom contacts within 4 Å.

The results were also visualised using ligand–residue minimum-distance heatmaps for EGFR and BRAF.

This analysis provides a residue-level view of the predicted binding environment and allows comparison of the residues surrounding different ligands.

## 6. Interpretation and Conclusions

The comparative docking analysis revealed differences in predicted ligand-binding behaviour between EGFR and BRAF.

Several observations emerged:

- Sorafenib showed the most favourable predicted docking score against BRAF among the eight tested compounds.
- Vemurafenib showed the most favourable predicted score against EGFR in this particular docking setup.
- Lapatinib displayed relatively favourable predicted scores against both targets.
- Native-ligand redocking produced RMSD values of 1.472 Å for EGFR and 1.071 Å for BRAF, supporting the ability of the workflow to reproduce the corresponding native poses.
- Binding-residue analysis provided additional information about the predicted ligand-binding environments beyond docking scores alone.

**Overall conclusion:**

The results demonstrate how molecular docking, structural validation, and binding-residue analysis can be combined to investigate protein–ligand interactions computationally.

The differences in predicted docking scores provide a basis for further investigation of ligand–target interactions.

However, docking scores alone cannot establish actual binding affinity, target selectivity, inhibitory activity, or therapeutic effectiveness. Experimental validation and additional computational studies would be necessary to investigate these properties.

## 7. Tools and Technologies

| Tool | Application |
|---|---|
| Python | Computational analysis |
| Google Colab | Cloud-based execution |
| AutoDock Vina | Molecular docking |
| Open Babel | Molecular structure conversion and preparation |
| RDKit | Molecular structure matching and RMSD analysis |
| Biopython | Protein structure analysis |
| PubChem | Ligand structure retrieval |
| RCSB PDB | Protein structure retrieval |
| NumPy and Pandas | Numerical and tabular analysis |
| Matplotlib and Seaborn | Data visualisation |
| py3Dmol | Molecular visualisation |

## 8. Repository Contents

- `notebooks/` — Jupyter notebook containing the computational workflow.
- `results/` — Docking, redocking, and binding-residue results.
- `figures/` — Docking comparison plots and binding-residue heatmaps.

## 9. Reproducibility

The primary computational workflow is implemented in a Google Colab-compatible Jupyter notebook.

The notebook includes installation instructions, protein and ligand preparation, docking, validation, residue analysis, and visualisation.

## 10. Author

**Anjali Jha**

B.Tech Biotechnology | Animal Biotechnology

Independent Computational Biology Project

---

**Note:** This project is intended for computational exploration and educational purposes. The predicted docking scores and interactions should not be interpreted as experimentally established biological activity.# EGFR-BRAF-Molecular-Docking
Comparative molecular docking and binding-site analysis of EGFR and BRAF
