# First-Principles Study of 2D TMDCs as Photosensitizers

This repository documents a master's project evaluating transition-metal dichalcogenides (TMDCs) as photosensitizers. It brings together project context, computational workflows, analysis scripts, and figures for density-functional theory (DFT) and planned many-body (GW-BSE) studies.

## Repository structure

```text
01_convergence/             Plane-wave cutoff and k-point convergence
02_relaxation/              Structural relaxation and equation-of-state fitting
03_electronic_structure/    Bands, DOS, and PDOS, with and without SOC
04_work_function/           Electrostatic potential and work-function analysis
05_yambo_gw_setup/          Yambo setup and GW/MBPT inputs
06_scripts/                 Analysis and plotting scripts
figures/                    Selected result figures
Work_Schedule/              Project planning documents
presentation_sujet/         Subject and presentation materials
```

The numbered directories provide the organized destinations for the WSe2 calculation files. Their README files list the expected contents. The calculation inputs, outputs, scripts, and figures still need to be added; this repository currently contains project context, planning, and presentation materials rather than the referenced QE/Yambo workflow files. No calculation results are implied by the directory structure alone.

## Existing project materials

- `Context_for_Internship_EN.md` and `Mise_en_contexte_FR.md` — project context in English and French.
- `Work_Schedule/` — planning document.
- `presentation_sujet/` — project abstract and presentation PDFs.

## Workflow and reproducibility

When adding calculation data, include the input files and relevant small text outputs needed to understand each workflow. Record the Quantum ESPRESSO/Yambo versions, pseudopotential source and type, convergence settings, and commands used to generate results. Keep large temporary directories, wavefunctions, pseudopotential binaries, and bulky volumetric outputs out of Git; document how to obtain any required external data instead.

## Software

The planned workflow uses Quantum ESPRESSO, Yambo, Python, Bash, and Gnuplot. Python plotting/fitting scripts may require NumPy, SciPy, and Matplotlib; list exact versions once the scripts are added.

## Project owner

[ lorrainenediya-uy1 ](https://github.com/lorrainenediya-uy1) — University of Yaoundé I, Cameroon.
