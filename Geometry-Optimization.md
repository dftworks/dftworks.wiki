# Geometry Optimization

This guide covers structural relaxation in dftworks, including optimization of atomic positions, lattice parameters, and cell shape.

## Overview

Geometry optimization finds the minimum energy configuration of a system by:
- **Atomic relaxation**: Optimizing atomic positions (forces → 0)
- **Cell relaxation**: Optimizing lattice vectors (stress → 0)
- **Combined relaxation**: Optimizing both atoms and lattice simultaneously

## Basic Setup

### Atomic Position Relaxation

To relax only atomic positions:

```
# in.ctrl
geom_optim_cell = false           # Don't optimize lattice
geom_optim_scheme = diis          # Optimization algorithm
geom_optim_max_steps = 50         # Maximum optimization steps
geom_optim_alpha = 0.7            # Step size parameter
geom_optim_force_tolerance = 0.01 # Convergence criterion (eV/Å)

# Standard SCF parameters
scf_max_iter = 60
energy_epsilon = 1E-6
eigval_epsilon = 1E-6
# ... other SCF settings
```

### Cell + Atomic Relaxation

To optimize both lattice and atomic positions:

```
geom_optim_cell = true             # Optimize lattice
geom_optim_scheme = diis
geom_optim_max_steps = 20
geom_optim_alpha = 0.7
geom_optim_force_tolerance = 0.01  # Force convergence (eV/Å)
geom_optim_stress_tolerance = 0.05 # Stress convergence (kbar)
```

### in.crystal: Optimization Flags

The `in.crystal` file specifies which lattice components can be optimized:

```
5.43 5.43 5.43
0.0 0.5 0.5 F F F    # Lattice vector a: optimization flags (x,y,z)
0.5 0.0 0.5 F F F    # Lattice vector b
0.5 0.5 0.0 F F F    # Lattice vector c
Si1 0.0  0.0  0.0    # Atom 1 (at special position, won't move)
Si1 0.25 0.25 0.25   # Atom 2
```

**Optimization flags** (for each lattice vector component):
- `F` = Fixed (don't optimize)
- `T` = Free (optimize this component)

**Example: Optimize only lattice constant (cubic constraint)**
```
5.43 5.43 5.43
0.0 0.5 0.5 F T T
0.5 0.0 0.5 T F T
0.5 0.5 0.0 T T F
```

**Example: Optimize all lattice components (full cell relaxation)**
```
5.43 5.43 5.43
0.0 0.5 0.5 T T T
0.5 0.0 0.5 T T T
0.5 0.5 0.0 T T T
```

## Optimization Algorithms

### DIIS (Direct Inversion in Iterative Subspace)

```
geom_optim_scheme = diis
geom_optim_history_steps = 4
geom_optim_alpha = 0.7
```

DIIS is the recommended algorithm:
- Uses history of previous steps
- Good convergence for most systems
- `geom_optim_history_steps`: Number of previous steps to use (typically 3-5)
- `geom_optim_alpha`: Mixing parameter (0.5-0.8)

### FIRE (Fast Inertial Relaxation Engine)

```
geom_optim_scheme = fire
geom_optim_alpha = 0.7
```

FIRE can be faster for some systems but is less robust.

## Convergence Criteria

### Force Tolerance

```
geom_optim_force_tolerance = 0.01    # eV/Å
```

Optimization converges when the maximum force component is below this threshold.

Typical values:
- Rough relaxation: 0.05 eV/Å
- Standard: 0.01 eV/Å
- High precision: 0.001 eV/Å

### Stress Tolerance

```
geom_optim_stress_tolerance = 0.05   # kbar
```

For cell optimization, stress tensor components must be below this threshold.

Typical values:
- Standard: 0.05-0.1 kbar
- High precision: 0.01 kbar

Note: 1 kbar = 0.1 GPa

### Maximum Steps

```
geom_optim_max_steps = 50
```

Maximum number of geometry optimization steps. If not converged, calculation stops with a warning.

## Output and Monitoring

### During Optimization

Each geometry step shows:

```
#step: geom-1

        eps(eV)  Fermi(eV)           charge               Eharris(Ry)                  Escf(Ry)       dE(eV)
  1:   1.000E-2    6.656E0       8.000000E0         -1.567798E1                  -1.567481E1        4.3E-2
  ...
 16:  2.371E-10   6.641E0       8.000000E0         -1.568514E1                  -1.568514E1        6.9E-7

 scf_convergence_success

---------------- total-force (cartesian) (eV/A) ----------------
  1   Si1  :        -0.052341         0.031245        -0.012456
  2   Si1  :         0.048765        -0.029871         0.011234

------------------------------------ stress (kbar) -------------------------------------
  total
            |            2.345           -0.123            -0.045   |
            |           -0.124            2.341             0.156   |
            |           -0.046             0.155             2.348   |
```

Then atoms/lattice are updated, and the next geometry step begins.

### Convergence

When converged:

```
geom_convergence_success
```

Or if max steps reached:

```
geom_exit_max_steps_reached : 20
```

### Output Files

- `out.crystal`: Final optimized structure
- Terminal output: Complete trajectory of forces, stresses, energies
- `out.relax`: Full optimization history (if generated)

### out.crystal Format

After optimization, `out.crystal` contains the optimized structure:

```
5.431234 5.431234 5.431234
0.0000 0.5001 0.5001 F T T
0.5001 0.0000 0.5001 T F T
0.5001 0.5001 0.0000 T T F
Si1 -0.0001234 -0.0001123 -0.0001245
Si1  0.2501234  0.2501123  0.2501245
```

You can copy this to `in.crystal` for subsequent calculations.

## Complete Example: Silicon Cell Relaxation

### in.crystal

```
5.43 5.43 5.43
0.0 0.5 0.5 F T T
0.5 0.0 0.5 T F T
0.5 0.5 0.0 T T F
Si1 0.0  0.0  0.0
Si1 0.25 0.25 0.25
```

### in.ctrl

```
# Geometry optimization
geom_optim_cell = true
geom_optim_scheme = diis
geom_optim_max_steps = 20
geom_optim_history_steps = 4
geom_optim_alpha = 0.7
geom_optim_force_tolerance = 0.01
geom_optim_stress_tolerance = 0.05

# SCF parameters
scf_max_iter = 60
scf_min_iter = 1
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.8
scf_rho_mix_beta = 0.01
scf_rho_mix_history_steps = 4

# Basis and k-points
kpts_scheme = kmesh
ecut_wfc = 600          # Higher cutoff for accurate forces
nband = 8

# XC and solver
xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin

temperature = 0
smearing_scheme = mp2
```

### in.kmesh

```
6 6 6    # Dense mesh for accurate forces/stress
0 0 0
```

### Run

```bash
pw > relax.out
```

Monitor the forces and stress at each geometry step. The calculation stops when both force and stress criteria are satisfied.

## Advanced Topics

### Variable Cell Relaxation

For non-cubic cells, you may want to optimize only certain lattice parameters:

**Example: Hexagonal cell (optimize a and c, keep angles fixed)**
```
3.0 3.0 5.0
1.0  0.0  0.0 T F F    # Optimize a only
-0.5 0.866 0.0 F T F   # Optimize perpendicular component
0.0  0.0  1.0 F F T    # Optimize c only
```

### Constraints

Atoms at high-symmetry positions (like Si at origin in diamond structure) are automatically fixed by symmetry. No special flags needed.

### Restarting from Previous Relaxation

To continue a relaxation:

1. Copy `out.crystal` to `in.crystal`
2. Optionally set `restart = true` in `in.ctrl` to reuse density
3. Run again

### Symmetry Considerations

```
symmetry = true
```

When symmetry is enabled, dftworks:
- Detects crystal symmetry
- Applies symmetry constraints during optimization
- Symmetrizes forces and stress
- Can significantly speed up calculations

See the symmetry-enabled example in `test_example/si-oncv/symmetry-enabled`.

## Convergence Parameters

### k-point Convergence

Forces and stress require well-converged k-points. Use denser meshes than for total energy:

- **Energy**: 4×4×4 may suffice
- **Forces**: 6×6×6 or 8×8×8 recommended
- **Stress**: 8×8×8 or denser

### Energy Cutoff

Forces are more sensitive to cutoff than total energy. Use:

```
ecut_wfc = 600-800   # Higher than typical SCF
```

Test convergence of forces with respect to cutoff.

### SCF Convergence

Tight SCF convergence is essential for accurate forces:

```
energy_epsilon = 1E-6
eigval_epsilon = 1E-6
```

Looser SCF tolerance can cause spurious forces and slow geometry convergence.

## Troubleshooting

### Optimization Not Converging

1. **Reduce step size**:
   ```
   geom_optim_alpha = 0.3
   ```

2. **Tighten SCF convergence**:
   ```
   energy_epsilon = 1E-7
   eigval_epsilon = 1E-7
   ```

3. **Increase k-points**: Forces may not be converged

4. **Increase energy cutoff**:
   ```
   ecut_wfc = 800
   ```

5. **Check crystal structure**: Ensure reasonable starting structure

### Large Initial Forces

If initial forces are very large (> 1 eV/Å):
- Starting structure may be unrealistic
- Consider pre-relaxing with a cheaper method
- Reduce `geom_optim_alpha` significantly (0.1-0.3)

### Oscillating Relaxation

Forces or stress oscillate without converging:
- Reduce `geom_optim_alpha`
- Tighten SCF convergence
- Increase k-point density

### Stress Not Converging

Cell relaxation harder than atomic:
- Use denser k-points (12×12×12 or more)
- Higher `ecut_wfc`
- Smaller `geom_optim_stress_tolerance` may be needed for some systems

## Best Practices

1. **Always converge k-points and cutoffs** before production relaxations

2. **Use dense k-meshes** for forces and stress:
   - Minimum 6×6×6
   - Preferably 8×8×8 or denser

3. **Start with atomic relaxation** if both cell and atoms need optimization:
   - First: Fix cell, relax atoms
   - Second: Relax both

4. **Monitor the trajectory**:
   - Energy should decrease monotonically (mostly)
   - Forces/stress should decrease toward zero

5. **Save final structure**:
   ```bash
   cp out.crystal relaxed_structure.crystal
   ```

6. **Verify the result**: After relaxation, check that:
   - Forces < tolerance
   - Stress < tolerance
   - Structure is physically reasonable

---

**Previous**: [Band Structure](Band-Structure) | **Next**: [Wannier90 Interface](Wannier90-Interface)
