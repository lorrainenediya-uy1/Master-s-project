# First-Principles Study of 2D Transition-Metal Chalcogenides and Monolayer WSe2

This repository documents my first-principles computational materials science work conducted at the **University of Yaoundé I, Cameroon**. It brings together two distinct projects: my M.Sc. thesis on the electronic and structural characterization of **monolayer tungsten diselenide ($\mathrm{WSe}_2$)** (a two-dimensional transition-metal dichalcogenide), and a separate Quantum ESPRESSO project on **two-dimensional transition-metal chalcogenides ($\mathrm{Hf}_2\mathrm{S}_2$ and $\mathrm{Re}_2\mathrm{S}_2$)**.

---

## Project Overview

| Archive / Directory | Material(s) | Class | What Is Included |
| :--- | :--- | :--- | :--- |
| **`DFT_Claculation_WSe_zip`** | Monolayer $\mathrm{WSe}_2$ | Two-dimensional transition-metal dichalcogenide (TMDC) | Convergence test diagrams (`ecutwfc`, k-points), DFT calculations **without** SOC, band structure, pseudopotential details, and a draft Yambo **GW** setup |
| **`QE_project_Onu.zip`** | $\mathrm{Hf}_2\mathrm{S}_2$, $\mathrm{Re}_2\mathrm{S}_2$ | Two-dimensional transition-metal chalcogenides | DFT electronic band structures **with and without** spin-orbit coupling (SOC) |
| **`Work_Schedule/`** | — | Planning | Research timeline and work plan |
| **`presentation_sujet/`** | $\mathrm{WSe}_2$ | Documentation | Project abstract and presentation slides (PDF) |
| **`Context_for_Internship_EN.md`** / **`Mise_en_contexte_FR.md`** | — | Documentation | Project context in English and French |

---

## Uploaded Calculation Scope

```mermaid
flowchart TD
    A["First-Principles Projects"] --> B["M.Sc. Thesis: Monolayer WSe2 (TMDC)"]
    A --> C["QE Project: 2D Transition-Metal Chalcogenides (Hf2S2 and Re2S2)"]

    B --> B1["Convergence Test Diagrams"]
    B --> B2["DFT without SOC: Band Structure"]
    B --> B3["Draft Yambo GW Setup"]

    C --> C1["DFT without SOC: Band Structure"]
    C --> C2["DFT with SOC: Band Structure"]
