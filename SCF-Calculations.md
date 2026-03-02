# SCF Calculations

This page provides a comprehensive guide to self-consistent field (SCF) calculations in dftworks, including advanced options and best practices.

## Overview

A self-consistent field (SCF) calculation solves the Kohn-Sham equations iteratively until the electron density (or potential) is consistent with the wavefunctions derived from it.

## Basic SCF Setup

### Required Input Files

1. `in.ctrl` - Control parameters
2. `in.crystal` - Crystal structure
3. `in.kmesh` - k-point mesh
4. `in.pot` - Pseudopotential specification

### Minimal in.ctrl for SCF

```
# SCF parameters
scf_max_iter = 60
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

# Mixing
scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.8

# Basis
kpts_scheme = kmesh
ecut_wfc = 400
nband = 8

# XC and solver
xc_scheme = lda-pz
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin
```

**Parameter meanings**:
- `scf_max_iter`: Maximum SCF iteration count.
- `energy_epsilon`: Convergence target for total-energy change (eV).
- `eigval_epsilon`: Convergence target for maximum eigenvalue change (eV).
- `scf_rho_mix_scheme`: Density-mixing method (here Broyden).
- `scf_rho_mix_alpha`: Density-mixing strength.
- `kpts_scheme`: k-point input mode (`kmesh` means read `in.kmesh`).
- `ecut_wfc`: Plane-wave energy cutoff.
- `nband`: Number of bands to solve.
- `xc_scheme`: Exchange-correlation functional.
- `pot_scheme`: Pseudopotential format.
- `eigen_solver`: Diagonalization algorithm for the Kohn-Sham equations.
- `spin_scheme`: Spin setup (`nonspin` for non-magnetic systems).

## SCF Convergence Control

### Convergence Criteria

```
energy_epsilon = 1E-6    # Energy convergence (eV)
eigval_epsilon = 1E-6    # Eigenvalue convergence (eV)
scf_max_iter = 60        # Maximum SCF iterations
scf_min_iter = 1         # Minimum SCF iterations
```

The SCF cycle terminates when both:
- Energy change < `energy_epsilon`
- Maximum eigenvalue change < `eigval_epsilon`

### Density Mixing Schemes

dftworks supports several mixing schemes for accelerating SCF convergence:

#### Broyden Mixing (Recommended)

```
scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.8           # Mixing parameter
scf_rho_mix_beta = 0.01           # Preconditioning parameter
scf_rho_mix_history_steps = 4    # Number of history vectors
scf_rho_mix_pulay_metric_weight = 2.0
```

Broyden mixing uses a quasi-Newton approach and is generally most efficient.

#### Linear Mixing

```
scf_rho_mix_scheme = linear
scf_rho_mix_alpha = 0.3
```

Linear mixing is slower but more robust when Broyden fails.

### Mixing Parameter Selection

- **Metals**: Use smaller `alpha` (0.3-0.5) due to charge screening
- **Insulators**: Can use larger `alpha` (0.7-0.9)
- **Difficult systems**: Start with `alpha = 0.1-0.3`

If SCF oscillates or diverges:
1. Reduce `scf_rho_mix_alpha`
2. Increase `scf_rho_mix_history_steps`
3. Try `scf_rho_mix_scheme = linear`

## Plane-Wave Basis Parameters

### Energy Cutoff

```
ecut_wfc = 400    # Wavefunction cutoff (Ry)
```

The charge density cutoff is automatically `ecutrho = 4 × ecut_wfc` for norm-conserving pseudopotentials.

**Convergence testing**:
- Start with pseudopotential-recommended cutoff
- Increase by 50-100 Ry and check if energy/forces change
- Use the smallest cutoff that gives converged properties

Typical cutoffs:
- Light elements (H, C, N, O): 400-600 Ry
- Medium elements (Si, Al): 400-800 Ry
- Heavy elements: Check pseudopotential documentation

### Number of Bands

```
nband = 8
```

For non-spin-polarized calculations:
- Minimum: `nband ≥ n_electrons / 2`
- Recommended: Add 20-30% extra bands
- For metals: Add more empty states (important for DOS and band structures)

For spin-polarized:
- Bands are per spin channel

## k-point Sampling

### k-mesh Specification

In `in.kmesh`:
```
4 4 4
0 0 0
```

Format:
- Line 1: Grid dimensions (nk1 nk2 nk3)
- Line 2: Grid shift (usually 0 0 0)

### k-point Convergence

Test convergence by increasing k-mesh density:

| System Type | Coarse | Medium | Fine | Very Fine |
|------------|--------|--------|------|-----------|
| Insulator  | 4×4×4  | 6×6×6  | 8×8×8 | 12×12×12 |
| Metal      | 8×8×8  | 12×12×12 | 16×16×16 | 24×24×24 |

Metals require denser k-meshes due to rapid variations near the Fermi surface.

### k-mesh Control

```
kpts_scheme = kmesh
```

This tells dftworks to read k-points from `in.kmesh`.

## Smearing Methods

For metallic systems or to improve SCF convergence, occupation smearing is essential.

```
smearing_scheme = mp2
temperature = 0
```

### Available Schemes

- `mp2`: Methfessel-Paxton order 2 (recommended for most metals)
- `mp1`: Methfessel-Paxton order 1
- `gaussian`: Gaussian smearing
- `fd`: Fermi-Dirac (finite temperature)

### Smearing Width

The smearing width is controlled by `temperature` (in Kelvin):

```
temperature = 300    # Corresponds to kT ≈ 0.026 eV
```

Guidelines:
- Too small: Poor SCF convergence, noisy forces
- Too large: Overbroad occupation, inaccurate energies
- Typical: 100-500 K (0.009-0.043 eV)

**Check entropy contribution**: After SCF, the output shows `-TS`. This should be small compared to total energy.

## Exchange-Correlation Functionals

```
xc_scheme = lda-pz
```

### Supported XC Functionals

- `lda-pz`: LDA Perdew-Zunger
- `pbe`: GGA PBE (Perdew-Burke-Ernzerhof)
- `hse06`: HSE06 hybrid functional (gamma-only, see [HSE06 guide](HSE06))

## Eigensolvers

```
eigen_solver = pcg
```

### Available Solvers

#### PCG (Preconditioned Conjugate Gradient)

```
eigen_solver = pcg
scf_max_iter_wfc = 30
```

- Iterative solver
- Memory efficient
- Good for large systems
- Recommended for most calculations

#### Davidson

```
eigen_solver = davidson
davidson_ndim = 6
scf_max_iter_wfc = 30
```

- Subspace diagonalization
- More robust for difficult systems
- Higher memory usage
- `davidson_ndim`: Subspace dimension multiplier

## Spin Polarization

### Non-Spin-Polarized

```
spin_scheme = nonspin
```

Standard for closed-shell systems.

### Collinear Spin-Polarized

```
spin_scheme = collinear
```

Requires `in.spin` file specifying initial magnetic moments:

```
Si1 0.0
Fe1 3.0
```

Format: `species initial_moment(Bohr magnetons)`

See [Spin Polarization](Spin-Polarization) for details.

## Advanced SCF Options

### Harris-Foulkes Approximation

```
scf_harris = true
```

Uses Harris-Foulkes energy functional (faster but less accurate). Useful for quick estimates.

### Saving Output

```
save_rho = true
save_wfc = true
```

- `save_rho`: Save converged density to `out.scf.rho.hdf5`
- `save_wfc`: Save wavefunctions to `out.wfc.k.*.hdf5`

Required for:
- Restart calculations
- Band structure calculations (NSCF)
- Wannier90 interface
- Post-processing

### Restart from Previous Calculation

```
restart = true
```

Reads `out.scf.rho.hdf5` from a previous calculation to initialize the density. Greatly accelerates SCF convergence for:
- Similar structures
- Continuation after geometry optimization
- Testing different parameters

## Example: Metallic System (Aluminum)

```
# in.ctrl for Al
scf_max_iter = 60
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.3        # Low mixing for metal
scf_rho_mix_beta = 0.01

kpts_scheme = kmesh
ecut_wfc = 500
nband = 20                      # More bands for metal

xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin

temperature = 300               # Smearing for metal
smearing_scheme = mp2

save_rho = true
```

**in.kmesh**:
```
12 12 12
0 0 0
```

Dense k-mesh required for metals.

## Example: Magnetic System (Iron)

```
# in.ctrl for Fe
scf_max_iter = 100
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.2        # Low for magnetic system

kpts_scheme = kmesh
ecut_wfc = 600
nband = 20

xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
spin_scheme = collinear        # Spin-polarized

temperature = 300
smearing_scheme = mp2

save_rho = true
save_wfc = true
```

**in.spin**:
```
Fe1 2.0
```

## Output Interpretation

### SCF Iteration Output

```
        eps(eV)  Fermi(eV)           charge               Eharris(Ry)                  Escf(Ry)       dE(eV)
  1:   1.000E-2    6.656E0       8.000000E0         -1.567798E1                  -1.567481E1        4.3E-2
  ...
 16:  2.371E-10   6.641E0       8.000000E0         -1.568514E1                  -1.568514E1        6.9E-7
```

- Watch `dE(eV)` decrease toward `energy_epsilon`
- `charge` should equal the number of valence electrons
- Fermi energy is in eV

### Eigenvalues

```
kpoint-1 npws = 1363
  k_frac = [ 0.00000000, 0.00000000, 0.00000000 ]

    1             -5.713884     2.000000
    2              6.417600     2.000000
```

- Column 1: Band index
- Column 2: Eigenvalue (eV)
- Column 3: Occupation (0-2 for non-spin, 0-1 for spin-polarized)

### Total Energy

At the end of SCF:
```
Escf(Ry) = -15.68514277
```

Total energies are in Rydberg (1 Ry = 13.6057 eV).

## Troubleshooting

### SCF Not Converging

1. **Reduce mixing parameter**:
   ```
   scf_rho_mix_alpha = 0.1
   ```

2. **Switch to linear mixing**:
   ```
   scf_rho_mix_scheme = linear
   ```

3. **Increase history**:
   ```
   scf_rho_mix_history_steps = 8
   ```

4. **Increase k-points**: Some systems need dense k-meshes

5. **Increase smearing** (metals):
   ```
   temperature = 500
   ```

### Negative Eigenvalues

Check:
- Pseudopotential quality
- Energy cutoff adequacy
- Crystal structure validity

### Charge Not Conserved

If total charge deviates significantly from expected:
- Increase `ecut_wfc`
- Check pseudopotential files
- Verify atomic species in `in.crystal` match `in.pot`

## Best Practices

1. **Always test convergence**:
   - k-point mesh
   - Energy cutoff
   - Smearing width (for metals)

2. **Start coarse, refine later**:
   - Use 2×2×2 k-mesh for initial testing
   - Increase for production calculations

3. **Save output for later use**:
   ```
   save_rho = true
   save_wfc = true
   ```

4. **Monitor SCF iterations**:
   - Should converge in 10-30 iterations typically
   - If > 50 iterations, reduce mixing or check setup

---

**Previous**: [Getting Started](Getting-Started) | **Next**: [Band Structure](Band-Structure) | [Geometry Optimization](Geometry-Optimization)
