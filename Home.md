# Welcome to dftworks

**dftworks** is a plane-wave pseudopotential density functional theory (DFT) simulation package implemented in Rust, designed for efficient and accurate electronic structure calculations.

## Quick Navigation

### Getting Started
- **[Installation](Installation)** - Build and install dftworks
- **[Getting Started](Getting-Started)** - Your first DFT calculation
- **[Theory Background](Theory)** - DFT fundamentals and plane-wave basis

### Core Features
- **[SCF Calculations](SCF-Calculations)** - Self-consistent field calculations
- **[Band Structure](Band-Structure)** - Electronic band structure calculations
- **[Geometry Optimization](Geometry-Optimization)** - Structure relaxation with forces and stress
- **[Density of States](Density-of-States)** - DOS calculations and analysis

### Advanced Features
- **[Wannier90 Interface](Wannier90-Interface)** - Maximally localized Wannier functions
- **[DFT+U](DFT-U)** - Hubbard U corrections for correlated systems
- **[HSE06 Hybrid Functional](HSE06)** - Screened hybrid functional calculations
- **[Van der Waals](VdW-Corrections)** - Dispersion corrections
- **[Spin Polarization](Spin-Polarization)** - Collinear and non-collinear magnetism

### Workflow and Automation
- **[Workflow Tool (dwf)](Workflow-dwf)** - Automated calculation pipelines
- **[Input Files](Input-Files)** - Complete reference for input parameters

## Key Features

- **Modern Implementation**: Written in Rust for performance, safety, and maintainability
- **Plane-Wave Basis**: Efficient FFT-based methods with systematic convergence
- **Pseudopotentials**: Support for UPF format pseudopotentials
- **Parallel Computing**: MPI parallelization for large-scale calculations
- **Symmetry Detection**: Automatic symmetry analysis and exploitation
- **Flexible Workflows**: Command-line tools for complex calculation pipelines

## Example Capabilities

- Electronic structure of solids (metals, semiconductors, insulators)
- Geometry optimization (atomic positions and lattice parameters)
- Band structures and Fermi surfaces
- Density of states and projected DOS
- Wannier function construction
- Strongly correlated systems (DFT+U)
- Hybrid functional calculations

## Project Information

- **Repository**: [github.com/dftworks/dftworks](https://github.com/dftworks/dftworks)
- **License**: See LICENSE file in the repository
- **Language**: Rust

## Contributing

Contributions are welcome! Please refer to the main repository for contribution guidelines.
