# First-Principles Study of 2D Transition-Metal Chalcogenides

![DFT](https://img.shields.io/badge/Method-DFT%20%7C%20SOC%20%7C%20GW%20(draft)-1f6feb?style=flat-square)
![Codes](https://img.shields.io/badge/Codes-Quantum%20ESPRESSO%20%7C%20Yambo-238636?style=flat-square)
![Tools](https://img.shields.io/badge/Scripting-Python%20%7C%20Bash%20%7C%20Gnuplot-6e40c9?style=flat-square)
![Status](https://img.shields.io/badge/Status-M.Sc.%20Research%20Portfolio-orange?style=flat-square)

This repository documents my first-principles computational materials science work on **two-dimensional transition-metal chalcogenides**, conducted at the **University of Yaoundé I, Cameroon**. It brings together Quantum ESPRESSO input/output files, convergence test diagrams, electronic band-structure calculations, a draft Yambo GW setup, and project documentation.

---

## Project Overview

| Archive / Directory | Material(s) | Class | What Is Included |
| :--- | :--- | :--- | :--- |
| **`DFT_Claculation_WSe_zip`** | Monolayer $\mathrm{WSe}_2$ | Transition-metal dichalcogenide (TMDC) | Convergence test diagrams (`ecutwfc`, k-points), DFT calculations **without** SOC, band structure, pseudopotential details, and a draft Yambo **GW** setup |
| **`QE_project_Onu.zip`** | $\mathrm{Hf}_2\mathrm{S}_2$, $\mathrm{Re}_2\mathrm{S}_2$ | Transition-metal chalcogenides | DFT electronic band structures **with and without** spin-orbit coupling (SOC) |
| **`Work_Schedule/`** | — | Planning | Research timeline and work plan |
| **`presentation_sujet/`** | $\mathrm{WSe}_2$ | Documentation | Project abstract and presentation slides (PDF) |
| **`Context_for_Internship_EN.md`** / **`Mise_en_contexte_FR.md`** | — | Documentation | Project context in English and French |

---

## Uploaded Calculation Scope

```mermaid
flowchart TD
    A[2D Transition-Metal Chalcogenides] --> B[Monolayer WSe2: DFT_Claculation_WSe_zip]
    A --> C[Hf2S2 & Re2S2: QE_project_Onu.zip]

    B --> B1[Convergence Test Diagrams]
    B --> B2[DFT without SOC: Band Structure]
    B --> B3[Draft Yambo GW Setup]

    C --> C1[DFT without SOC: Band Structure]
    C --> C2[DFT with SOC: Band Structure]
