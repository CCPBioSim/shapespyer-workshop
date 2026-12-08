# Shapespyer — Building Molecular Systems Workshop 2026

Hands-on workshop material for [Shapespyer](https://gitlab.com/simnavi/shapespyer), a Python toolkit for building and preparing complex molecular systems.

The workshop introduces the construction of lipid bilayers, preparation of molecular dynamics simulations with NAMD, and building membrane–protein systems.

## Workshop notebook

The [Shapespyer Workshop](Shapespyer_Workshop.ipynb) notebook contains all three tutorials:

1. Building a POPC bilayer.
2. Preparing and simulating a POPC bilayer with NAMD.
3. Building and preparing a membrane-protein system.

## Supporting materials

- `inputs/` — starting POPC and bacteriorhodopsin structures.
- `toppar/` — CHARMM parameter files for NAMD preparation.
- `reference/` — precomputed POPC structures and trajectory.
- `outputs/tutorial_03/reference/` — reference data for the membrane–protein tutorial.
- `*_template.conf` — NAMD configuration templates.

Generated simulation files are written to `outputs/` when the notebooks are executed.

## Project source

- [Shapespyer source code](https://gitlab.com/simnavi/shapespyer)
- [Shapespyer documentation](https://simnavi.gitlab.io/shapespyer.io/)
- [Shapespyer on PyPI](https://pypi.org/project/shapespyer/)

