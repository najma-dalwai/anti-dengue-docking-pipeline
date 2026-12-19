# Anti-Dengue Molecular Docking Pipeline

Structural bioinformatics and computer-aided drug design (CADD) workflow developed during my research internship at the **Sunway Biofunctional Molecules Discovery Centre (SBMDC)**, Faculty of Medical and Life Sciences, Sunway University, Malaysia (Nov 2025 – Feb 2026), supervised by **Dr. Alan Sang Loon Tan**.

> **Note:** Unpublished manuscript drafts, raw project datasets, proprietary ligand files, and unreleased coordinates are omitted from this public repository pending publication. This page documents the verified workflow, scope, and benchmark findings.

---

## Project Overview
Contributed to *"Development of online molecular docking platform in search of potential anti-dengue virus therapeutics"*. My work covered auditing and filtering Dengue virus (DENV1–4) PDB targets, preparing `3C5X`-style target sheets with SWISS-MODEL homology modeling and PrankWeb pocket predictions, and running a literature-based docking validation benchmark on DENV-2 NS5 methyltransferase (`1L9K`).

---

## Workflow & Methodology

1. **Target Curation, Deduplication & Filtering (RCSB PDB)**
   * Started from **121 PDB entries** across DENV1–4 (**115 unique PDB IDs** after removing repeated entries such as `3IRC`, `6FLB`, `5K5M`, `3P8Z`, `3P97`, and `5CUQ`).
   * Excluded non-viral/off-target structures (e.g., `4GTO`, `1U2G`) and NMR-derived entries (e.g., `2M0S`) in favor of eligible X-ray structures per project criteria.
2. **Homology Modeling & Structure Preparation (SWISS-MODEL, UCSF Chimera, AutoDockTools)**
   * Extracted relevant chains for multi-protein complexes (e.g., `3C5X`, `3C6E`) and built homology models in SWISS-MODEL (prioritizing GMQE without self-template circularity), reviewing GMQE, QMEANDisCo, and QMEAN metrics.
   * Removed non-viral ligands/solvents and added hydrogens in UCSF Chimera, then converted receptors in AutoDockTools (retaining H atoms, assigning charges, and exporting PDBQT).
3. **Binding Site Prediction (PrankWeb / P2Rank)**
   * Predicted putative pockets with default parameters and standardized on Rank 1 pocket coordinates to define docking grids.
4. **Docking Validation Benchmark (AutoDock Vina & UCSF Chimera)**
   * Benchmarked **baicalein (`5a`)** and its tri-propionate derivative **`5d`** against **DENV-2 NS5 MTase (`1L9K`)** (both refined homology model and crystal structure; `25 × 25 × 25 Å` grid, `exhaustiveness = 8`).
   * **Key finding:** Predicted affinities were tightly clustered (`-8.15` vs. `-7.93 kcal/mol` on the modeled receptor; `-7.93` vs. `-7.74 kcal/mol` on the crystal structure) and did **not** reproduce the experimental potency gap ($\text{EC}_{50}$: `5d` $0.070\ \mu\text{M}$ vs. `5a` $23.9\ \mu\text{M}$)—highlighting the limits of static docking and the role of ligand flexibility, solvation, and prodrug/pharmacokinetic effects.

---

## Tools & Software
* **Databases:** RCSB Protein Data Bank (PDB)
* **Modeling & Prep:** SWISS-MODEL, UCSF Chimera, AutoDockTools (MGLTools)
* **Pocket Prediction:** PrankWeb (P2Rank)
* **Docking & Visualization:** AutoDock Vina, UCSF Chimera

---

## Literature Context
* **Primary validation source (`5a` / `5d`):** Patigo et al., *Scientific Reports* (2022), 12:21646 (`10.1038/s41598-022-25836-5`).
* **Supplementary `1L9K` reference:** Ramalingam et al., *Discover Applied Sciences* (2025), 7:370 (`10.1007/s42452-025-06867-9`) — reviewed as background on NS5 MTase inhibitors rather than the source of the `5a`/`5d` benchmark.

---

## Next Steps (In Progress)
* Add a sanitized target-audit summary table (counts and exclusion categories only).
* Add a clean pipeline diagram and a short markdown note summarizing the `1L9K` validation table.
