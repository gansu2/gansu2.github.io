---
layout: default
title: Release history
nav_order: 85
lang: en
hreflang_alt: "ja/releases"
hreflang_lang: "ja"
description: "The main changes in each GANSU2 release, and the fixes after which results should be recomputed."
---

# Release history

The main changes in each release. The full release notes (in Japanese) are on GitHub, in [gansu2/dist](https://github.com/gansu2/dist/releases). **Recompute** lists results from earlier releases that may be wrong.

To use an earlier release, install it by version (PyPI has releases from 2026.9.19):

```bash
pip install gansu2==2026.12.20
```

## 2026.12.26 (2026-12-26)

- UHF runs a stability analysis by default and moves from an unstable solution to a lower one (`--uhf_stability`). New: per-atom spin directions for the initial guess (`--guess_atom_spin`).
- In symmetric molecules, degenerate states and orbitals are now handled the same way on every GPU and in every run (the Davidson solver for CIS and others, DLPNO, NTOs). The oscillator strengths of a degenerate set are averaged over the set.
- Faster integrals, gradients, Hessians, post-HF and CASSCF.
- **Recompute**: STEOM-CCSD excitation energies (up to 26 meV too low), RI analytic gradients with a nearly linearly dependent auxiliary basis, `direct_ri` / `semi_direct_ri` on two or more GPUs (MINAO / SAD guess), Kohn–Sham geometry optimization with `ri_j`, ECPs with r¹ terms, UHF energies (unstable solutions), degenerate CIS states of symmetric molecules (six or more states)

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.12.26)

## 2026.12.24 (2026-12-24)

- Faster `--eri_method hash`.
- Faster cluster ground state in DMET-STEOM (`--dmet_cluster_solver dlpno`).
- Results with the default settings are unchanged.

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.12.24)

## 2026.12.22 (2026-12-22)

- Faster DFT analytic gradients, point-charge integrals, and multi-GPU RKS Vxc and RI-CCSD.
- Fixes for meta-GGA (SCAN), IP-EOM-CCSD and DFT grids of large systems, and CASSCF / FCI.
- Results with the default settings are unchanged.

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.12.22)

## 2026.12.20 (2026-12-20)

- Geometry optimization: the RFO optimizer (`--optimizer rfo`) and fixed atoms (`--opt_frozen_atoms`).
- Lennard-Jones interaction between point charges and QM atoms (`--point_charge_lj`).
- Multiple GPUs: RI-MP2-family gradients, Kohn–Sham with `--eri_method direct`.
- Results with the default settings are unchanged.

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.12.20)

## 2026.12.8 (2026-12-08)

- **Requires NVIDIA driver 550 or later.**
- New: CASSCF analytic gradients and geometry optimization, NEVPT2, analytic gradients of ROHF-based CC, `--batch` (several inputs in one process).
- CASSCF option names changed.
- **Recompute**: periodic systems with atoms written outside the cell, the ECP terms of RI post-HF gradients, frozen core in THC-MP2 and hash_ri MP2, imaginary frequencies in vibrational analysis, geometry optimization with point charges, and others

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.12.8)

## 2026.11.17 (2026-11-17)

- New: TDDFT (TDA / RPA) and TDHF.
- New: excited-state analytic gradients and geometry optimization (CC2, EOM-CC2, EOM-CCSD, SOS-ADC(2)).
- New: UHF-based CC2 / EOM-CC2, RI versions of UHF-based post-HF, ghost atoms.
- **Recompute**: RKS analytic gradients with RI-J, DMET-STEOM oscillator strengths (diffuse basis sets and others)

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.11.17)

## 2026.11.16 (2026-11-16)

- Integrals rewritten with Rys quadrature (direct Fock builds over 50 times faster, stored ERIs over 10 times faster).
- New: CASSCF, mixed basis sets, AutoAux auxiliary basis, analytic gradients (SCS / SOS-MP2, ADC(2)), open-shell DLPNO-CCSD(T) and FCI, k-point HF.
- Max Size without a key raised from 50 to 100. The CLI is now a small wrapper around `libgansu2.so`.
- **Changed values**: the auxiliary basis when `-ag` is omitted (now def2-universal-jkfit), DFT analytic gradients (grid response included)
- **Recompute**: C-PCM with RKS, open-shell periodic post-HF with spherical basis sets, geometry optimization with post-HF and excited states

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.11.16)

## 2026.11.2 (2026-11-02)

- New: open-shell DFT (UKS / ROKS), the BLYP, B3LYP, B3LYP5 and PBE0 functionals, periodic (Γ-point) UHF / ROHF and Kohn–Sham.
- NCCL is no longer needed.
- **Changed values**: default SCF convergence threshold (1e-6 → 1e-10), default `adc_c_c` of SOS-ADC(2) (0.85 → 1.17)
- **Recompute**: DLPNO-CCSD / DLPNO-CCSD(T), MP4, frozen core in RI MP2 variants, CC2 / EOM-CC2, singlet EOM (MP2 / CC2 / CCSD)

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.11.2)

## 2026.10.27 (2026-10-27)

- libgomp (the GCC OpenMP runtime) is no longer needed; GANSU2 runs in minimal containers.
- Results are the same as 2026.10.24.

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.10.27)

## 2026.10.24 (2026-10-24)

- V100 support (x86_64).
- **Recompute**: RKS of molecules with hundreds of atoms, geometry optimization with `eri_method=direct`, excited states and post-HF (EOM-CCSD, STEOM-CCSD, EOM-CC2, EOM-MP2 and others), ECPs with g or higher shells, the MINAO initial guess

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.10.24)

## 2026.10.22 (2026-10-22)

- New Arm (aarch64) build (GH200, GB200, GB10).
- License communication works through a proxy (`https_proxy`).
- **Recompute**: calculations with 2026.9.14–2026.10.21 on Blackwell GPUs (B200 / GB200, RTX 50 series and others) with d shells in the basis, periodic systems, or gradients

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.10.22)

## 2026.10.21 (2026-10-21)

- Running with a floating key no longer saves it as the machine's default key.

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.10.21)

## 2026.10.5 (2026-10-05)

- Fixes for floating-license seats (two keys on one machine, stops on an error, `fork()`ed child processes).

[Release notes](https://github.com/gansu2/dist/releases/tag/v2026.10.5)

## 2026.9.25 (2026-09-25)

- Distributed under the GANSU2 Terms (the upstream GANSU BSD-3 notice is in NOTICE).

## 2026.9.22 (2026-09-21)

- The C API header (`gansu2_api.h`) is included in the distribution.

## 2026.9.21 (2026-09-21)

- PyPI description fixed (code unchanged from 2026.9.19).

## 2026.9.19 (2026-09-19)

- First release on PyPI (`pip install gansu2`). New: molecular DFT (RKS, SVWN5 / PBE).

## 2026.9.14 (2026-09-15)

- New: periodic systems (Γ-point PBC-RHF), from Python with `Molecule(..., lattice=)`.
- GPUs: sm_80 / 86 / 89 / 90 / 100 / 120.
