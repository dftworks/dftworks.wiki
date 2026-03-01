# Installation Guide

This page provides instructions for installing and building dftworks on your system.

## Prerequisites

### Operating System

dftworks is developed and tested on:
- macOS
- Linux
- Other Unix-like operating systems

### Required Software

1. **Rust toolchain** (version 1.70 or later recommended)
2. **C/C++ compiler** (for building dependencies)
3. **Git** (for downloading the source code)

### Required Libraries

The following numerical libraries must be installed on your system:

- **LAPACK**: Linear algebra package
- **BLAS**: Basic linear algebra subprograms
- **FFTW**: Fast Fourier Transform library (version 3.x)

### Optional Dependencies

- **HDF5** (version 1.10): Required for wavefunction I/O and Wannier90 interface
- **MPI**: For parallel calculations (OpenMPI or MPICH)
- **Wannier90**: For Wannier function analysis

## Installation Steps

### 1. Install Rust

If you haven't already installed Rust, run the following command and follow the on-screen instructions:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

This will install the Rust compiler (`rustc`), package manager (`cargo`), and other development tools to `~/.cargo/bin`.

Add the Rust binaries to your PATH by adding this line to your `~/.bash_profile` (or `~/.zshrc` for zsh):

```bash
export PATH=~/.cargo/bin:$PATH
```

Then reload your profile:

```bash
source ~/.bash_profile  # or source ~/.zshrc
```

Verify the installation:

```bash
rustc --version
cargo --version
```

### 2. Install System Libraries

The installation method depends on your operating system.

#### macOS (using Homebrew)

```bash
brew install lapack openblas fftw hdf5
```

For MPI support:
```bash
brew install open-mpi
```

#### Ubuntu/Debian

```bash
sudo apt-get update
sudo apt-get install liblapack-dev libblas-dev libfftw3-dev libhdf5-dev
```

For MPI support:
```bash
sudo apt-get install libopenmpi-dev openmpi-bin
```

#### Fedora/RHEL/CentOS

```bash
sudo dnf install lapack-devel blas-devel fftw-devel hdf5-devel
```

For MPI support:
```bash
sudo dnf install openmpi-devel
```

### 3. Download dftworks

Clone the repository from GitHub:

```bash
git clone https://github.com/dftworks/dftworks.git
cd dftworks
```

### 4. Build dftworks

Build the code in release mode for optimal performance:

```bash
cargo build --release
```

This command will:
- Download and compile all Rust dependencies
- Compile the dftworks source code
- Generate the executable `pw` in `target/release/`
- Build additional tools like `dwf` (workflow manager) and Wannier90 utilities

The first build may take several minutes as Cargo downloads and compiles dependencies.

### 5. Verify Installation

Test the installation by running a simple example:

```bash
cd test_example/si-oncv/scf
../../../target/release/pw
```

If successful, you should see output showing the SCF iteration progress and final results.

## Docker Installation (Alternative)

For a reproducible build environment, you can use Docker:

### Build Docker Image

```bash
just docker-build
```

### Run dftworks in Docker

```bash
just docker-run
```

Note: You need to have Docker installed and the `just` command runner.

## Setting Up Your Environment

### Adding pw to PATH

For convenience, add the dftworks executable to your PATH:

```bash
export PATH=/path/to/dftworks/target/release:$PATH
```

Add this line to your `~/.bash_profile` or `~/.zshrc` to make it permanent.

### Environment Variables

Some users may need to set library paths:

```bash
export LD_LIBRARY_PATH=/path/to/libs:$LD_LIBRARY_PATH  # Linux
export DYLD_LIBRARY_PATH=/path/to/libs:$DYLD_LIBRARY_PATH  # macOS
```

## Parallel Builds

To speed up compilation, use parallel builds:

```bash
cargo build --release -j 8  # Use 8 parallel jobs
```

## Updating dftworks

To update to the latest version:

```bash
cd dftworks
git pull
cargo build --release
```

## Troubleshooting

### FFTW Not Found

If the build fails to find FFTW, you may need to set the `FFTW_DIR` environment variable:

```bash
export FFTW_DIR=/path/to/fftw
cargo build --release
```

### HDF5 Version Issues

dftworks requires HDF5 1.10. If you have multiple versions installed, you may need to specify the correct one:

```bash
export HDF5_DIR=/path/to/hdf5-1.10
cargo build --release
```

### MPI Compiler Issues

If you encounter MPI-related build errors, ensure that your MPI implementation is properly installed and that `mpicc` is in your PATH.

### Linker Errors

On some systems, you may need to explicitly link against additional libraries. Edit `~/.cargo/config.toml` if needed.

## Verifying Your Installation

Run the regression tests to ensure everything works correctly:

```bash
bash scripts/run_phase12_regression.sh
```

## Next Steps

Once installation is complete, proceed to:
- **[Getting Started](Getting-Started)**: Run your first calculation
- **[Input Files](Input-Files)**: Learn about input file format
- **[SCF Calculations](SCF-Calculations)**: Detailed SCF calculation guide

---

**Previous**: [Theory](Theory) | **Next**: [Getting Started](Getting-Started)
