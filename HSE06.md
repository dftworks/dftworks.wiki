# HSE06 Hybrid Functional

This guide explains how to perform HSE06 screened hybrid functional calculations in dftworks for improved band gaps and electronic structure.

## Overview

Standard DFT functionals (LDA, GGA) systematically underestimate band gaps in semiconductors and insulators due to self-interaction error. Hybrid functionals that mix exact (Hartree-Fock) exchange with DFT exchange provide more accurate results.

HSE06 (Heyd-Scuseria-Ernzerhof 2006) is a screened hybrid functional that:
- Includes 25% exact exchange at short range
- Uses PBE for long-range exchange and all correlation
- Significantly improves band gaps compared to GGA
- Has reasonable computational cost (compared to full exact exchange)

## Theory Background

### HSE06 Functional

The HSE06 exchange-correlation functional is:

$$
E_{\mathrm{xc}}^{\mathrm{HSE}} = \alpha E_{x}^{\mathrm{HF,SR}}(\omega) + (1 - \alpha) E_{x}^{\mathrm{PBE,SR}}(\omega) + E_{x}^{\mathrm{PBE,LR}}(\omega) + E_{c}^{\mathrm{PBE}}
$$

where:
- $\alpha = 0.25$ (mixing parameter)
- $\omega = 0.11\ \text{bohr}^{-1}$ (screening parameter)
- SR/LR = short-range/long-range
- HF = Hartree-Fock (exact exchange)
- PBE = Perdew-Burke-Ernzerhof

The screening splits the Coulomb interaction into short-range and long-range parts, with exact exchange applied only to the short-range part. This dramatically reduces computational cost compared to full exact exchange.

## Current Implementation Status

### Supported Features

✅ Gamma-point only calculations (`nkpt = 1`, k = 0)
✅ SCF total energy
✅ Non-spin-polarized and spin-polarized
✅ Self-consistent electron density

### Limitations

⚠️ **Gamma-point only**: Currently restricted to Γ-point calculations
⚠️ **No forces/stress**: Force and stress contributions from exact exchange not yet implemented
⚠️ **No band structures**: k-point sampling limited to Γ-point

The current implementation is an MVP (minimum viable product) suitable for:
- Total energies at Γ-point
- Band gap estimation for small supercells
- Preliminary testing of hybrid functionals

## Basic Setup

### in.ctrl Parameters

```
# Hybrid functional
xc_scheme = hse06
hse06_alpha = 0.25     # Fraction of exact exchange (default 0.25)
hse06_omega = 0.11     # Screening parameter (default 0.11 bohr^-1)

# Must use gamma-point only
kpts_scheme = kmesh

# Standard parameters
scf_max_iter = 60
energy_epsilon = 1E-6
eigval_epsilon = 1E-6
scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.5   # May need lower mixing

ecut_wfc = 400
nband = 12                # Include more bands for gap
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin
```

### in.kmesh

**Must** be gamma-point only:

```
1 1 1
0 0 0
```

This generates only the Γ-point (k = 0).

## Complete Example: Silicon

HSE06 for silicon (diamond structure) at gamma-point.

### in.crystal

For Γ-point only, use a supercell to reduce k-point folding effects. Example for 2×2×2 supercell:

```
10.86 10.86 10.86
0.0 0.5 0.5 F F F
0.5 0.0 0.5 F F F
0.5 0.5 0.0 F F F
Si1 0.0   0.0   0.0
Si1 0.25  0.25  0.25
Si1 0.5   0.0   0.0
Si1 0.75  0.25  0.25
Si1 0.0   0.5   0.0
Si1 0.25  0.75  0.25
Si1 0.5   0.5   0.0
Si1 0.75  0.75  0.25
Si1 0.0   0.0   0.5
Si1 0.25  0.25  0.75
Si1 0.5   0.0   0.5
Si1 0.75  0.25  0.75
Si1 0.0   0.5   0.5
Si1 0.25  0.75  0.75
Si1 0.5   0.5   0.5
Si1 0.75  0.75  0.75
```

(This is 16 Si atoms in a 2×2×2 supercell)

For testing, you can use the primitive cell but results will have larger k-point sampling errors.

### in.ctrl

```
# HSE06 hybrid functional
xc_scheme = hse06
hse06_alpha = 0.25
hse06_omega = 0.11

# Gamma-point only
kpts_scheme = kmesh

# SCF parameters
scf_max_iter = 100        # Hybrids may need more iterations
scf_min_iter = 1
energy_epsilon = 1E-6
eigval_epsilon = 1E-6

# Mixing (may need adjustment)
scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.3   # Lower mixing for hybrid
scf_rho_mix_beta = 0.01

# Basis
ecut_wfc = 400
nband = 32                # More bands to see conduction bands

# Other settings
pot_scheme = upf
eigen_solver = pcg
spin_scheme = nonspin
temperature = 0
smearing_scheme = mp2
```

### in.kmesh

```
1 1 1
0 0 0
```

### in.pot

```
Si1 Si-sr.upf
```

### Run

```bash
pw > hse06.out
```

**Expected runtime**: HSE06 is significantly more expensive than GGA (typically 10-100× slower depending on system size).

## Output Analysis

### Total Energy

The output shows the total energy including exact exchange contribution:

```
Escf(Ry) = -XX.XXXXXX
```

This energy includes the hybrid functional correction.

### Band Gap

Examine the eigenvalues at the Γ-point:

```
kpoint-1 npws = XXXX
  k_frac = [ 0.00000000, 0.00000000, 0.00000000 ]

    1             -XX.XXXX     2.000000    # Highest valence
    2              YY.YYYY     2.000000
    3              ZZ.ZZZZ     2.000000
    4              WW.WWWW     2.000000
    5              AA.AAAA     0.000000    # Lowest conduction
```

The band gap is the difference between the highest occupied (occupation = 2.0) and lowest unoccupied (occupation = 0.0) states.

For silicon:
- **GGA (PBE)**: ~0.6 eV (too small)
- **HSE06**: ~1.2 eV (closer to experimental 1.17 eV)

## Parameters

### hse06_alpha

```
hse06_alpha = 0.25
```

The fraction of exact exchange. Standard value is 0.25 (25%).

- Larger α: Larger band gaps
- Smaller α: Smaller band gaps, closer to PBE

Typical range: 0.20-0.30

### hse06_omega

```
hse06_omega = 0.11
```

The screening parameter in bohr⁻¹. Standard HSE06 value is 0.11.

- Larger ω: More short-range, less long-range (cheaper)
- Smaller ω: More long-range (more expensive)

Standard value (0.11) is typically not changed unless you have specific reasons.

## Computational Cost

HSE06 is expensive:

**Scaling**: Roughly O(N⁴) for small systems (due to exact exchange), compared to O(N³) for GGA.

**Time**: Expect 10-100× longer than GGA depending on:
- System size (number of electrons)
- Number of bands
- Convergence settings

**Memory**: Higher memory usage due to storage of exchange integrals.

### Cost Reduction Strategies

1. **Use small systems**: Start with small unit cells or molecules

2. **Reduce bands**: Only compute bands you need
   ```
   nband = n_electrons/2 + 10
   ```

3. **Coarser cutoff**: Test if slightly lower cutoff acceptable
   ```
   ecut_wfc = 400    # vs. 600 for GGA
   ```

4. **Use PBE for relaxation**: Relax geometry with GGA, then do single-point HSE06

## Comparison: GGA vs. HSE06

### Workflow

1. **GGA calculation** (fast, for geometry):
   ```
   xc_scheme = pbe
   ```

2. **HSE06 calculation** (accurate gap, using GGA geometry):
   ```
   xc_scheme = hse06
   # Use optimized structure from GGA
   ```

### Band Gap Comparison

Typical improvements for semiconductors:

| Material | Expt. (eV) | GGA (eV) | HSE06 (eV) |
|----------|------------|----------|------------|
| Si       | 1.17       | ~0.6     | ~1.2       |
| GaAs     | 1.42       | ~0.5     | ~1.3       |
| ZnO      | 3.4        | ~0.8     | ~3.0       |
| Diamond  | 5.5        | ~4.1     | ~5.2       |

HSE06 significantly improves band gaps but may still underestimate slightly.

## Convergence Tips

### SCF Convergence

HSE06 can be harder to converge:

1. **Lower mixing**:
   ```
   scf_rho_mix_alpha = 0.2-0.3
   ```

2. **More iterations**:
   ```
   scf_max_iter = 100-200
   ```

3. **Start from GGA density**:
   - Run GGA with `save_rho = true`
   - Use `restart = true` in HSE06 calculation

4. **Linear mixing** if Broyden fails:
   ```
   scf_rho_mix_scheme = linear
   ```

## Limitations and Workarounds

### Gamma-Point Only

Current limitation: Only Γ-point implemented.

**Workarounds**:

1. **Use supercells**: A 2×2×2 supercell folds k-points to Γ
   - Primitive cell k=(0.5,0,0) → Supercell k=(0,0,0)
   - More expensive but allows Γ-point HSE06

2. **Wait for k-point implementation**: Future versions will support full k-point sampling

3. **Hybrid + Wannier**: Use Wannier interpolation after Γ-point HSE06 (advanced)

### No Forces

Cannot optimize geometry with HSE06 currently.

**Workaround**: Optimize with GGA, then single-point HSE06:

```bash
# Step 1: Relax with GGA
cd gga_relax
# in.ctrl: xc_scheme = pbe, geom_optim_cell = true
pw > relax.out
cp out.crystal ../hse06/in.crystal

# Step 2: HSE06 single-point
cd ../hse06
# in.ctrl: xc_scheme = hse06
pw > hse06.out
```

## Regression Testing

To test the HSE06 implementation:

```bash
bash scripts/run_hse06_regression.sh
```

This verifies:
- SCF converges with HSE06
- Band gap is larger than GGA

## Advanced: Tuning α

For some applications, tuning α improves results:

### Band Gap Tuning

Adjust α to match experimental band gap:

1. Run HSE06 with different α:
   - α = 0.20
   - α = 0.25 (standard)
   - α = 0.30

2. Plot band gap vs. α

3. Choose α that matches experiment

### Dielectric Constant Tuning

Some studies tune α to reproduce experimental dielectric constants. This is material-specific.

## When to Use HSE06

### Good Use Cases

✅ Accurate band gaps for semiconductors/insulators
✅ Formation energies of defects
✅ Optical properties (gaps)
✅ Small molecules and clusters

### Not Ideal

❌ Large systems (too expensive)
❌ Metals (use GGA)
❌ Geometry optimization (not implemented yet)
❌ High-throughput screening (too slow)

## Troubleshooting

### SCF Not Converging

1. Reduce mixing:
   ```
   scf_rho_mix_alpha = 0.1
   ```

2. Start from GGA:
   ```
   restart = true
   # Link out.scf.rho.hdf5 from GGA calculation
   ```

3. More SCF iterations:
   ```
   scf_max_iter = 200
   ```

### Very Slow

Expected for HSE06. To speed up:
- Use smaller systems
- Reduce nband
- Lower ecut_wfc (test convergence)

### Memory Errors

HSE06 uses more memory. Try:
- Reduce system size
- Reduce nband
- Use more nodes (if running in parallel)

## Future Developments

Planned extensions (not yet available):
- Full k-point sampling
- Forces and stress for geometry optimization
- Parallelization optimizations

## Best Practices

1. **Start with GGA**: Always run GGA first (geometry, testing)

2. **Use supercells for Γ-point**: Reduce k-sampling errors

3. **Test convergence**: Especially nband and ecut_wfc

4. **Document your approach**: Report α, ω values in publications

5. **Compare to GGA**: Show both GGA and HSE06 results

6. **Be patient**: HSE06 takes time - plan accordingly

## Further Reading

- J. Heyd et al., J. Chem. Phys. 118, 8207 (2003) - HSE functional
- J. Heyd et al., J. Chem. Phys. 124, 219906 (2006) - HSE06 parameters
- A. V. Krukau et al., J. Chem. Phys. 125, 224106 (2006) - Implementation
- F. Tran and P. Blaha, PRL 102, 226401 (2009) - Band gap benchmark

---

**Previous**: [DFT+U](DFT-U) | **Next**: [Workflow (dwf)](Workflow-dwf)
