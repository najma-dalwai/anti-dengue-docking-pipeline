# Anti-Dengue Molecular Docking Pipeline

Structural bioinformatics and computer-aided drug design (CADD) workflow developed during my research internship at the **Sunway Biofunctional Molecules Discovery Centre (SBMDC)**, Faculty of Medical and Life Sciences, Sunway University, Malaysia (Nov 2025 – Feb 2026), supervised by **Dr. Alan Sang Loon Tan**.

> **Note:** Raw unpublished manuscript data, proprietary ligand files, and unreleased coordinates are omitted from this public repository pending publication. This page documents the computational workflow, validation framework, and tools used.

---

## Project Overview
Contributed to the research project *"Development of online molecular docking platform in search of potential anti-dengue virus therapeutics"*. My role focused on compiling and verifying Dengue virus (DENV) protein targets, preparing and cleaning input structures through homology modeling and validation, identifying binding sites, and benchmarking molecular docking workflows against published literature.

---

## Workflow Summary

1. **Target Compilation & Verification (PDB)**
   * Compiled and verified **121 Dengue virus protein structures** from the Protein Data Bank (PDB), covering targets such as **NS5-MT** and **NS1**.
2. **Input Processing, Homology Modeling & Validation (SWISS-MODEL)**
   * Cleaned and processed input files via homology modeling and evaluated structural quality via SWISS-MODEL's built-in assessment metrics (including GMQE, QMEANDisCo, QMEAN, Ramachandran favored regions, and rotamer outliers).
3. **Binding Site Identification (PrankWeb / P2Rank)**
   * Predicted and prioritized putative binding sites across curated protein structures.
4. **Molecular Docking & Literature Benchmarking (AutoDock Vina & UCSF Chimera)**
   * Executed receptor/ligand preparation and docking runs (including **baicalein / 5a** and **5d** against DENV **NS5-MT** and **NS1** targets) for comparison against published literature.

---

## Tools & Software
* **Databases:** Protein Data Bank (PDB)
* **Homology Modeling & Validation:** SWISS-MODEL
* **Binding Site Prediction:** PrankWeb / P2Rank
* **Docking & Visualization:** AutoDock Vina, UCSF Chimera

---

## Next Steps (In Progress)
* Add sanitized, non-confidential example scripts (Python/Bash) for organizing validation metrics and docking summaries.
* Upload illustrative workflow diagrams and public PDB reference examples.
