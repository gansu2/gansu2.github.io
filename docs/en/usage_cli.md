---
layout: default
title: CLI
nav_order: 2
lang: en
hreflang_alt: "ja/usage_cli"
hreflang_lang: "ja"
---

# GANSU2 CLI Usage Guide

## Quick Start

Install from PyPI. The wheel is small; the `gansu2` command and the GPU shared
library are fetched on first use and cached under `~/.cache/gansu2/<version>/`.

```bash
pip install gansu2
```

```bash
# Run a calculation
gansu2 -x h2o.xyz -g sto-3g -m RHF
```

## Preparing Input Files

### XYZ File Format

XYZ files specify molecular geometry. Format: number of atoms, comment line, then atom coordinates in Angstrom.

**H2 molecule** (`h2.xyz`):
```
2
Hydrogen molecule
H  0.000  0.000  0.000
H  0.000  0.000  0.740
```

**H2O molecule** (`h2o.xyz`):
```
3
Water molecule
O   0.000   0.000   0.127
H   0.000   0.758  -0.509
H   0.000  -0.758  -0.509
```

**NH3 molecule** (`nh3.xyz`):
```
4
Ammonia
N   0.000   0.000   0.117
H   0.000   0.939  -0.273
H   0.813  -0.470  -0.273
H  -0.813  -0.470  -0.273
```

**CH4 molecule** (`ch4.xyz`):
```
5
Methane
C   0.000   0.000   0.000
H   0.629   0.629   0.629
H  -0.629  -0.629   0.629
H  -0.629   0.629  -0.629
H   0.629  -0.629  -0.629
```

**Benzene** (`benzene.xyz`):
```
12
Benzene
C   0.000   1.387   0.000
C   1.201   0.693   0.000
C   1.201  -0.693   0.000
C   0.000  -1.387   0.000
C  -1.201  -0.693   0.000
C  -1.201   0.693   0.000
H   0.000   2.469   0.000
H   2.138   1.235   0.000
H   2.138  -1.235   0.000
H   0.000  -2.469   0.000
H  -2.138  -1.235   0.000
H  -2.138   1.235   0.000
```

### Periodic Systems (PBC)

Give the geometry an ASE-style extended-XYZ header — a `Lattice="..."` tag on
the comment line, nine numbers for rows a, b, c in Angstrom — and `gansu2`
automatically runs a Gamma-point periodic Hartree–Fock (PBC-RHF) instead of a
molecular calculation. No extra flag is required.

**Water in a cubic cell** (`h2o_pbc.xyz`) — the `Lattice=` tag is what triggers
the periodic path:

```
3
Lattice="12.0 0.0 0.0 0.0 12.0 0.0 0.0 0.0 12.0"
O  0.000  0.000  0.127
H  0.000  0.758 -0.509
H  0.000 -0.758 -0.509
```

```bash
gansu2 -x h2o_pbc.xyz -g sto-3g
```

With `-m uhf` / `-m rohf` the same input runs the Gamma-point PBC-UHF / PBC-ROHF, and with
`-m rks` / `-m uks --functional pbe` (or `hse06`) the periodic restricted / unrestricted Kohn–Sham. For 3D cells add
`--pbc_jk_backend direct`.

k-point Kohn–Sham DFT (KRKS) is provided by the separate `gansu2_krks` runner;
run it with no arguments to see the lattice and k-mesh options.

### Basis Sets

Basis sets are specified by name. GANSU2 automatically resolves the path.

| Name | Description | Typical use |
|------|-------------|-------------|
| `sto-3g` | Minimal basis | Quick tests |
| `3-21g` | Split-valence | Preliminary calculations |
| `6-31g` | Split-valence | General use |
| `6-31g_st` | With polarization (6-31G*) | Better accuracy |
| `cc-pvdz` | Correlation-consistent DZ | Post-HF calculations |
| `cc-pvtz` | Correlation-consistent TZ | High-accuracy post-HF |
| `cc-pvqz` | Correlation-consistent QZ | Benchmark calculations |

By default GANSU2 uses **Cartesian** Gaussians (6 d-functions, 10 f, 15 g). To match the **spherical-harmonic** convention used by ORCA / PySCF / NWChem for cc-pVnZ and similar basis sets (5 d, 7 f, 9 g), add `--use_spherical 1`. See [Example 2b](#2b-spherical-harmonic-basis).

---

## Basic Usage

### Syntax
```
gansu2 -x <xyz_file> -g <basis> [options]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `-x` | XYZ file path | (required) |
| `-g` | Basis set name or path | (required) |
| `-m` | Method: `RHF`, `UHF`, `ROHF`, `RKS` / `UKS` / `ROKS` (DFT) | `RHF` |
| `-r` | Run type: `energy`, `gradient`, `optimize`, `hessian` | `energy` |
| `-c` | Molecular charge | `0` |
| `--post_hf_method` | Post-HF method (see below) | `none` |
| `--n_excited_states` | Number of excited states | `5` |
| `--eri_method` | ERI method: `stored`, `RI`, `direct`, `direct_ri`, `hash` | `stored` |
| `--functional` | DFT functional: `svwn5`, `pbe`, `blyp`, `scan`, `b3lyp`, `b3lyp5`, `pbe0` | `svwn5` |
| `--grid_level` | DFT grid level 0–9 (same level table as PySCF) | `1` |
| `--convergence_method` | SCF convergence: `DIIS`, `SOSCF`, etc. | `DIIS` |
| `--initial_guess` | Initial guess: `core`, `gwh`, `sad`, `minao` | `core` |
| `--optimizer` | Geometry optimizer (see below) | `bfgs` |
| `--use_spherical` | Spherical-harmonic basis (5D/7F/9G) instead of Cartesian (6D/10F/15G) | `0` |
| `--num_gpus` | Number of GPUs for RI (RHF), Direct-SCF (also inside CASSCF), DLPNO and DMET (-1 = all visible) | `-1` |
| `--cpu` | Force CPU-only execution | (off) |
| `--list-basis` | List available basis sets and exit | |
| `-p` | Parameter recipe file | (none) |
| `--batch` | List file of problems computed one after another in one process. See example 4f | (none) |
| `-ag` | Auxiliary basis file for RI | (def2-universal-jkfit) |
| `-ecp` | ECP file | (none) |
| `-v` | Verbose output | (off) |

### DFT (Kohn-Sham)

```bash
gansu2 -x H2O.xyz -g cc-pvdz --method rks --functional pbe --grid_level 3
```

`--functional` accepts `svwn5` (LDA), `pbe`, `blyp` (GGA), `scan` (meta-GGA), `b3lyp`, `b3lyp5` and `pbe0` (hybrid); `--grid_level` 0–9 uses the same level table as PySCF. Use `--method uks` or `--method roks` for open shells. See [DFT parameters](parameters.html#dft-parameters).

### Post-HF Methods

| Value | Method |
|-------|--------|
| `none` | HF only |
| `mp2` | MP2 |
| `mp3` | MP3 |
| `mp4` | MP4 |
| `cc2` | CC2 |
| `ccsd` | CCSD |
| `ccsd_t` | CCSD(T) |
| `ccsd_density` | CCSD + Lambda + 1-RDM |
| `dmet` | DMET-CCSD (fragment-based correlation, multi-GPU, auto X-H bond fragmentation) |
| `dmet_ccsd_t` | DMET-CCSD(T) — same fragment construction plus perturbative triples per fragment |
| `dlpno_ccsd` | DLPNO-CCSD (local-correlation CCSD, requires RI; UHF / ROHF references for small molecules) |
| `dlpno_ccsd_t` | DLPNO-CCSD(T) — perturbative triples on per-triple TNO bases |
| `fci` | Full CI |
| `casscf` | CASSCF (with `--casscf_active`; GPU only; NEVPT2 with `--post_casscf_method`) |
| `cis` | CIS excited states |
| `adc2` | ADC(2) excited states |
| `sos_adc2` | SOS-ADC(2) excited states |
| `lt_sos_adc2` | Laplace-transform SOS-ADC(2) (O(N⁴) with RI) |
| `adc2x` | ADC(2)-x excited states |
| `eom_mp2` | EOM-MP2 excited states |
| `eom_cc2` | EOM-CC2 excited states |
| `eom_ccsd` | EOM-CCSD excited states |
| `ip_eom_ccsd` | IP-EOM-CCSD — (N−1)-electron ionized states (RHF) |
| `ea_eom_ccsd` | EA-EOM-CCSD — (N+1)-electron attached states (RHF) |
| `steom_ccsd` | STEOM-CCSD (auto-runs CIS-NTO + IP/EA-EOM; RHF) |
| `dlpno_steom_ccsd` | DLPNO-STEOM-CCSD — local STEOM (RHF, requires RI) |

### Optimizers

`bfgs`, `dfp`, `sr1`, `gdiis`, `newton`, `cg-fr`, `cg-pr`, `cg-hs`, `cg-dy`, `sd`, `rfo`

---

## Examples

### 1. Basic HF Energy

```bash
cat > h2o.xyz << 'EOF'
3
Water
O   0.000   0.000   0.127
H   0.000   0.758  -0.509
H   0.000  -0.758  -0.509
EOF

gansu2 -x h2o.xyz -g sto-3g
```

### 2. Different Basis Sets

```bash
gansu2 -x h2o.xyz -g sto-3g        # Minimal basis
gansu2 -x h2o.xyz -g cc-pvdz       # Double-zeta
gansu2 -x h2o.xyz -g cc-pvtz       # Triple-zeta
```

### 2b. Spherical-Harmonic Basis

By default GANSU2 uses Cartesian Gaussians (6D/10F/15G). Add `--use_spherical 1`
to use pure spherical harmonics (5D/7F/9G, Molden ordering), matching the
ORCA / PySCF / NWChem convention for cc-pVnZ and similar basis sets.

```bash
# Cartesian (default) vs spherical RHF energy
gansu2 -x h2o.xyz -g cc-pvdz                       # Cartesian (25 basis functions)
gansu2 -x h2o.xyz -g cc-pvdz --use_spherical 1     # Spherical (24 basis functions)

# Works across stored / RI / multi-GPU and gradients + optimization
gansu2 -x benzene.xyz -g cc-pvdz --use_spherical 1
gansu2 -x h2o.xyz -g cc-pvdz --eri_method ri -ag cc-pvdz-rifit.gbs \
        -r optimize --use_spherical 1 --num_gpus 4
```

Spherical basis is supported for RHF/UHF/ROHF energy (stored, RI, multi-GPU
distributed RI), RI post-HF (MP2/CCSD/CIS/EOM/ADC(2)/DLPNO/STEOM), THC, all
initial guesses (core/gwh/sad/minao for RHF; core/gwh/sad for UHF/ROHF), ECP,
analytical gradient and geometry optimization, analytical Hessian and
vibrational frequencies, and Molden export. Direct-SCF/Hash ERIs remain
Cartesian-only and raise a clear error under `--use_spherical 1`.

### 3. Post-HF Correlation Energy

```bash
# MP2
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method mp2

# CCSD
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method ccsd

# CCSD(T)
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method ccsd_t

# Full CI (exact, small molecules only)
gansu2 -x h2o.xyz -g sto-3g --post_hf_method fci
```

#### Multi-node / multi-GPU Full-CI

The Full-CI vector grows factorially and quickly exceeds a single GPU's memory
(e.g. C₂/6-31g has ~3.4×10⁸ determinants and does not fit one GPU). A distributed
solver shards the FCI vector across MPI ranks, one GPU per rank.

Multi-node Full-CI uses an MPI-enabled build, provided as a separate artifact — it
is not part of the standard `pip install gansu2` wheel. With that build available,
launch it with `mpirun` through the `script/gansu2_mpi.sh` wrapper, which pins each
rank to exactly one GPU (`CUDA_VISIBLE_DEVICES=$LOCAL_RANK`) so every rank sees
its GPU as device 0:

```bash
# 2 ranks → 2 GPUs
mpirun -np 2 --bind-to none ../script/gansu2_mpi.sh \
       gansu2 -x ../xyz/C2.xyz -g 6-31g --post_hf_method fci
```

The dispatch is automatic: with more than one rank the distributed solver runs;
with `-np 1` (or a non-MPI build) the single-GPU solver is used. Both give the
same energy to machine precision.

{: .note }
> `script/gansu2_mpi.sh` resolves the node-local rank from Open MPI, MVAPICH2,
> Slurm (`srun`), or MPICH/Intel MPI environment variables, so the same wrapper
> works across launchers and scales to multiple nodes unchanged (one GPU per rank).

### 4. Excited State Calculations

```bash
# CIS — 10 excited states
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method cis --n_excited_states 10

# ADC(2) — accurate excited states
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method adc2

# EOM-CCSD — gold standard for excited states
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method eom_ccsd

# STEOM-CCSD — auto-runs CIS-NTO + IP-EOM + EA-EOM (RI recommended)
gansu2 -x h2o.xyz -g cc-pvdz --eri_method ri -ag cc-pvdz-rifit.gbs \
        --post_hf_method steom_ccsd --n_excited_states 5

# Triplet states
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method adc2 --spin_type triplet
```

### 4b. DMET-CCSD (Fragment-Based Correlation)

DMET-CCSD partitions the molecule into atom-localized fragments, builds an embedding cluster (fragment AOs + Schmidt-decomposed bath orbitals) for each, and runs CCSD per cluster. Total correlation is reconstructed by democratic projection. Fragments can be distributed across several GPUs.

```bash
# Auto fragment detection (recommended): each heavy atom + nearest H atoms
# Benzene → 6 CH fragments, 2 unique by symmetry
gansu2 -x ../xyz/Benzene.xyz -g sto-3g --eri_method ri \
    -ag ../auxiliary_basis/cc-pvdz-rifit.gbs \
    --post_hf_method dmet --num_gpus 4

# DMET-CCSD(T) — perturbative triples added per fragment at converged μ_DMET
gansu2 -x ../xyz/Benzene.xyz -g sto-3g --eri_method ri \
    -ag ../auxiliary_basis/cc-pvdz-rifit.gbs \
    --post_hf_method dmet_ccsd_t --num_gpus 4

# Manual fragment specification (atom indices, 0-indexed)
gansu2 -x ../xyz/Benzene.xyz -g sto-3g --post_hf_method dmet \
    --dmet_fragments "{0,6} {1,7} {2,8} {3,9} {4,10} {5,11}"

# Vayesta-compatible loose tolerance (faster bisection, ~1% N deviation)
gansu2 -x ../xyz/Benzene.xyz -g sto-3g --post_hf_method dmet \
    --dmet_n_tol 4.2e-3
```

The output reports both T-amplitude democratic energy and the standard QC-DMET (Vayesta-convention) energy:

```
---- DMET-CCSD Summary ----
  Chemical potential μ_DMET (CCSD-relaxed): -1.144e-03 Ha
  Total DMET-CCSD correlation energy (T-amp democratic): -0.3043 Ha
  Total DMET-CCSD correlation energy (DMET, Vayesta):    -0.4938 Ha
  HF energy:                              -227.8926 Ha
  DMET-CCSD total energy (DMET):          -228.3864 Ha
```

### 4c. DLPNO-CCSD / DLPNO-CCSD(T) (Local Correlation)

DLPNO-CCSD and DLPNO-CCSD(T) (Riplinger & Neese, 2013/2016) exploit four nested locality layers — occupied LMO localization (Pipek-Mezey), projected atomic orbitals + per-LMO atom domains, per-pair PNO truncation, and strong/weak-pair partitioning — to achieve near-canonical CCSD(T) accuracy at near-linear scaling. They run on an RHF reference, on one or several GPUs; the RI back-end is required. UHF and ROHF references are also accepted; there they are intended for small molecules, since memory and time are those of canonical UCCSD.

```bash
# DLPNO-CCSD on water hexamer (normal preset)
gansu2 -x ../xyz/large_molecular/water_hexamer.xyz -g cc-pvdz \
    --eri_method ri -ag ../auxiliary_basis/cc-pvdz-rifit.gbs \
    --post_hf_method dlpno_ccsd --dlpno_preset normal --num_gpus 8

# DLPNO-CCSD(T) — adds perturbative triples (TNO basis)
gansu2 -x ../xyz/large_molecular/water_hexamer.xyz -g cc-pvdz \
    --eri_method ri -ag ../auxiliary_basis/cc-pvdz-rifit.gbs \
    --post_hf_method dlpno_ccsd_t --dlpno_preset normal --num_gpus 8

# Tighter accuracy (closer to canonical, larger PNO/TNO basis)
gansu2 ... --post_hf_method dlpno_ccsd_t --dlpno_preset tight
```

ORCA-compatible truncation presets: `loose` / `normal` (default) / `tight` / `very_tight`. On very large
systems where the singles terms would not fit in memory, the run falls back to DLPNO-CCD and prints a warning.
See [DLPNO parameters](parameters.md#dlpno-ccsd--dlpno-ccsdt-parameters) for the presets and
[Advanced parameters](parameters_advanced.md#dlpno) for the individual `t_cut_*` cutoffs.

### 4d. Exporting Localized Orbitals

Occupied orbitals can be localized (Pipek-Mezey) and written to a Molden file for visualization in Avogadro / Jmol / VMD / MOrbVis. Works for any SCF method (RHF / UHF / ROHF); no DLPNO calculation is run.

```bash
# Closed-shell: 1 localization, writes occupied LMOs + canonical virtuals
gansu2 -x ../xyz/Benzene.xyz -g cc-pvdz --export_lmo_molden 1
# → output_lmo.molden

# UHF: α and β occupied blocks localized independently
gansu2 -x ../xyz/radical.xyz -g cc-pvdz -m UHF --export_lmo_molden 1
```

For ROHF, doubly-occupied and singly-occupied subspaces are localized separately so closed-shell core and open-shell electrons do not mix. Pass `--export_molden 1 --export_lmo_molden 1` together to emit both canonical (`output.molden`) and localized (`output_lmo.molden`) files in a single run.

### 4e. CASSCF

```bash
# CAS(4e,4o) on an RHF reference
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz --post_hf_method casscf --casscf_active 4e,4o

# Active orbitals by number (0-based): the six pi orbitals of benzene
gansu2 -x ../xyz/Benzene.xyz -g cc-pvdz --post_hf_method casscf --casscf_active 16,19-22,29

# State average over 3 roots
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz --post_hf_method casscf --casscf_active 4e,4o \
       --casscf_sa 3

# ROHF reference with RI integrals
gansu2 -x ../xyz/OH.xyz -g cc-pvdz -m rohf --eri_method ri --post_hf_method casscf --casscf_active 3e,3o

# Direct integrals, J and K on 4 GPUs
gansu2 -x ../xyz/Benzene.xyz -g cc-pvdz --eri_method direct --num_gpus 4 \
       --post_hf_method casscf --casscf_active 16,19-22,29

# NEVPT2 (strongly contracted) on top of CASSCF
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz --post_hf_method casscf --casscf_active 4e,4o \
       --post_casscf_method nevpt2-sc

# The 3 highest occupied and the 3 lowest unoccupied orbitals as the active orbitals
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz --post_hf_method casscf --casscf_active o1-o3,v1-v3

# AVAS: orbitals close to the carbon 2pz orbitals as the active orbitals
gansu2 -x ../xyz/Benzene.xyz -g cc-pvdz --post_hf_method casscf --casscf_active "avas(C 2pz)"

# Nuclear gradient of root 1 of a state average, and a CASSCF geometry optimization
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz -r gradient --post_hf_method casscf --casscf_active 4e,4o \
       --casscf_sa 0.5,0.5@1
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz -r optimize --post_hf_method casscf --casscf_active 4e,4o

# Scan of three active spaces on one HF
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz --post_hf_method casscf --casscf_active "4e,4o|6e,6o|8e,8o"
```

CASSCF needs a GPU and is available from the command line only. See [CASSCF parameters](parameters.html#casscf-parameters).

### 4f. Many calculations with --batch

With the command-line arguments as common options, the calculations are run one after another with the options written one line each in the file. When many small molecules are computed, this reduces overheads such as process start-up.

| Item | Description |
| --- | --- |
| Common arguments | Written on the command line |
| Arguments of a problem | One line of the list file. They follow the command-line arguments and override values of the same name |
| Skipped lines | Blank lines and lines starting with `#` |
| Separator | Spaces. A value containing a space cannot be written in the list file |
| Methods | All methods |
| Output | The output of each problem goes to the standard output in order, after a line `batch problem <i> line <n>: <arguments>` and before a summary line `batch problem <i> line <n> exit <code> wall_ms <time> ...`. The summary values are `hf`; with a post-HF method also `post_hf` (correlation energy), `total` (HF + correlation) and, for excited-state methods, `excitation` (excitation energies); and `casscf`, `roots` and `nevpt2` for CASSCF |
| Failed problems | Recorded as failed; the next problem follows. When the CUDA context becomes unusable or the process terminates abnormally, a new process continues from the next problem |
| Exit code | 0 when every problem succeeds. The last line prints the numbers of successes and failures |
| Restriction | Not available with several MPI ranks |

```bash
# list.txt: one problem per line
-m rhf
--post_hf_method casscf --casscf_active 4e,4o
--post_hf_method casscf --casscf_active 4e,4o --casscf_sa 2
-g cc-pvtz --post_hf_method mp2
```

```bash
gansu2 -x ../xyz/H2O.xyz -g cc-pvdz --batch list.txt
```

### 5. Energy Gradient

```bash
# Stored-ERI analytical gradient
gansu2 -x h2o.xyz -g cc-pvdz -r gradient

# RI analytical gradient, single- or multi-GPU
gansu2 -x h2o.xyz -g cc-pvdz --eri_method ri -ag cc-pvdz-rifit.gbs -r gradient
gansu2 -x h2o.xyz -g cc-pvdz --eri_method ri -ag cc-pvdz-rifit.gbs -r gradient --num_gpus 4

# Spherical-basis gradient
gansu2 -x h2o.xyz -g cc-pvdz --eri_method ri -ag cc-pvdz-rifit.gbs -r gradient --use_spherical 1
```

Analytical gradients are available for RHF/UHF (stored, Direct) and RHF (RI,
single- and multi-GPU) and ROHF, in both Cartesian and spherical bases.
Post-HF gradients (`--eri_method stored`, or `ri` (Cartesian or spherical basis) with the RI two-electron
derivatives, consistent with the RI energy): MP2, SCS-MP2, SOS-MP2, CC2, CCSD, CCSD(T), CIS and ADC(2) for RHF, MP2, SCS-MP2,
SOS-MP2, CCSD, CCSD(T), CIS and ADC(2) for UHF
(UMP2 / UCCSD / UCCSD(T) / UCIS / ADC(2) with `--eri_method stored`; all but RHF-MP2 on GPU only), frozen core and ECPs included. For large molecules the RI MP2 / SCS-MP2 /
SOS-MP2 and ADC(2) (singlet) gradients and the RI ADC(2) energies switch automatically to three-index forms (no
nao⁴ arrays) when the four-index route does not fit the GPU; give an RI fitting set (`-ag ...-rifit`) for
correlated gradients, as a JK fitting set amplifies rounding there. With the RI on several GPUs
(`--num_gpus` > 1) the RI MP2 / SCS-MP2 / SOS-MP2 gradients (Cartesian basis) run on all of them (the amplitudes,
the CPHF and the derivative integrals are spread over the GPUs); the other post-HF gradients need `--num_gpus 1`. The CCSD(T) gradient
keeps all triples amplitudes in memory and is intended for small molecules. For UHF, tighten the SCF
(`--convergence_energy_threshold 1e-12` or below): the relaxed-density gradient
assumes converged orbitals. CIS excited states (RHF reference, singlet or triplet, GPU) ADC(2) excited states (RHF singlet or triplet, UHF; GPU) and SOS-ADC(2) (RHF singlet or triplet, RI; GPU) are
`--post_hf_method cis` (or `adc2`, `sos_adc2`) `-r gradient --grad_root n` (state n, 1 = lowest); excited-state gradients
are first order in the orbital error, so tighten the SCF further (e.g. `--convergence_energy_threshold 1e-14`).
RKS / UKS gradients are described under DFT. Other post-HF methods stop with
an error rather than returning the HF gradient.

```bash
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method ccsd -r gradient
```

### 6. Geometry Optimization

```bash
# Create a distorted H2
cat > h2_stretched.xyz << 'EOF'
2
Stretched H2
H  0.000  0.000  0.000
H  0.000  0.000  1.500
EOF

# Optimize with BFGS (default)
gansu2 -x h2_stretched.xyz -g cc-pvdz -r optimize

# Optimize with Newton-Raphson (uses analytical Hessian)
gansu2 -x h2_stretched.xyz -g cc-pvdz -r optimize --optimizer newton
```

### 7. Vibrational Frequencies (Hessian)

```bash
gansu2 -x h2o.xyz -g cc-pvdz -r hessian
```

### 8. UHF for Open-Shell Systems

```bash
# Hydrogen atom (1 electron)
cat > h_atom.xyz << 'EOF'
1
Hydrogen atom
H  0.000  0.000  0.000
EOF

gansu2 -x h_atom.xyz -g cc-pvdz -m UHF
```

### 9. Charged Molecules

```bash
# OH- anion
cat > oh.xyz << 'EOF'
2
Hydroxide
O  0.000  0.000  0.000
H  0.000  0.000  0.970
EOF

gansu2 -x oh.xyz -g cc-pvdz -c -1
```

### 10. RI Approximation for Large Molecules

```bash
# Explicit auxiliary basis
gansu2 -x benzene.xyz -g cc-pvdz --eri_method ri -ag ../auxiliary_basis/cc-pvdz-rifit.gbs

# No -ag: the bundled def2-universal-jkfit (generated from the primary basis for elements it lacks)
gansu2 -x benzene.xyz -g cc-pvdz --eri_method ri
```

### 11. CCSD Density Matrix (for DMET)

```bash
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method ccsd_density
```

### 12. CPU-Only Mode

```bash
gansu2 -x h2o.xyz -g sto-3g --cpu
gansu2 -x h2o.xyz -g cc-pvdz --post_hf_method ccsd --cpu
```

### 13. Using a Parameter Recipe File

```bash
cat > recipe.txt << 'EOF'
method = RHF
convergence_method = DIIS
initial_guess = sad
eri_method = stored
EOF

gansu2 -p recipe.txt -x h2o.xyz -g cc-pvdz --post_hf_method mp2
```

---

### 14. List Available Basis Sets

```bash
gansu2 --list-basis
```

---

## Full Parameter Reference

See [parameters.md](parameters.md) for the commonly used parameters, and [parameters_advanced.md](parameters_advanced.md) for the tuning options.

---

## Tips

- **Basis set names are case-insensitive**: `cc-pvdz`, `CC-PVDZ`, `cc-pVDZ` all work.
- **SAD initial guess** (`--initial_guess sad`) is recommended for faster SCF convergence on molecules larger than H2.
- **RI approximation** (`--eri_method ri`) dramatically reduces memory usage for larger molecules. Performance is comparable to stored ERI for small molecules.
- **GPU acceleration** is automatic when an NVIDIA GPU is detected. Use `--cpu` to force CPU execution for benchmarking or debugging.
