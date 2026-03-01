# Theoretical Background

This page provides a brief overview of the theoretical foundations underlying dftworks. For more comprehensive treatments, please refer to standard DFT textbooks.

## Density Functional Theory (DFT)

Density Functional Theory is a quantum mechanical method for calculating the electronic structure of many-body systems. The key insight, formalized by the Hohenberg-Kohn theorems, is that the ground-state properties of a system are uniquely determined by the electron density n(r).

### Kohn-Sham Equations

The practical implementation of DFT uses the Kohn-Sham approach, which maps the interacting many-electron system to a system of non-interacting electrons moving in an effective potential:

$$
\left[-\frac{1}{2}\nabla^2 + V_{\text{eff}}(\vec{r})\right] \psi_{n\vec{k}}(\vec{r}) = \varepsilon_{n\vec{k}} \psi_{n\vec{k}}(\vec{r})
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
|\Psi_{n\vec{k}} \rangle = \sum_{\vec{G}} C_{n\vec{k}} (\vec{G}) |\vec{k} + \vec{G} \rangle
$$

where:
- $\vec{k}$ is the Bloch wave vector
- $\vec{G}$ are reciprocal lattice vectors
- $C_{n\vec{k}}(\vec{G})$ are expansion coefficients

### Plane Wave Function

Each plane wave is defined as:

$$
|\vec{k} + \vec{G} \rangle = \frac{1}{\sqrt{\Omega}} e^{i (\vec{k} + \vec{G}) \cdot \vec{r}}
$$

where $\Omega$ is the unit cell volume.

### Normalization Condition

Plane waves satisfy the orthonormality condition:

$$
\langle \vec{k} + \vec{G} | \vec{k} + \vec{G}' \rangle_{\Omega} = \delta_{\vec{G},\vec{G}'}
$$

Specifically:
$$
\langle \vec{k} + \vec{G} | \vec{k} + \vec{G} \rangle_{\Omega} = \frac{1}{\Omega} \int_{\Omega} e^{-i (\vec{k} + \vec{G}) \cdot \vec{r}} e^{i (\vec{k} + \vec{G}) \cdot \vec{r}} d\vec{r} = 1
$$

### Fast Fourier Transform (FFT)

The plane-wave basis enables efficient transformations between real and reciprocal space using FFT.

**Forward transform** (real → reciprocal):
$$
C_{n\vec{k}} (\vec{G}) = \frac{1}{\sqrt{\Omega}} \int_{\Omega} u_{n\vec{k}} (\vec{r}) e^{-i \vec{G} \cdot \vec{r}} d\vec{r}
$$

Discretized:
$$
C_{n\vec{k}} (\vec{G}) = \frac{\sqrt{\Omega}}{N_{\text{FFT}}} \sum_{j} u_{n\vec{k}} (\vec{r}_j) e^{-i \vec{G} \cdot \vec{r}_j}
$$

**Backward transform** (reciprocal → real):
$$
u_{n\vec{k}} (\vec{r}) = \frac{1}{\sqrt{\Omega}} \sum_{\vec{G}} C_{n\vec{k}} (\vec{G})  e^{i \vec{G} \cdot \vec{r}}
$$

### Wavefunction Normalization

The Kohn-Sham orbitals are normalized such that:

$$
\int_{\Omega} |u_{n\vec{k}} (\vec{r})|^2 d\vec{r} = \sum_{\vec{G}} |C_{n\vec{k}} (\vec{G})|^2 = 1
$$

This condition ensures that the probability of finding the electron in the unit cell is unity.

### Energy Cutoff

The plane-wave basis is truncated by an energy cutoff $E_{\text{cut}}$:

$$
\frac{1}{2}|\vec{k} + \vec{G}|^2 \leq E_{\text{cut}}
$$

Only plane waves with kinetic energy below this cutoff are included in the basis set. Convergence of results with respect to $E_{\text{cut}}$ must be verified.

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

For crystalline systems, electronic states are labeled by crystal momentum $\vec{k}$. The Brillouin zone is sampled using a discrete k-point mesh.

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

dftworks supports HSE06, a screened hybrid functional that includes a fraction of exact exchange.

## Beyond Standard DFT

### DFT+U

For strongly correlated systems (transition metals, rare earths), an on-site Hubbard U correction can be added.

### Van der Waals Corrections

Dispersion interactions can be included via various correction schemes.

---

**Next**: [Installation](Installation) | [Getting Started](Getting-Started)
