# Atomistic configurational ensemble of the Rhamnogalacturonan-II (RG-II) Monomer
[![DOI](https://zenodo.org/badge/github/980845586.svg)](https://doi.org/10.5281/zenodo.25605592)

<a href="https://vbharadwcomosci.github.io/rg2_monomer_charmm_ff/">
  <img align="right" width="340" alt="Interactive 3D Structure of RG-II Monomer" src="modelm3_movie2-ezgif.com-resize.gif">
</a>

This repo contains CHARMM forcefield parameters, topologies, coordinates, trajectories and simulation scripts for the monomeric form of **Rhamnogalacturonan-II (RG-II)**, one of the most structurally complex pectic polysaccharides in plant cell walls.

**[Launch Interactive 3D Viewer](https://vbharadwcomosci.github.io/rg2_monomer_charmm_ff/)** *(Click image or link to rotate and zoom-in 3D)*

---

### Repo Contents

Following standard CHARMM conventions, topology and parameter stream cards are organized under the `rg2_toppar/` directory:

```text
rg2_monomer_charmm_ff/
├── rg2_toppar/
│   ├── rg2_cgenff_monomer.rtf     # RG-II specific residue topology
│   ├── rg2_cgenff_monomer.prm     # RG-II specific parameters
│   
├── rg2_monomer_m3.psf             # Protein Structure File (PSF) for RG-II monomer
├── rg2_monomer_m3.pdb             # Coordinates of a frame satisfying all NOEs(PDB format)
├── rg2_monomer_m3_cluster1.dcd    # Trajectory containing most populus cluster (2504 frames) of RG-II monomer obtained from clustering analysis of the 300K REMD 18ns production simulation run.
├── rg2_monomer_m3_cluster1.pdb.gz # Most populus cluster (2504 frames) conformations in PDB format (zipped) 
├── setup_rg2_monomer.str          # Stream file containing info to set-up CHARMM runs
├── charmm.inp                     # Sample CHARMM execution script
├── bio-pv.min.js                  # Java-script for 3-D molecule viewer
├── index.html                     # dev file for 3-D molecule viewer
└── README.md                      # Repository documentation
```
Running CHARMM simulations will require CGENFF and other standard Carbohydrate forcefield files which may be downloaded from:
https://www.charmm.org/archive/charmm/resources/charmm-force-fields/



<br clear="right"/>

---

### Quick Start (Sample CHARMM Workflow)

To set up and run energy evaluations or molecular dynamics in CHARMM, read the topology and parameter files sequentially from `rg2_toppar/` and `toppar/` folders:

```charmm
* CHARMM input script for RG-II monomer
*

! 1. Read standard carbohydrate & CGenFF topologies and parameters
read rtf card name toppar/top_all36_carb.rtf
read para card flex name toppar/top_all36_carb.prm

read rtf card append name toppar/top_all36_cgenff.rtf
read para card flex append name toppar/top_all36_cgenff.prm

! 2. Read RG-II specific topology and parameter patches
read rtf card append name rg2_toppar/rg2_cgenff_monomer.rtf
read para card flex append name rg2_toppar/rg2_cgenff_monomer.prm

! 3. Load monomer PSF and coordinate structure
read psf card name rg2_monomer_m4.psf
read coor pdb name rg2_monomer_m4.pdb

! 4. Energy minimization / Setup
cons harm clear
mini sd nstep 250 nprint 50
mini abnr nstep 500 nprint 50

stop
```

---

### Citation & Reference

If you use these parameters, structures, or methods in your research, please cite:

> Koj, S.; Bu, L.; Crowley, M. F.; Sharma, D.; Urbanowicz, B. R.; O’Neill, M. A.; Pena, M. J.; Bharadwaj, V. S. *Probing Sequence-Structure Paradigms in Complex Carbohydrates – A Case Study on Rhamnogalacturonan-II.*\
> DOI: [10.21203/rs.3.rs-3895487/v1](https://doi.org/10.21203/rs.3.rs-3895487/v1)

```bibtex
@article{Koj2024RGII,
  author    = {Koj, S. and Bu, L. and Crowley, M. F. and Sharma, D. and Urbanowicz, B. R. and O’Neill, M. A. and Pena, M. J. and Bharadwaj, V. S.},
  title     = {Probing Sequence-Structure Paradigms in Complex Carbohydrates -- A Case Study on Rhamnogalacturonan-II},
  year      = {2024},
  doi       = {10.21203/rs.3.rs-3895487/v1},
  journal   = {Research Square Preprint}
}
```
