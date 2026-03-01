# Workflow Tool (dwf)

This guide explains how to use the `dwf` (dftworks workflow) tool for automating complex multi-stage calculations.

## Overview

The `dwf` tool is a lightweight workflow wrapper that orchestrates common calculation sequences:
- **SCF** → **NSCF** → **Bands** → **Wannier90**

It handles:
- Directory structure management
- File staging between calculation steps
- Automatic restart from previous stages
- Property extraction and analysis
- Standardized output formats

## Installation

The `dwf` tool is built as part of dftworks:

```bash
cargo build --release
```

The executable is located at:
```
target/release/dwf
```

Add to PATH for convenience:
```bash
export PATH=/path/to/dftworks/target/release:$PATH
```

## Basic Usage

### Help

```bash
dwf help
```

Or using cargo:

```bash
cargo run -p workflow --bin dwf -- help
```

### Available Commands

```bash
dwf validate <case_dir> [--config <yaml>]
dwf run scf <case_dir>
dwf run nscf <case_dir> --from scf:latest
dwf run bands <case_dir> --from latest
dwf run wannier <case_dir> --from latest
dwf run pipeline <case_dir> [--stages scf,nscf,bands,wannier]
dwf status <case_dir> [--config <yaml>]
dwf properties <run_dir> <scf|nscf|bands> [options]
```

## Directory Structure

`dwf` expects a standardized directory layout:

```
<case_dir>/
  dwf.yaml                    # Optional configuration file
  common/
    in.crystal                # Crystal structure
    in.pot                    # Pseudopotential mapping
    in.spin                   # Spin configuration (if needed)
  scf/
    in.ctrl                   # SCF control parameters
    in.kmesh                  # SCF k-mesh
  nscf/
    in.ctrl                   # NSCF control parameters
    in.kmesh                  # NSCF k-mesh (denser)
  bands/
    in.ctrl                   # Bands control parameters
    in.kline                  # Band structure path
  wannier/
    in.ctrl                   # Wannier control parameters
    in.kmesh                  # Wannier k-mesh
    in.proj                   # Wannier projectors (optional)
```

### Common Directory

The `common/` directory contains files shared across all stages:
- `in.crystal`: Crystal structure
- `in.pot`: Pseudopotential mapping
- `in.spin`: Magnetic moments (for spin-polarized)

These files are automatically linked into stage directories when running.

### Stage Directories

Each calculation stage (`scf/`, `nscf/`, `bands/`, `wannier/`) contains:
- `in.ctrl`: Stage-specific control parameters
- k-point specification (`in.kmesh` or `in.kline`)

## Running Calculations

### Validate Setup

Before running, validate the directory structure:

```bash
dwf validate my_calculation
```

This checks:
- Required directories exist
- Input files are present
- Configuration is valid

### Run SCF

```bash
dwf run scf my_calculation
```

This:
1. Creates a run directory with timestamp (e.g., `scf/run-2024-03-01-120000/`)
2. Links common files
3. Copies stage input files
4. Runs `pw`
5. Extracts properties to `properties/` subdirectory

### Run NSCF

```bash
dwf run nscf my_calculation --from scf:latest
```

This:
1. Creates `nscf/run-<timestamp>/`
2. Links common files
3. Links charge density from specified SCF run
4. Runs NSCF calculation
5. Extracts DOS, band gap, Fermi level, etc.

**--from options**:
- `scf:latest`: Use most recent SCF run
- `scf:run-<timestamp>`: Use specific SCF run

### Run Band Structure

```bash
dwf run bands my_calculation --from latest
```

Links density from most recent available run (NSCF or SCF).

### Run Wannier90

```bash
dwf run wannier my_calculation --from latest
```

If `wannier/in.proj` exists, `dwf` automatically injects projections into generated `.win` files.

**in.proj example**:
```
Si1:sp3
```

### Run Full Pipeline

Execute all stages sequentially:

```bash
dwf run pipeline my_calculation
```

Or specify stages:

```bash
dwf run pipeline my_calculation --stages scf,nscf,bands
```

Default order: `scf → nscf → bands → wannier`

## Configuration File (dwf.yaml)

Optional YAML configuration for customization:

```yaml
common_dir: common

stages:
  scf:
    dir: scf
  nscf:
    dir: nscf
  bands:
    dir: bands
  wannier:
    dir: wannier

pipeline:
  stages:
    - scf
    - nscf
    - bands
    - wannier
```

Place this as `dwf.yaml` in the case directory. If not present, defaults are used.

## Property Extraction

`dwf` automatically extracts properties to standardized formats.

### SCF Properties

After SCF, `properties/` contains:

```
properties/
  summary.json           # Overall summary
  timings.csv            # Timing information
  energy.csv             # SCF energy convergence
  force.csv              # Atomic forces (if computed)
  stress.csv             # Stress tensor (if computed)
```

### NSCF Properties

After NSCF:

```
properties/
  summary.json
  timings.csv
  dos.dat                       # Total density of states
  band_gap.json                 # Band gap analysis
  fermi_consistency.json        # Fermi level checks
```

### Manual Property Extraction

```bash
dwf properties <run_dir> <stage> [options]
```

**Options**:
- `--log <file>`: Specify log file (default: `out.pw.log`)
- `--dos-sigma <val>`: DOS smearing (eV, default: 0.1)
- `--dos-ne <n>`: DOS energy points (default: 500)
- `--dos-emin <val>`: DOS min energy (eV, default: -10)
- `--dos-emax <val>`: DOS max energy (eV, default: 20)
- `--dos-format <fmt>`: Format: dat, csv, json (default: dat)
- `--fermi-tol <val>`: Fermi tolerance (eV, default: 0.2)

**Example**:
```bash
dwf properties scf/run-2024-03-01-120000 scf --dos-sigma 0.2
```

## Complete Example

### Setup Directory Structure

```bash
mkdir -p silicon_calc/{common,scf,nscf,bands}
cd silicon_calc
```

### Create Input Files

**common/in.crystal**:
```
5.43 5.43 5.43
0.0 0.5 0.5 F F F
0.5 0.0 0.5 F F F
0.5 0.5 0.0 F F F
Si1 0.0  0.0  0.0
Si1 0.25 0.25 0.25
```

**common/in.pot**:
```
Si1 Si-sr.upf
```

**scf/in.ctrl**:
```
scf_max_iter = 60
energy_epsilon = 1E-6
scf_rho_mix_scheme = broyden
scf_rho_mix_alpha = 0.8
kpts_scheme = kmesh
ecut_wfc = 400
nband = 8
xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
save_rho = true
```

**scf/in.kmesh**:
```
8 8 8
0 0 0
```

**nscf/in.ctrl**:
```
restart = true
scf_max_iter = 1
kpts_scheme = kmesh
ecut_wfc = 400
nband = 16
xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
dos_sigma = 0.15
dos_ne = 2000
```

**nscf/in.kmesh**:
```
16 16 16
0 0 0
```

**bands/in.ctrl**:
```
restart = true
scf_max_iter = 1
kpts_scheme = kline
ecut_wfc = 400
nband = 16
xc_scheme = pbe
pot_scheme = upf
eigen_solver = pcg
```

**bands/in.kline**:
```
line 20
G 0.0 0.0 0.0 X 0.0 0.5 0.5
X 0.0 0.5 0.5 W 0.25 0.75 0.5
W 0.25 0.75 0.5 L 0.5 0.5 0.5
L 0.5 0.5 0.5 G 0.0 0.0 0.0
```

### Validate

```bash
dwf validate .
```

### Run Pipeline

```bash
dwf run pipeline .
```

Or step-by-step:

```bash
dwf run scf .
dwf run nscf . --from scf:latest
dwf run bands . --from latest
```

### Check Status

```bash
dwf status .
```

### Examine Results

```bash
# SCF energy
cat scf/run-*/properties/summary.json

# Band gap
cat nscf/run-*/properties/band_gap.json

# DOS
cat nscf/run-*/properties/dos.dat
```

## Advanced Features

### Keeping Outputs

By default, dwf may clean up intermediate files. To keep all outputs:

```bash
# Use the justfile target (if available)
just si-dwf-pipeline-keep-all
```

Or manually copy results after each stage.

### Custom Stage Names

Use `dwf.yaml` to customize directory names:

```yaml
stages:
  scf:
    dir: 01-scf
  nscf:
    dir: 02-nscf
  bands:
    dir: 03-bands
```

### Wannier90 Integration

Place projector specification in `wannier/in.proj`:

```
Si1:sp3
```

Then:

```bash
dwf run wannier . --from scf:latest
```

`dwf` will inject these projections into the `.win` file automatically.

## Example: Full Workflow with YAML

Example case: `test_example/si-oncv/workflow-pipeline-yaml`

**dwf.yaml**:
```yaml
common_dir: common

stages:
  scf:
    dir: scf
  nscf:
    dir: nscf
  bands:
    dir: bands
  wannier:
    dir: wannier

pipeline:
  stages:
    - scf
    - nscf
    - bands
    - wannier
```

Run:

```bash
cd test_example/si-oncv/workflow-pipeline-yaml
dwf run pipeline .
```

This executes the complete SCF → NSCF → Bands → Wannier90 workflow automatically.

## Output Organization

Each run creates a timestamped directory:

```
scf/
  run-2024-03-01-120000/
    in.crystal -> ../../common/in.crystal
    in.pot -> ../../common/in.pot
    in.ctrl
    in.kmesh
    out.pw.log
    out.scf.rho.hdf5
    out.wfc.k.*.hdf5
    properties/
      summary.json
      energy.csv
      timings.csv
```

**Benefits**:
- Preserve history of runs
- Easy to compare different runs
- Timestamped for tracking
- Links show provenance

## Property File Formats

### summary.json

```json
{
  "stage": "scf",
  "timestamp": "2024-03-01T12:00:00",
  "converged": true,
  "total_energy_ry": -15.68514277,
  "fermi_energy_ev": 6.641,
  "scf_iterations": 16
}
```

### energy.csv

```csv
iteration,energy_ry,delta_ev
1,-15.674813369,0.04312
2,-15.686869181,0.04217
...
16,-15.685142827,6.891e-7
```

### band_gap.json (NSCF)

```json
{
  "direct_gap_ev": 2.543,
  "indirect_gap_ev": 0.621,
  "vbm_kpoint": 0,
  "cbm_kpoint": 12,
  "vbm_energy_ev": -0.234,
  "cbm_energy_ev": 0.387
}
```

### dos.dat

```
# Energy (eV)    DOS (states/eV)
-10.0000        0.0000
-9.9600         0.0012
...
```

## Troubleshooting

### dwf Command Not Found

Ensure `dwf` is in your PATH or use cargo:

```bash
cargo run -p workflow --bin dwf -- <command>
```

### Invalid Directory Structure

Run `dwf validate` to check for missing files:

```bash
dwf validate my_calculation
```

### Previous Run Not Found

When using `--from scf:latest`, ensure an SCF run exists:

```bash
ls scf/run-*
```

### Property Extraction Failed

Check that the calculation completed successfully:

```bash
tail scf/run-*/out.pw.log
```

Look for convergence messages.

## Best Practices

1. **Always validate first**:
   ```bash
   dwf validate .
   ```

2. **Use pipeline for reproducibility**:
   ```bash
   dwf run pipeline . > pipeline.log 2>&1
   ```

3. **Version control dwf.yaml** and input files

4. **Document timestamped runs**: Keep notes on which runs correspond to which tests

5. **Archive successful runs**: Copy to permanent storage

6. **Use common/ for shared files**: Reduces duplication and errors

## Comparison to Manual Workflow

### Manual Approach

```bash
# SCF
cd scf
cp ../common/* .
pw > scf.out
cd ..

# NSCF
cd nscf
cp ../common/* .
ln -s ../scf/out.scf.rho.hdf5 .
pw > nscf.out
cd ..
```

### dwf Approach

```bash
dwf run scf .
dwf run nscf . --from scf:latest
```

**Benefits of dwf**:
- Automatic file staging
- Timestamped runs
- Property extraction
- Less error-prone
- Reproducible

## Integration with Scripts

`dwf` can be integrated into larger workflows:

```bash
#!/bin/bash
for U in 0 3 5 7; do
    case_dir="nio_u${U}"
    # Modify in.ctrl to set hubbard_u = $U
    sed -i "s/hubbard_u = .*/hubbard_u = $U/" ${case_dir}/scf/in.ctrl
    dwf run scf ${case_dir}
done
```

## Future Enhancements

Possible future features (not yet implemented):
- Automatic convergence testing
- Parameter sweeps
- Parallel execution of multiple cases
- Database storage of results
- Web interface for result visualization

---

**Previous**: [HSE06](HSE06) | **Home**: [Wiki Home](Home)
