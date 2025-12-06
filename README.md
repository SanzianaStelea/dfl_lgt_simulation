# Disorder-Free Localization in Z₂ Lattice Gauge Theory

This repository contains the simulation code for investigating disorder-free localization (DFL) in a (1+1)-dimensional Z₂ lattice gauge theory.

## Overview

This project investigates disorder-free localization (DFL) in a (1+1)-dimensional Z₂ lattice gauge theory using both classical and quantum simulation methods. We analyze the dual mixed-field Ising formulation and use exact diagonalization to compare single-sector and superposition dynamics, highlighting the role of gauge superselection sectors in producing MBL-like localization without disorder.

The work examines the recent Google Quantum AI experiment on real-time dynamics implementation on superconducting processors, including gauge-encoded initial state preparation and noise mitigation techniques.

## Contents

- **`dfl_sim.ipynb`**: Jupyter notebook containing the exact diagonalization (ED) simulation code
- **`project_qsim_dfl_lgt.pdf`**: Full project report with theoretical background and results

## Exact Diagonalization Code

The ED studies can be found in `dfl_sim.ipynb`, which includes:
- Lattice structure setup and gate definitions
- Hamiltonian construction for the dual mixed-field Ising model
- Time evolution using eigendecomposition
- Observable calculations (magnetization dynamics)
- Gauge configuration averaging
- Parameter studies (varying J values)

## Reference

This work is based on the Google Quantum AI experiment:

**"Observing disorder-free localization in a superconducting quantum processor"**  
arXiv:2410.06557 (2024)  
https://arxiv.org/abs/2410.06557

## Dependencies

- numpy
- matplotlib
- scipy
- tqdm