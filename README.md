# 3-state Potts model: Swendsen–Wang cluster Monte Carlo

Monte Carlo study of the 2D 3-state Potts model on a periodic square lattice, using the Swendsen–Wang cluster algorithm. A cluster heat-bath variant handles an external field `h` that couples to one of the three states.

Everything lives in one notebook, [`potts_swendsen_wang.ipynb`](potts_swendsen_wang.ipynb).

## Contents

**Part 1: zero field**
- Lattice snapshots across the transition, Fortuin–Kasteleyn clusters, and time evolution at T_c.
- Thermodynamics (order parameter, susceptibility, energy, specific heat) for L = 16–64.
- Comparison with the exact results: T_c = 1/ln(1+√3), e(T_c), and the exponents.
- Finite-size-scaling measurement of T_c, ν, γ, β and α (Binder crossings and multiple-histogram reweighting), compared with the exact values.
- Spin–spin correlation function and correlation length: ν from ξ(T), and η at T_c.

**Part 2: external field**
- Cluster heat-bath update, checked against exact enumeration of a 3×3 lattice.
- Snapshots and thermodynamics at several fields.
- The h → −∞ (Ising) limit compared with Onsager's exact solution, for both thermodynamics and correlation length.
- Correlation length in a field:
  - h > 0: crossover, with longitudinal and transverse channels.
  - h < 0: Ising transition line T_c(h) and the crossover from Potts to Ising exponents.
- Thermodynamics for h < 0 (red/white order, its susceptibility, energy, specific heat).
- The combined (h, T) phase diagram: the Ising transition line for h < 0, the first-order line at h = 0 below T_c, the Potts critical point, and the crossover for h > 0.

## Simulation data

The slow simulations save their raw results next to the notebook. On a re-run the notebook loads these files instead of re-simulating. A cell re-simulates automatically if you change its parameters, or you can delete a file to force a fresh run.

| file | used by |
|---|---|
| `potts_fss_data.npz` | finite-size scaling of T_c and the exponents (zero field) |
| `potts_corr_data.npz` | zero-field correlation functions and ξ |
| `ising_corr_data.npz` | h → −∞ correlation length (Onsager check) |
| `potts_field_corr_data.npz` | correlation length for h > 0 |
| `potts_negfield_binder.npz` | Binder crossings for T_c(h), h < 0 |
| `potts_negfield_corr_data.npz` | correlation length for h < 0 |
| `potts_phase_diagram_data.npz` | (h, T) scan behind the phase-diagram colour maps |
| `potts_strongfield_binder.npz` | Binder crossings for T_c(h) at h = −1, −3 |
| `potts_crossover_data.npz` | χ_h peaks locating the h > 0 crossover |

Exported plots are in [`figures/`](figures/).

## Requirements

Python 3 with `numpy`, `scipy`, `matplotlib`, `pandas` and `jupyter`. The optional interactive viewers also need `ipywidgets`. A full run from scratch, without the data files, takes roughly 20–25 minutes; with the data files present it takes a few minutes.
