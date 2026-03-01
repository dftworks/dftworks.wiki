# Theoretical Background

This page provides a brief overview of the theoretical foundations underlying dftworks. For more comprehensive treatments, please refer to standard DFT textbooks.

## Density Functional Theory (DFT)

Density Functional Theory is a quantum mechanical method for calculating the electronic structure of many-body systems. The key insight, formalized by the Hohenberg-Kohn theorems, is that the ground-state properties of a system are uniquely determined by the electron density n(r).

### Kohn-Sham Equations

The practical implementation of DFT uses the Kohn-Sham approach, which maps the interacting many-electron system to a system of non-interacting electrons moving in an effective potential:

```
[-1/2 ∇² + V_eff(r)] ψ_n,k(r) = ε_n,k ψ_n,k(r)
```

The effective potential includes:
- External potential (electron-ion interaction)
- Hartree potential (classical electron-electron repulsion)
- Exchange-correlation potential (quantum many-body effects)

### Self-Consistent Field (SCF)

The Kohn-Sham equations must be solved self-consistently:
1. Start with an initial guess for the electron density
2. Construct the effective potential
3. Solve the Kohn-Sham equations for the wavefunctions
4. Calculate the new electron density
5. Mix old and new densities
6. Repeat until convergence

## Plane Wave Basis Functions

dftworks uses a plane-wave basis set to expand the electronic wavefunctions. This choice is particularly well-suited for systems with periodic boundary conditions.

### Plane Wave Basis Expansion

The Kohn-Sham orbitals are expanded in a plane-wave basis:

```
|Ψ_n,k⟩ = Σ_G C_n,k(G) |k + G⟩
```

where:
- **k** is the Bloch wave vector
- **G** are reciprocal lattice vectors
- C_n,k(G) are expansion coefficients

### Plane Wave Function

Each plane wave is defined as:

```
|k + G⟩ = (1/√Ω) exp[i(k + G)·r]
```

where Ω is the unit cell volume.

### Normalization Condition

Plane waves satisfy the orthonormality condition:

```
⟨k + G | k + G'⟩_Ω = δ_G,G'
```

Specifically:

```
⟨k + G | k + G⟩_Ω = (1/Ω) ∫_Ω exp[-i(k+G)·r] exp[i(k+G)·r] dr = 1
```

### Fast Fourier Transform (FFT)

The plane-wave basis enables efficient transformations between real and reciprocal space using FFT.

**Forward transform** (real → reciprocal):

```
C_n,k(G) = (1/√Ω) ∫_Ω u_n,k(r) exp(-iG·r) dr
```

Discretized:

```
C_n,k(G) = (√Ω/N_FFT) Σ_j u_n,k(r_j) exp(-iG·r_j)    [FFT forward]
```

**Backward transform** (reciprocal → real):

```
u_n,k(r) = (1/√Ω) Σ_G C_n,k(G) exp(iG·r)    [FFT backward]
```

### Wavefunction Normalization

The Kohn-Sham orbitals are normalized such that:

```
∫_Ω |u_n,k(r)|² dr = Σ_G |C_n,k(G)|² = 1
```

This condition ensures that the probability of finding the electron in the unit cell is unity.

### Energy Cutoff

The plane-wave basis is truncated by an energy cutoff E_cut:

```
(1/2)|k + G|² ≤ E_cut
```

Only plane waves with kinetic energy below this cutoff are included in the basis set. Convergence of results with respect to E_cut must be verified.

Typical cutoffs:
- Light elements (H, C, N, O): 400-600 Ry
- Medium elements (Si, Al): 400-800 Ry
- Heavy elements: Check pseudopotential documentation

## Pseudopotentials

Because plane waves describe smooth functions poorly, all-electron calculations would require prohibitively large basis sets. dftworks uses the pseudopotential approximation.

### Pseudopotential Concept

The pseudopotential approach:
- Replaces the strong ionic potential and tightly-bound core electrons with a weaker effective potential
- Allows using a much smaller plane-wave basis set
- Preserves the valence electron wavefunctions and energies outside a core region

### Norm-Conserving Pseudopotentials

dftworks supports norm-conserving pseudopotentials in UPF format. Key properties:
- Pseudo and all-electron valence eigenvalues match
- Pseudo and all-electron wavefunctions match beyond a cutoff radius
- Integrated charge (norm) is conserved

## Brillouin Zone Sampling

For crystalline systems, electronic states are labeled by crystal momentum **k**. The Brillouin zone is sampled using a discrete k-point mesh.

### k-point Meshes

Common schemes include:
- Monkhorst-Pack grids: uniform sampling of the Brillouin zone
- High-symmetry line paths: for band structure calculations

Convergence with respect to k-point density must be verified.

### Smearing Methods

For metals, fractional occupations are needed near the Fermi level. dftworks supports:
- Methfessel-Paxton smearing
- Gaussian smearing
- Fermi-Dirac smearing (finite temperature)

## Exchange-Correlation Functionals

The exchange-correlation (XC) functional is the only approximate component of Kohn-Sham DFT.

### Local Density Approximation (LDA)

The XC energy depends only on the local density.

### Generalized Gradient Approximation (GGA)

The XC energy depends on the density and its gradient. Common GGA functionals include:
- PBE (Perdew-Burke-Ernzerhof)
- PW91
- BLYP

### Hybrid Functionals

dftworks supports HSE06, a screened hybrid functional that includes a fraction of exact exchange:

```
E_xc^HSE = α E_x^HF,SR(ω) + (1-α) E_x^PBE,SR(ω) + E_x^PBE,LR(ω) + E_c^PBE
```

where α = 0.25 and ω = 0.11 bohr⁻¹ for standard HSE06.

## Beyond Standard DFT

### DFT+U

For strongly correlated systems (transition metals, rare earths), an on-site Hubbard U correction can be added:

```
E_DFT+U = E_DFT + (U_eff/2) Σ_I,σ Tr[ρ_I,σ (1 - ρ_I,σ)]
```

where U_eff = U - J (Dudarev formulation).

### Van der Waals Corrections

Dispersion interactions can be included via various correction schemes.

---

**Next**: [Installation](Installation) | [Getting Started](Getting-Started)
