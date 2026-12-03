*Note: the links and images in this document may point to external sources. Please review them before opening.*

# Atomistic Configurational Ensemble of the Rhamnogalacturonan-II (RG-II) Monomer

<a href="https://vbharadwcomosci.github.io/rg2_monomer_charmm_ff/">
  <img align="right" width="340" alt="Interactive 3D Structure of RG-II Monomer" src="modelm3_movie2-ezgif.com-resize.gif">
</a>

Rhamnogalacturonan-II (RG-II) is one of the most structurally intricate pectic polysaccharides in primary plant cell walls, composed of a homogalacturonan backbone decorated by structurally conserved, highly complex side chains containing rare monosaccharides (e.g., apiose, Kdo, aceric acid, and Dha). 

This repository provides complete **CHARMM-compatible force field topology and parameter files**, coordinates, and simulation scripts representing the atomistic configurational ensemble of the monomeric form of RG-II.

---

### Key Links

* **Live 3D Visualization:** [Launch Interactive 3D Viewer](https://vbharadwcomosci.github.io/rg2_monomer_charmm_ff/) *(Click the viewer or image to rotate, pan, and inspect side chains in real-time)*
* **Preprint Publication:** [Research Square DOI: 10.21203/rs.3.rs-3895487/v1](https://doi.org/10.21203/rs.3.rs-3895487/v1)

<br clear="right"/>

---

## Repository Contents

| File / Asset | Description |
| :--- | :--- |
| `rg2_cgenff_monomer.rtf` | Residue Topology File (RTF) defining non-standard RG-II monosaccharide residues and glycosidic linkages |
| `rg2_cgenff_monomer.prm` | Parameter file (PRM) containing bonded (bond, angle, dihedral) and non-bonded force field parameters |
| `top_all36_carb.rtf` | Standard CHARMM36 carbohydrate residue topology definitions |
| `top_all36_carb.prm` | Standard CHARMM36 carbohydrate parameter definitions |
| `top_all36_cgenff.rtf` | General CHARMM Force Field (CGenFF) topology file |
| `top_all36_cgenff.prm` | General CHARMM Force Field (CGenFF) parameter file |
| `rg2_monomer_m4.psf` | Protein Structure File (PSF) detailing RG-II monomer atom types, connectivity, and charges |
| `rg2_monomer_m4.pdb` | Coordinate file (PDB) of the representative RG-II monomer conformation |
| `charmm.inp` | Reference CHARMM input script demonstrating file stream order, coordinate loading, and energy minimization |
| `modelm3_movie2-ezgif.com-resize.gif` | Trajectory animation preview displayed in this documentation |

---

## Force Field Compatibility & Architecture

The parameters in this distribution are parameterized for integration with the **CHARMM36 Carbohydrate Force Field** in conjunction with **CGenFF (General CHARMM Force Field)**:

1. **Topology Hierarchy:** Standard carbohydrate rings inherit CHARMM36 parameters, while specialized moieties and unique branch-point linkages follow CGenFF chemical paradigms.
2. **Streaming Order:** To prevent missing parameter warnings, ensure base CHARMM36 carbohydrate topologies and CGenFF stream files are read prior to `rg2_cgenff_monomer.rtf` and `rg2_cgenff_monomer.prm`.

---

## Quick Start: Using with CHARMM

Execute simulations directly using CHARMM by invoking the included sample input:

```bash
charmm -i charmm.inp > charmm.out
```

### Script Workflow Overview

The included `charmm.inp` script follows standard force field ingestion and structure initialization protocols:

```charmm
* =========================================================
* Sample CHARMM workflow for RG-II Monomer Initialization
* =========================================================

! 1. Read Standard Carbohydrate Topology & Parameters
open read card unit 10 name top_all36_carb.rtf
read rtf card unit 10
close unit 10

open read card unit 10 name top_all36_carb.prm
read para card flex unit 10
close unit 10

! 2. Read CGenFF Topology & Parameters
open read card unit 10 name top_all36_cgenff.rtf
read rtf card unit 10 append
close unit 10

open read card unit 10 name top_all36_cgenff.prm
read para card flex unit 10 append
close unit 10

! 3. Read RG-II Specific Topology & Parameters
open read card unit 10 name rg2_cgenff_monomer.rtf
read rtf card unit 10 append
close unit 10

open read card unit 10 name rg2_cgenff_monomer.prm
read para card flex unit 10 append
close unit 10

! 4. Read Molecular Topology (PSF) and Coordinates (PDB)
open read card unit 10 name rg2_monomer_m4.psf
read psf card unit 10
close unit 10

open read card unit 10 name rg2_monomer_m4.pdb
read coor pdb unit 10
close unit 10

! 5. Energy Minimization (Steepest Descent & ABNR)
cons harm clear
mini sd   nstep 500  tolg 0.001
mini abnr nstep 1000 tolg 0.0001

stop
```

---

## Interactive 3D Viewer

An interactive web-based molecular viewer is deployed alongside this repository via GitHub Pages. You can explore conformers, highlight side-chain architectures (Chains A–F), and inspect monosaccharide sequences directly in the browser:

* **URL:** [https://vbharadwcomosci.github.io/rg2_monomer_charmm_ff/](https://vbharadwcomosci.github.io/rg2_monomer_charmm_ff/)

---

## Citation & References

If you use these parameters, structures, or configurations in your published research, please cite the preprint below:

### Full Reference
> Koj, S.; Bu, L.; Crowley, M. F.; Sharma, D.; Urbanowicz, B. R.; O’Neill, M. A.; Pena, M. J.; Bharadwaj, V. S. *Probing Sequence-Structure Paradigms in Complex Carbohydrates – A Case Study on Rhamnogalacturonan-II.* Research Square (2024).  
> DOI: [10.21203/rs.3.rs-3895487/v1](https://doi.org/10.21203/rs.3.rs-3895487/v1)

### BibTeX
```bibtex
@article{Koj2024RGII,
  author    = {Koj, S. and Bu, L. and Crowley, M. F. and Sharma, D. and Urbanowicz, B. R. and O'Neill, M. A. and Pena, M. J. and Bharadwaj, V. S.},
  title     = {Probing Sequence-Structure Paradigms in Complex Carbohydrates -- A Case Study on Rhamnogalacturonan-II},
  journal   = {Research Square},
  year      = {2024},
  doi       = {10.21203/rs.3.rs-3895487/v1},
  url       = {https://doi.org/10.21203/rs.3.rs-3895487/v1}
}
```

---

## Questions & Feedback

For questions regarding topology parameters, missing dihedrals, or coordinate files, please open an issue on the repository issue tracker.