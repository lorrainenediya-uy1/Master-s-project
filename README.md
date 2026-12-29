# First-Principles Study of 2D Transition-Metal Chalcogenides and Monolayer WSe2

This repository documents my first-principles computational materials science work conducted at the **University of Yaoundé I, Cameroon**. It brings together two distinct projects: my M.Sc. thesis characterizing **monolayer tungsten diselenide ($\mathrm{WSe}_2$)** (a two-dimensional transition-metal dichalcogenide) as a **photosensitizer for the detection of nitrogen dioxide ($\mathrm{NO}_2$) gas**, and a separate Quantum ESPRESSO project on **two-dimensional transition-metal chalcogenides ($\mathrm{Hf}_2\mathrm{S}_2$ and $\mathrm{Re}_2\mathrm{S}_2$)**.

---

## Project Overview

| Archive / Directory | Material(s) | Class | What Is Included |
| :--- | :--- | :--- | :--- |
| **`DFT_Claculation_WSe_zip`** | Monolayer $\mathrm{WSe}_2$ | Two-dimensional transition-metal dichalcogenide (TMDC) | Characterization of $\mathrm{WSe}_2$ as a photosensitizer for $\mathrm{NO}_2$ gas detection: convergence test diagrams (`ecutwfc`, k-points), DFT calculations **without** SOC, band structure, pseudopotential details, and a draft Yambo **GW** setup |
| **`QE_project_Onu.zip`** | $\mathrm{Hf}_2\mathrm{S}_2$, $\mathrm{Re}_2\mathrm{S}_2$ | Two-dimensional transition-metal chalcogenides | DFT electronic band structures **with and without** spin-orbit coupling (SOC) |
| **`Work_Schedule/`** | — | Planning | Research timeline and work plan |
| **`presentation_sujet/`** | $\mathrm{WSe}_2$ | Documentation | Project abstract and presentation slides (PDF) |
| **`Context_for_Internship_EN.md`** / **`Mise_en_contexte_FR.md`** | — | Documentation | Project context in English and French |

---

## Uploaded Calculation Scope

```mermaid
flowchart TD
    A["First-Principles Projects"] --> B["M.Sc. Thesis: Monolayer WSe2 (TMDC) - Photosensitizer for NO2 Detection"]
    A --> C["QE Project: 2D Transition-Metal Chalcogenides (Hf2S2 and Re2S2)"]

    B --> B1["Convergence Test Diagrams"]
    B --> B2["DFT without SOC: Band Structure"]
    B --> B3["Draft Yambo GW Setup"]

    C --> C1["DFT without SOC: Band Structure"]
    C --> C2["DFT with SOC: Band Structure"]
```

---

## Repository Contents

### 1. M.Sc. Thesis: Monolayer $\mathrm{WSe}_2$ as a Photosensitizer for $\mathrm{NO}_2$ Gas Detection (`DFT_Claculation_WSe_zip`)
First-principles calculations from my M.Sc. thesis aimed at characterizing the properties of **monolayer tungsten diselenide ($\mathrm{WSe}_2$)**—a two-dimensional transition-metal dichalcogenide (TMDC)—as a **photosensitizer for the detection of nitrogen dioxide ($\mathrm{NO}_2$) gas**:
- **Convergence Tests:** Cutoff and k-point convergence test diagrams.
- **Electronic Structure:** Scalar-relativistic DFT (without spin-orbit coupling) and band-structure calculations.
- **Draft GW Setup:** A preliminary Yambo input draft for GW calculations.

> **Note:** Additional thesis calculations—including work-function analysis, charge-density scripts, DFT-SOC, DFT-RPA, and BSE workflows—are not yet uploaded to this repository.

### 2. Quantum ESPRESSO Project: $\mathrm{Hf}_2\mathrm{S}_2$ and $\mathrm{Re}_2\mathrm{S}_2$ (`QE_project_Onu.zip`)
First-principles band-structure calculations in Quantum ESPRESSO for **two-dimensional transition-metal chalcogenides** ($\mathrm{Hf}_2\mathrm{S}_2$ and $\mathrm{Re}_2\mathrm{S}_2$):
- **Scalar-Relativistic DFT:** Band structure without spin-orbit coupling (SOC).
- **Fully Relativistic DFT-SOC:** Band structure with spin-orbit coupling (SOC) to examine relativistic band splitting.

### 3. Project Documentation
- `Context_for_Internship_EN.md` and `Mise_en_contexte_FR.md` — Bilingual project context.
- `Work_Schedule/` — Project planning documents.
- `presentation_sujet/` — Project abstract and presentation PDFs.

---

## Software Stack & Tools

| Category | Tools | Role |
| :--- | :--- | :--- |
| **Electronic Structure** | Quantum ESPRESSO | DFT, band structures, and SOC calculations |
| **Many-Body Theory** | Yambo | Draft GW input setup |
| **Analysis & Plotting** | Python (`NumPy`, `SciPy`, `Matplotlib`), Bash, Gnuplot | Post-processing, convergence plots, and scripts |

---

## Reproducibility Note

Heavy binary artifacts—such as `tmp/` scratch directories, wavefunction files, pseudopotential binaries (`*.upf`), and bulky volumetric files—are excluded to keep the repository lightweight.

---

## Author

**Onu Lyse Lorraine Nediya**  
M.Sc. in Materials Science — University of Yaoundé I, Cameroon  
Quantum Science Scholar — AIMS Cameroon  
GitHub: [@lorrainenediya-uy1](https://github.com/lorrainenediya-uy1)
