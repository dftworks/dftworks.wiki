# Band Structure Calculations

This guide explains how to calculate electronic band structures along high-symmetry paths in the Brillouin zone using dftworks.

## Overview

Band structure calculations reveal the dispersion of electronic energy levels as a function of crystal momentum. They are essential for understanding:
- Band gaps in semiconductors and insulators
- Fermi surfaces in metals
- Effective masses
- Optical transitions

## Two-Step Process

Band structure calculations typically require two steps:

1. **SCF calculation**: Obtain converged charge density on a uniform k-mesh
2. **NSCF calculation**: Compute eigenvalues along a k-path using the converged density

## Step 1: SCF Calculation

First, perform a standard SCF calculation with a uniform k-mesh to obtain the converged charge density.

### in.ctrl for SCF

```
scf_max_iter = 60
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.8

kpts_scheme = kmesh
ecut_wfc = 400
nband = 8

xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin

save_rho = true    # Essential: save the density
```

**Important**: Set `save_rho = true` to save the converged density.

### in.kmesh

Use a uniform k-mesh appropriate for the system:

```
8 8 8
0 0 0
```

Run the SCF calculation:

```bash
pw > scf.out
```

This produces `out.scf.rho.hdf5` containing the converged density.

## Step 2: NSCF Band Structure Calculation

Create a new directory for the NSCF (non-self-consistent field) calculation:

```bash
mkdir bands
cd bands
```

### in.ctrl for NSCF

```
restart = true           # Read density from SCF
scf_max_iter = 1         # Single iteration only
save_rho = false         # Don't overwrite SCF density

kpts_scheme = kline      # Use k-path instead of mesh
ecut_wfc = 400           # Must match SCF
nband = 12               # Can compute more bands than SCF

xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin

energy_epsilon = 1E-6
eigval_epsilon = 1E-6
```

**Key points**:
- `restart = true`: Read charge density from `../scf/out.scf.rho.hdf5`
- `scf_max_iter = 1`: No SCF iterations, just diagonalize once
- `kpts_scheme = kline`: Read k-path from `in.kline`
- `nband`: Can be larger than SCF to see more bands

### in.kline: High-Symmetry k-Path

The `in.kline` file specifies the k-path through the Brillouin zone.

**Format**:
```
line <npoints_per_segment>
<label1> <k1x> <k1y> <k1z> <label2> <k2x> <k2y> <k2z>
<label2> <k2x> <k2y> <k2z> <label3> <k3x> <k3y> <k3z>
...
```

#### Example: FCC Silicon

```
line 20
G 0.0 0.0 0.0 X 0.0 0.5 0.5
X 0.0 0.5 0.5 W 0.25 0.75 0.5
W 0.25 0.75 0.5 L 0.5 0.5 0.5
L 0.5 0.5 0.5 G 0.0 0.0 0.0
G 0.0 0.0 0.0 K 0.375 0.75 0.375
```

**Explanation**:
- `line 20`: Generate 20 k-points along each segment
- Each line defines a segment from one high-symmetry point to another
- Coordinates are in fractional (reciprocal lattice) units
- Labels (G, X, W, L, K) are conventional names

### High-Symmetry Points for Common Lattices

#### FCC (Face-Centered Cubic)

```
Γ (G):  0.0   0.0   0.0   # Gamma point
X:      0.0   0.5   0.5   # Zone face
W:      0.25  0.75  0.5   # Zone edge
L:      0.5   0.5   0.5   # Zone corner
K:      0.375 0.75  0.375 # Between W and X
```

#### BCC (Body-Centered Cubic)

```
Γ (G):  0.0   0.0   0.0
H:      0.5   0.5   0.5
N:      0.0   0.5   0.0
P:      0.25  0.25  0.25
```

#### Simple Cubic

```
Γ (G):  0.0   0.0   0.0
X:      0.5   0.0   0.0
M:      0.5   0.5   0.0
R:      0.5   0.5   0.5
```

#### Hexagonal

```
Γ (G):  0.0   0.0   0.0
M:      0.5   0.0   0.0
K:      0.333 0.333 0.0
A:      0.0   0.0   0.5
```

### Copy Required Files

The NSCF calculation needs:

```bash
# Copy structure and pseudopotential info
cp ../scf/in.crystal .
cp ../scf/in.pot .
ln -s ../scf/pot pot

# Link to converged density
ln -s ../scf/out.scf.rho.hdf5 .
```

### Run NSCF Calculation

```bash
pw > bands.out
```

The output will show eigenvalues at each k-point along the path.

## Output Analysis

### Eigenvalue Output Format

```
kpoint-1 npws = 1363
  k_frac = [ 0.00000000, 0.00000000, 0.00000000 ]
  k_cart = [ 0.00000000, 0.00000000, 0.00000000 ] (1/a0)

    1             -6.124532     2.000000
    2              5.853421     2.000000
    3              5.853421     2.000000
    4              5.853422     2.000000
    5              8.324156     0.000000
    ...
```

For each k-point:
- `k_frac`: k-point in fractional coordinates
- `k_cart`: k-point in Cartesian coordinates
- Band index, eigenvalue (eV), occupation

### Extracting Band Structure Data

You can parse the output to extract eigenvalues:

```python
import re

eigenvalues = {}
current_k = 0

with open('bands.out', 'r') as f:
    for line in f:
        if 'kpoint-' in line:
            current_k = int(re.search(r'kpoint-(\d+)', line).group(1)) - 1
            eigenvalues[current_k] = []
        elif re.match(r'^\s+\d+\s+[-\d.]+', line):
            parts = line.split()
            band_idx = int(parts[0])
            eigenval = float(parts[1])
            eigenvalues[current_k].append(eigenval)
```

### Plotting Band Structure

After extracting eigenvalues, plot them:

```python
import matplotlib.pyplot as plt
import numpy as np

# Load eigenvalues (example structure)
# eigenvalues[k][band] = energy in eV

nbands = len(eigenvalues[0])
nkpts = len(eigenvalues)

# Create k-point distances
k_dist = np.linspace(0, 1, nkpts)

# Plot
plt.figure(figsize=(8, 6))
for band in range(nbands):
    energies = [eigenvalues[k][band] for k in range(nkpts)]
    plt.plot(k_dist, energies, 'b-', linewidth=1)

plt.xlabel('k-path')
plt.ylabel('Energy (eV)')
plt.title('Band Structure')

# Add high-symmetry point labels
# (positions depend on your k-path)
labels = ['Γ', 'X', 'W', 'L', 'Γ', 'K']
positions = [0.0, 0.2, 0.4, 0.6, 0.8, 1.0]  # Adjust based on path
plt.xticks(positions, labels)

# Add Fermi level (if known)
# plt.axhline(fermi_energy, color='k', linestyle='--', label='E_F')

plt.grid(axis='x', alpha=0.3)
plt.tight_layout()
plt.savefig('band_structure.png', dpi=300)
plt.show()
```

## Example: Silicon Band Structure

Complete example for calculating silicon band structure.

### Directory Structure

```
si_bands/
├── scf/
│   ├── in.ctrl
│   ├── in.crystal
│   ├── in.kmesh
│   ├── in.pot
│   └── pot/
│       └── Si-sr.upf
└── bands/
    ├── in.ctrl
    ├── in.crystal -> ../scf/in.crystal
    ├── in.kline
    ├── in.pot -> ../scf/in.pot
    ├── pot -> ../scf/pot
    └── out.scf.rho.hdf5 -> ../scf/out.scf.rho.hdf5
```

### SCF in.ctrl

```
scf_max_iter = 60
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.8
scf_rho_mix_beta = 0.01

kpts_scheme = kmesh
ecut_wfc = 400
nband = 8

xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin

temperature = 0
smearing_scheme = mp2

save_rho = true
```

### NSCF in.ctrl

```
restart = true
scf_max_iter = 1
save_rho = false

kpts_scheme = kline
ecut_wfc = 400
nband = 16    # Compute more bands

xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin

energy_epsilon = 1E-6
eigval_epsilon = 1E-6
```

### in.kline

```
line 20
G 0.0 0.0 0.0 X 0.0 0.5 0.5
X 0.0 0.5 0.5 W 0.25 0.75 0.5
W 0.25 0.75 0.5 L 0.5 0.5 0.5
L 0.5 0.5 0.5 G 0.0 0.0 0.0
G 0.0 0.0 0.0 K 0.375 0.75 0.375
```

### Running the Calculation

```bash
# SCF
cd scf
pw > scf.out
cd ..

# NSCF bands
cd bands
ln -s ../scf/out.scf.rho.hdf5 .
pw > bands.out
```

## Density of States

For density of states (DOS), use a dense uniform k-mesh instead of a k-path:

### in.ctrl for DOS

```
restart = true
scf_max_iter = 1

kpts_scheme = kmesh     # Uniform mesh, not kline
ecut_wfc = 400
nband = 16

dos_sigma = 0.15        # Gaussian broadening for DOS (eV)
dos_ne = 2000           # Number of energy points

# ... other parameters same as bands
```

### in.kmesh for DOS

```
16 16 16    # Dense mesh
0 0 0
```

The code will output DOS data that can be plotted.

## Advanced Options

### Computing More Bands

For unoccupied states (useful for optics, excitons):

```
nband = 50    # Many more bands
```

### Spin-Polarized Band Structures

```
spin_scheme = collinear
```

Requires:
- `in.spin` with initial magnetic moments
- SCF converged with spin polarization
- NSCF will produce separate bands for up/down spins

## Troubleshooting

### Density File Not Found

Ensure `out.scf.rho.hdf5` is linked or copied to the NSCF directory.

### Inconsistent Parameters

NSCF parameters must match SCF:
- `ecut_wfc` must be identical
- `xc_scheme` must be identical
- `pot_scheme` must be identical

### Strange Band Structure

- Check k-path definition in `in.kline`
- Verify SCF converged properly
- Increase `ecut_wfc` for better convergence

### Gaps Don't Match Experiment

DFT (especially LDA/GGA) typically underestimates band gaps. Consider:
- Hybrid functionals (HSE06)
- GW corrections (post-processing)

## Using dwf Workflow Tool

The `dwf` tool can automate SCF + bands workflow:

```bash
dwf run scf <case_dir>
dwf run bands <case_dir> --from scf:latest
```

See [Workflow (dwf)](Workflow-dwf) for details.

---

**Previous**: [SCF Calculations](SCF-Calculations) | **Next**: [Geometry Optimization](Geometry-Optimization) | [Density of States](Density-of-States)
