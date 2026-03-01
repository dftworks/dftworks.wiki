# Theoretical Background

This page provides a brief overview of the theoretical foundations underlying dftworks. For more comprehensive treatments, please refer to standard DFT textbooks.

## Density Functional Theory (DFT)

Density Functional Theory is a quantum mechanical method for calculating the electronic structure of many-body systems. The key insight, formalized by the Hohenberg-Kohn theorems, is that the ground-state properties of a system are uniquely determined by the electron density n(r).

### Kohn-Sham Equations

The practical implementation of DFT uses the Kohn-Sham approach, which maps the interacting many-electron system to a system of non-interacting electrons moving in an effective potential:

$$
\left[-\frac{1}{2} \nabla^2 + V_{\mathrm{eff}}(r)\right] \psi_{n,\mathbf{k}}(r) = \varepsilon_{n,\mathbf{k}} \psi_{n,\mathbf{k}}(r)
$$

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

$$
\left| \Psi_{n,\mathbf{k}} \right\rangle = \sum_{\mathbf{G}} C_{n,\mathbf{k}}(\mathbf{G}) \left| \mathbf{k} + \mathbf{G} \right\rangle
$$

where:
- **k** is the Bloch wave vector
- **G** are reciprocal lattice vectors
- C_n,k(G) are expansion coefficients

### Plane Wave Function

Each plane wave is defined as:

$$
\left| \mathbf{k} + \mathbf{G} \right\rangle = \frac{1}{\sqrt{\Omega}} e^{i(\mathbf{k} + \mathbf{G}) \cdot \mathbf{r}}
$$

where Ω is the unit cell volume.

### Normalization Condition

Plane waves satisfy the orthonormality condition:

$$
\left\langle \mathbf{k} + \mathbf{G} \middle| \mathbf{k} + \mathbf{G}' \right\rangle_\Omega = \delta_{\mathbf{G},\mathbf{G}'}
$$

Specifically:

$$
\left\langle \mathbf{k} + \mathbf{G} \middle| \mathbf{k} + \mathbf{G} \right\rangle_\Omega
= \frac{1}{\Omega} \int_\Omega e^{-i(\mathbf{k}+\mathbf{G}) \cdot \mathbf{r}} e^{i(\mathbf{k}+\mathbf{G}) \cdot \mathbf{r}} d\mathbf{r}
= 1
$$

### Fast Fourier Transform (FFT)

The plane-wave basis enables efficient transformations between real and reciprocal space using FFT.

**Forward transform** (real → reciprocal):

$$
C_{n,\mathbf{k}}(\mathbf{G}) = \frac{1}{\sqrt{\Omega}} \int_\Omega u_{n,\mathbf{k}}(\mathbf{r}) e^{-i\mathbf{G}\cdot \mathbf{r}} d\mathbf{r}
$$

Discretized:

$$
C_{n,\mathbf{k}}(\mathbf{G}) = \frac{\sqrt{\Omega}}{N_{\mathrm{FFT}}} \sum_j u_{n,\mathbf{k}}(\mathbf{r}_j) e^{-i\mathbf{G}\cdot \mathbf{r}_j}
\quad\text{[FFT forward]}
$$

**Backward transform** (reciprocal → real):

$$
u_{n,\mathbf{k}}(\mathbf{r}) = \frac{1}{\sqrt{\Omega}} \sum_{\mathbf{G}} C_{n,\mathbf{k}}(\mathbf{G}) e^{i\mathbf{G}\cdot \mathbf{r}}
\quad\text{[FFT backward]}
$$

### Wavefunction Normalization

The Kohn-Sham orbitals are normalized such that:

$$
\int_\Omega |u_{n,\mathbf{k}}(\mathbf{r})|^2 d\mathbf{r} = \sum_{\mathbf{G}} |C_{n,\mathbf{k}}(\mathbf{G})|^2 = 1
$$

This condition ensures that the probability of finding the electron in the unit cell is unity.

### Energy Cutoff

The plane-wave basis is truncated by an energy cutoff E_cut:

$$
\frac{1}{2} |\mathbf{k} + \mathbf{G}|^2 \le E_{\text{cut}}
$$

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

$$
E_{\mathrm{xc}}^{\mathrm{HSE}} = \alpha E_{x}^{\mathrm{HF,SR}}(\omega) + (1 - \alpha) E_{x}^{\mathrm{PBE,SR}}(\omega) + E_{x}^{\mathrm{PBE,LR}}(\omega) + E_{c}^{\mathrm{PBE}}
$$

where $\alpha = 0.25$ and $\omega = 0.11\ \text{bohr}^{-1}$ for standard HSE06.

## Beyond Standard DFT

### DFT+U

For strongly correlated systems (transition metals, rare earths), an on-site Hubbard U correction can be added:

$$
E_{\mathrm{DFT}+U} = E_{\mathrm{DFT}} + \frac{U_{\mathrm{eff}}}{2} \sum_{I,\sigma} \operatorname{Tr}\left[\rho_{I,\sigma} \left(1 - \rho_{I,\sigma}\right)\right]
$$

where $U_{\mathrm{eff}} = U - J$ (Dudarev formulation).

### Van der Waals Corrections

Dispersion interactions can be included via various correction schemes.

---

**Next**: [Installation](Installation) | [Getting Started](Getting-Started)
