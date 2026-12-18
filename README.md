# Anti-Dengue Molecular Docking Pipeline

Structural bioinformatics and computer-aided drug design (CADD) workflow developed during my research internship at the **Sunway Biofunctional Molecules Discovery Centre (SBMDC)**, Faculty of Medical and Life Sciences, Sunway University, Malaysia (Nov 2025 – Feb 2026), supervised by **Dr. Alan Sang Loon Tan**.

> **Note:** Unpublished manuscript files, raw project datasets, proprietary ligand files, and unreleased coordinates are omitted from this public repository pending publication. This page documents the computational workflow, scope, and tools used.

---

## Project Overview
Contributed to the research project *"Development of online molecular docking platform in search of potential anti-dengue virus therapeutics"*. My role focused on auditing and verifying Dengue virus (DENV) protein target lists, preparing standardized target description sheets (modeled on a `3C5X` template) with homology modeling and pocket predictions, and benchmarking molecular docking on a selected subset against published literature.

---

## Workflow Summary

1. **Target Audit & Deduplication (PDB)**
   * Audited a reference list of **121 Dengue virus protein entries** (**115 unique PDB IDs** after accounting for 6 repeated entries: `3IRC`, `6FLB`, `5K5M`, `3P8Z`, `3P97`, and `5CUQ`).
   * Excluded structural-only or non-eligible targets from homology modeling per supervisor guidance.
2. **Homology Modeling & Structure Assessment (SWISS-MODEL)**
   * Prepared `3C5X`-style target sheets for eligible entries by cleaning/processing input files and reviewing SWISS-MODEL quality metrics (**GMQE**, **QMEANDisCo**, **QMEAN**, Ramachandran favored regions, and rotamer outliers).
3. **Binding Site Prediction (PrankWeb / P2Rank)**
   * Identified and recorded top-ranked putative binding pockets and coordinates for modeled targets.
4. **Subset Molecular Docking & Literature Benchmarking (AutoDock Vina & UCSF Chimera)**
   * Ran receptor/ligand preparation and docking comparisons on a **subset** of targets and ligands (including **baicalein / 5a** and **5d** against DENV **NS5-MT** and **NS1**) rather than exhaustively docking all 121 entries, benchmarking findings against published literature.

---

## Tools & Software
* **Databases:** RCSB Protein Data Bank (PDB)
* **Homology Modeling & Assessment:** SWISS-MODEL
* **Binding Site Prediction:** PrankWeb / P2Rank
* **Docking & Visualization:** AutoDock Vina, UCSF Chimera

---

## Next Steps (In Progress)
* Add a clean, sanitized target-audit summary (counts and duplicate IDs only, no private lab files).
* Add a simple pipeline flowchart image and an example of how validation/docking notes are structured.
