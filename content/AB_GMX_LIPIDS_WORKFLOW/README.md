# Shapespyer — Building Molecular Systems Workshop 2026

This folder contains hands-on training material for [Shapespyer](https://gitlab.com/simnavi/shapespyer) - a versatile Python toolchain for creating a variety of complex (bio-) molecular structures to seed numerical simulations thereof.

The tutorials presented at the workshop illustrate the preparation of lipid vesicles and bilayers followed by setting up molecular dynamics (MD) simulations to be carried out with Gromacs or NAMD packages.

## Workshop notebook

The Jupyter notebook **GMX_LIPIDS_WORKFLOW.ipynb** found in this folder contains a full set of instructions for:

1. Generating a template (seeding) 3D structure of a molecule based on its SMILES string(s).

2. Atomatically ordering and renaming atoms in a template structure (.pdb) in accord with the CHARMM36 FF conventions and simultaneously creating a consistently arranged Gromacs-style topology file (.itp) by using DL_FIELD software.

3. Aligning hydrocarbon tails in a lipid molecule by running short MD simulations using Gromacs.

4. Preparing an initial configuration of a multicomponent vesicle, starting with template molecular structures of its constituents, to seed an MD simulation to be run using Gromacs engine.

This is the recommended starting point for workshop participants.

## Project source and other links

- [Shapespyer source code](https://gitlab.com/simnavi/shapespyer)
- [Shapespyer documentation](https://simnavi.gitlab.io/shapespyer.io/)
- [Shapespyer on PyPI](https://pypi.org/project/shapespyer/)
- **DOI:10.5281/zenodo.19074587 (all versions)** : https://zenodo.org/records/19074587

