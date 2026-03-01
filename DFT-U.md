# DFT+U (Hubbard Corrections)

This guide explains how to perform DFT+U calculations in dftworks for treating strongly correlated electron systems.

## Overview

Standard DFT (LDA/GGA) often fails for systems with strongly correlated d or f electrons, such as:
- Transition metal oxides (NiO, FeO, etc.)
- Rare earth compounds
- Some transition metal complexes

The DFT+U method adds an on-site Hubbard U correction to improve the treatment of localized electrons.

## Theory Background

### The Hubbard Model

The DFT+U method adds a correction term to the DFT energy functional:

$$
E_{\mathrm{DFT}+U} = E_{\mathrm{DFT}} + E_U
$$

The Hubbard correction E_U penalizes fractional occupations of localized orbitals, encouraging integer occupations and reducing self-interaction error.

### Dudarev Formulation

dftworks implements the simplified Dudarev approach:

$$
E_U = \frac{U_{\mathrm{eff}}}{2} \sum_{I,\sigma} \operatorname{Tr}\left[\rho_{I,\sigma} \left(1 - \rho_{I,\sigma}\right)\right]
$$

where:
- U_eff = U - J (effective Hubbard parameter)
- ρ_Iσ is the occupation matrix for atom I and spin σ
- U is the Hubbard U parameter
- J is the exchange parameter

The Dudarev form depends only on $U_{\mathrm{eff}} = U - J$, not on $U$ and $J$ separately.

## Implementation in dftworks

### Projectors

dftworks uses **pseudo-atomic orbitals from pseudopotentials** (PP_CHI channels) as local projectors for the Hubbard correction.

Requirements:
- Pseudopotential must provide PP_CHI for the requested angular momentum channel
- Norm-conserving pseudopotentials typically include these channels

### Supported Features

- Non-spin-polarized calculations
- Collinear spin-polarized calculations
- **Not supported**: Non-collinear magnetism

## Basic Setup

### in.ctrl Parameters

Add these parameters to enable DFT+U:

```
# DFT+U parameters
hubbard_u_enabled = true
hubbard_species = Ni1
hubbard_l = 2         # Angular momentum: 0=s, 1=p, 2=d, 3=f
hubbard_u = 5.0       # Hubbard U (eV)
hubbard_j = 1.0       # Exchange J (eV)

# Standard DFT parameters
xc_scheme = pbe
spin_scheme = collinear  # Often needed for correlated systems
# ... other standard parameters
```

**Key parameters**:
- `hubbard_u_enabled`: Set to `true` to activate DFT+U
- `hubbard_species`: Atomic species label (must match `in.crystal` and `in.pot`)
- `hubbard_l`: Angular momentum quantum number (2 for d orbitals, 3 for f orbitals)
- `hubbard_u`: Hubbard U parameter in eV
- `hubbard_j`: Exchange parameter J in eV
- Effective U: $U_{\mathrm{eff}} = U - J$

### Species Label

The `hubbard_species` must exactly match the species label used in:
- `in.crystal` (atomic species)
- `in.pot` (pseudopotential mapping)

Example:
```
# in.crystal
Ni1 0.0 0.0 0.0

# in.pot
Ni1 Ni.upf

# in.ctrl
hubbard_species = Ni1
```

### Angular Momentum Channel

Choose `hubbard_l` based on the orbitals you want to correct:

| Value | Orbital | Typical Use |
|-------|---------|-------------|
| 0     | s       | Rare |
| 1     | p       | Oxygen 2p in some oxides |
| 2     | d       | Transition metal 3d/4d/5d |
| 3     | f       | Rare earth 4f/5f |

**Most common**: `hubbard_l = 2` for transition metal d orbitals.

## Complete Example: NiO

Nickel oxide (NiO) is a prototypical Mott insulator that requires DFT+U for correct band gap and magnetic properties.

### in.crystal

```
7.88 7.88 7.88
0.0  0.5  0.5 F F F
0.5  0.0  0.5 F F F
0.5  0.5  0.0 F F F
Ni1 0.0  0.0  0.0
Ni1 0.5  0.5  0.5
O1  0.25 0.25 0.25
O1  0.75 0.75 0.75
```

### in.pot

```
Ni1 Ni.pbe-n-kjpaw_psl.1.0.0.upf
O1  O.pbe-n-kjpaw_psl.1.0.0.upf
```

### in.ctrl

```
# DFT+U for Ni 3d orbitals
hubbard_u_enabled = true
hubbard_species = Ni1
hubbard_l = 2
hubbard_u = 5.5       # Typical value for NiO
hubbard_j = 0.8

# Spin polarization required for magnetic ordering
spin_scheme = collinear

# SCF parameters
scf_max_iter = 100      # May need more iterations
energy_epsilon = 1E-6
eigval_epsilon = 1E-6
scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.3  # Lower mixing for correlated systems

# Basis
kpts_scheme = kmesh
ecut_wfc = 600
nband = 40              # More bands for correlated systems

# XC functional
xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg

# Smearing
temperature = 300
smearing_scheme = mp2
```

### in.spin

Initial magnetic moments for Ni atoms:

```
Ni1 2.0
O1  0.0
```

### in.kmesh

```
6 6 6
0 0 0
```

### Run

```bash
pw > nio_dftu.out
```

## Choosing U and J Values

### Literature Values

Consult literature for your material:
- **NiO**: U ≈ 5-8 eV, J ≈ 0.8-1 eV
- **FeO**: U ≈ 4-6 eV
- **CeO₂**: U ≈ 5-6 eV (4f electrons)
- **CuO**: U ≈ 7-8 eV

### Linear Response Approach

U can be calculated self-consistently from constrained DFT linear response theory (not yet implemented in dftworks - use external tools or literature values).

### Empirical Fitting

Adjust U to reproduce experimental:
- Band gaps
- Magnetic moments
- Lattice parameters
- Formation energies

### Effective U

Remember that only U_eff = U - J matters in the Dudarev formulation. Often:
- Set J = 0 and use U_eff directly, or
- Use conventional U and J values from literature

## Convergence Considerations

### Mixing Parameters

DFT+U calculations can be harder to converge. Try:

```
scf_rho_mix_alpha = 0.1-0.3    # Lower mixing
scf_max_iter = 100-200         # More iterations
```

### Starting Configurations

For magnetic systems:
- Provide good initial magnetic moments in `in.spin`
- Consider different magnetic orderings (ferromagnetic, antiferromagnetic)

### Multiple Solutions

DFT+U can have multiple metastable solutions (different occupation patterns). To find the ground state:
- Try different initial magnetic configurations
- Compare total energies
- The lowest energy solution is the ground state

## Output Interpretation

### Energy Decomposition

The output shows the Hubbard energy contribution:

```
Energy components:
...
E_hubbard = XX.XXXXX Ry
```

This is added to the standard DFT energy.

### Occupation Matrices

For each Hubbard atom, occupation matrices are computed and can be analyzed to verify:
- Integer or near-integer occupations for localized orbitals
- Magnetic moments
- Orbital polarization

### Band Gap

DFT+U typically opens band gaps in Mott insulators. Check eigenvalues to verify the gap.

## Advanced Topics

### Multiple Hubbard Species

Currently, dftworks supports one Hubbard species per calculation. For multiple species (e.g., transition metal + oxygen), you must choose which to correct.

Typical choice: Correct the transition metal d orbitals.

### U for Oxygen p Orbitals

In some metal oxides, applying U to oxygen 2p orbitals improves results:

```
hubbard_species = O1
hubbard_l = 1          # p orbitals
hubbard_u = 5.0
hubbard_j = 0.0
```

### Fully Localized Limit (FLL) vs. Around Mean Field (AMF)

dftworks implements the Dudarev approach, which is a simplified version. More sophisticated double-counting corrections (FLL, AMF) are not separately available.

## Example: Testing DFT+U

A simple convergence test for a correlated system:

```bash
# Directory structure
test_dftu/
├── U0/    # Standard DFT (U=0)
├── U3/    # U_eff = 3 eV
├── U5/    # U_eff = 5 eV
└── U7/    # U_eff = 7 eV
```

For each directory, run with different U values and compare:
- Total energy
- Band gap
- Magnetic moments
- Lattice parameters (if relaxing)

Choose U that best matches experimental observables.

## Regression Testing

To verify the DFT+U implementation:

```bash
bash scripts/run_hubbard_u_regression.sh
```

This runs a test case and checks for:
- SCF convergence with U ≠ 0
- Non-zero Hubbard energy contribution

## Limitations

Current implementation limitations:
- Single Hubbard species per calculation
- No non-collinear spin support
- Pseudo-atomic projectors only (no maximally localized Wannier function projectors)

## Troubleshooting

### Pseudopotential Missing PP_CHI

Error: Pseudopotential doesn't have PP_CHI for requested l

Solution:
- Use a different pseudopotential that includes atomic wavefunctions
- Check pseudopotential documentation
- PAW or ultrasoft pseudopotentials may work better

### SCF Not Converging

DFT+U can make convergence harder:

1. Reduce mixing:
   ```
   scf_rho_mix_alpha = 0.1
   ```

2. Increase max iterations:
   ```
   scf_max_iter = 200
   ```

3. Try linear mixing:
   ```
   scf_rho_mix_scheme = linear
   ```

4. Check initial magnetic moments

### Unphysical Results

If results don't make sense:
- Verify U value is reasonable
- Check pseudopotential quality
- Ensure correct `hubbard_l` for target orbitals
- Try different initial magnetic configurations

## Best Practices

1. **Start with standard DFT**: Run without U to get a baseline

2. **Use literature values**: Don't guess U arbitrarily

3. **Test convergence**: Try several U values, plot band gap vs. U

4. **Spin polarization**: Most correlated systems need spin polarization

5. **Dense k-mesh**: Correlated systems may need denser k-points

6. **More bands**: Include more unoccupied bands than standard DFT

7. **Document your choice**: Always report U value in publications

## Further Reading

- V. I. Anisimov et al., PRB 44, 943 (1991) - Original DFT+U
- S. L. Dudarev et al., PRB 57, 1505 (1998) - Simplified approach
- H. J. Kulik et al., PRL 97, 103001 (2006) - Linear response U
- Literature for your specific material system

---

**Previous**: [Wannier90 Interface](Wannier90-Interface) | **Next**: [HSE06 Hybrid Functional](HSE06)
