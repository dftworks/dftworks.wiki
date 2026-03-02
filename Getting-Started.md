# Getting Started with dftworks

This tutorial will walk you through your first DFT calculation using dftworks. We'll calculate the electronic structure of bulk silicon, a classic test case.

## Overview

A typical dftworks calculation requires several input files:
- `in.ctrl`: Control parameters (convergence criteria, solver options, etc.)
- `in.crystal`: Crystal structure (lattice vectors and atomic positions)
- `in.kmesh` or `in.kline`: k-point sampling specification
- `in.pot`: Pseudopotential file mappings

## Example: Silicon SCF Calculation

Let's set up and run a self-consistent field (SCF) calculation for crystalline silicon.

### Step 1: Create a Working Directory

```bash
mkdir si_example
cd si_example
```

### Step 2: Create the Crystal Structure File

Create a file named `in.crystal` with the following content:

```
5.43 5.43 5.43
0.0 0.5 0.5 F F F
0.5 0.0 0.5 F F F
0.5 0.5 0.0 F F F
Si1 0.0 0.0 0.0
Si1 0.25 0.25 0.25
```

**Format explanation**:
- Line 1: Lattice constants (a, b, c) in Angstroms
- Lines 2-4: Lattice vectors in fractional coordinates, followed by optimization flags (F=fixed, T=optimize)
- Lines 5-6: Atomic species and positions in fractional coordinates

### Step 3: Create the k-mesh File

Create `in.kmesh`:

```
2 2 2
0 0 0
```

**Format explanation**:
- Line 1: Monkhorst-Pack grid dimensions (nk1, nk2, nk3)
- Line 2: Grid shift (usually 0 0 0 for no shift)

This creates a 2×2×2 k-point mesh, which is coarse but sufficient for testing.

### Step 4: Create the Pseudopotential Mapping

Create `in.pot`:

```
Si1 Si-sr.upf
```

**Format**: `species_label pseudopotential_file`

You'll need to obtain a silicon pseudopotential file (e.g., from [Quantum ESPRESSO pseudopotential library](https://www.quantum-espresso.org/pseudopotentials)) and either:
- Place it in a `pot/` subdirectory, or
- Specify the full path

### Step 5: Create the Control File

Create `in.ctrl` with basic parameters:

```
# SCF convergence parameters
scf_max_iter = 60
scf_min_iter = 1
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

# Mixing parameters
scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.8
scf_rho_mix_beta = 0.01

# Basis set and k-points
kpts_scheme = kmesh
ecut_wfc = 400
nband = 8

# Electronic structure
spin_scheme = nonspin
xc_scheme = lda-pz
pot_scheme = upf

# Solver
eigen_solver = pcg

# Smearing (for metals, not needed for Si but doesn't hurt)
temperature = 0
smearing_scheme = mp2
```

**Parameter reference**:

| Parameter | Meaning |
|-----------|---------|
| `scf_max_iter` | Maximum number of SCF iterations before stopping. |
| `scf_min_iter` | Minimum number of SCF iterations to run, even if convergence is reached early. |
| `energy_epsilon` | SCF total-energy convergence threshold (eV). |
| `eigval_epsilon` | SCF eigenvalue convergence threshold (eV). |
| `scf_rho_mix_scheme` | Density-mixing algorithm used between SCF iterations (`broyden`, `linear`, etc.). |
| `scf_rho_mix_alpha` | Main mixing strength; smaller values are more stable, larger values can converge faster. |
| `scf_rho_mix_beta` | Preconditioning weight used by Broyden mixing. |
| `kpts_scheme` | How k-points are supplied (here `kmesh`, so read from `in.kmesh`). |
| `ecut_wfc` | Plane-wave kinetic-energy cutoff for the wavefunction basis. |
| `nband` | Number of Kohn-Sham bands to solve. |
| `spin_scheme` | Spin treatment (`nonspin` for non-magnetic, `collinear` for spin-polarized). |
| `xc_scheme` | Exchange-correlation functional (`lda-pz`, `pbe`, `hse06`, etc.). |
| `pot_scheme` | Pseudopotential file format/reader (`upf` for UPF pseudopotentials). |
| `eigen_solver` | Eigenproblem solver used in each SCF step (`pcg`, `davidson`, etc.). |
| `temperature` | Electronic smearing temperature (K), mainly for metals. |
| `smearing_scheme` | Occupation smearing type (`mp2`, `mp1`, `gaussian`, `fd`). |

### Step 6: Run the Calculation

Execute dftworks:

```bash
pw
```

Or specify the path if not in your PATH:

```bash
/path/to/dftworks/target/release/pw
```

### Step 7: Monitor Progress

The calculation will print output to the terminal:

```
------------------------------ control parameters ------------------------------

restart                      =              false
spin_scheme                  =            nonspin
pot_scheme                   =                upf
eigen_solver                 =                pcg
energy_conv_eps              =           1.000E-6 eV
...

#step: geom-1

        eps(eV)  Fermi(eV)           charge               Eharris(Ry)                  Escf(Ry)       dE(eV)
  1:   1.000E-2    6.656E0       8.000000E0         -1.567798259749E1         -1.567481336904E1     4.312E-2
  2:   1.000E-3    6.647E0       8.000000E0         -1.568376954563E1         -1.568686918077E1     4.217E-2
  ...
 16:  2.371E-10    6.641E0       8.000000E0         -1.568514277709E1         -1.568514282775E1     6.891E-7

 scf_convergence_success
```

**What to look for**:
- `dE(eV)` should decrease and fall below `energy_epsilon`
- `scf_convergence_success` confirms convergence
- Total energy is reported in Rydberg

### Step 8: Examine Output

After successful completion, you'll find:

- **Terminal output**: SCF iteration history, eigenvalues, forces, stress
- `out.crystal`: Optimized structure (if geometry optimization enabled)
- `out.scf.rho.hdf5`: Converged charge density
- `out.wfc.k.*.hdf5`: Converged wavefunctions (if `save_wfc = true`)

## Understanding the Output

### SCF Convergence

Each iteration shows:
- `eps(eV)`: Current convergence tolerance
- `Fermi(eV)`: Fermi energy
- `Eharris(Ry)`: Harris-Foulkes energy estimate
- `Escf(Ry)`: Self-consistent total energy
- `dE(eV)`: Energy change from previous iteration

### Eigenvalues

After convergence, eigenvalues are printed for each k-point:

```
kpoint-1 npws = 1363
  k_frac = [ 0.00000000, 0.00000000, 0.00000000 ]
  k_cart = [ 0.00000000, 0.00000000, 0.00000000 ] (1/a0)

    1             -5.713884     2.000000
    2              6.417600     2.000000
    3              6.417601     2.000000
    4              6.417606     2.000000
```

**Format**: `band_index eigenvalue(eV) occupation`

## Common Parameters

### Energy Cutoffs

```
ecut_wfc = 400      # Wavefunction cutoff (Ry)
```

The charge density cutoff is automatically set to 4× the wavefunction cutoff for norm-conserving pseudopotentials.

### Number of Bands

For insulators/semiconductors:
```
nband = n_electrons / 2 + extra
```

For metals, include more empty bands (typically 20-30% extra).

### k-point Convergence

Test convergence by increasing the k-mesh:
- 2×2×2 (8 k-points): Quick testing
- 4×4×4 (64 k-points): Basic convergence
- 8×8×8 (512 k-points): Well-converged results

### SCF Mixing

If SCF fails to converge, try:
- Reducing `scf_rho_mix_alpha` (e.g., 0.3-0.5)
- Increasing `scf_max_iter`
- Using `scf_rho_mix_scheme = linear` instead of `broyden`

## Next Steps

Now that you can run basic calculations, explore:

- **[SCF Calculations](SCF-Calculations)**: Detailed SCF guide with advanced options
- **[Band Structure](Band-Structure)**: Computing and plotting band structures
- **[Geometry Optimization](Geometry-Optimization)**: Relaxing atomic positions and lattice
- **[Workflow (dwf)](Workflow-dwf)**: Automating multi-stage calculations

## Quick Reference: Input Files

### Minimal SCF Setup

```
si_example/
├── in.ctrl         # Control parameters
├── in.crystal      # Crystal structure
├── in.kmesh        # k-point mesh
├── in.pot          # Pseudopotential mapping
└── pot/            # Pseudopotential files
    └── Si-sr.upf
```

## Troubleshooting

### SCF Not Converging

- Reduce mixing parameter: `scf_rho_mix_alpha = 0.3`
- Increase cutoff: `ecut_wfc = 600`
- Check pseudopotential quality

### Segmentation Fault

- Increase available memory
- Reduce k-points or energy cutoff
- Check pseudopotential file integrity

### Incorrect Results

- Verify k-point convergence
- Verify energy cutoff convergence
- Check crystal structure (units, symmetry)

---

**Previous**: [Installation](Installation) | **Next**: [SCF Calculations](SCF-Calculations)
