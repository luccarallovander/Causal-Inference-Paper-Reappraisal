# Reappraisal of Téllez (2022): Land, Opportunism & Displacement in Colombia

_This project re-examines Téllez (2022) on palm oil expansion and forced displacement in Colombia.  
Using modern DiD estimators, new subnational data, and falsification tests, it reassesses identification, dynamics, and mechanisms behind displacement._

---

## Overview

**Original claim (Téllez, 2022):** Palm cultivation increased displacement, especially where paramilitaries aligned with palm-growing elites.

**This reappraisal:**
- Evaluates estimator choice in **staggered treatment** settings (TWFE vs. modern DiD).
- Re-estimates dynamics using **Sun & Abraham (2020)**, **Callaway & Sant’Anna (2021)**, and **Interactive Fixed Effects** (`fect`).
- Introduces a **municipality-level soil quality** interaction (IGAC/CEDE) to test mechanism (opportunism vs. strategic targeting).
- Adds **placebo period/equivalence tests** and **real-world placebo outcomes** (MOE electoral violence/fraud).

**Headline insight:** Core displacement effects are **robust** but **heterogeneous**—they are **weaker on highly fertile land**, suggesting targeting of **marginal, institutionally weaker** areas rather than simple rent-maximization in prime farmland.

---

## Research Design & Methods

### Data
- Panel: Colombian **municipality–year**.
- Outcomes: Displacement rate (inv-sine transformed); placebo outcomes: **electoral violence** & **electoral fraud** (MOE).
- Treatment: Municipal **palm adoption** (staggered, absorbing).
- Key covariates: **Coca presence**, **FARC attacks**, **AUC presence**.
- New moderator: **Soil quality (1–8)** from **IGAC/CEDE** (municipality-specific).

### Identification & Estimators
- **Problem:** TWFE (via `lfe::felm`) can be biased with staggered adoption & heterogeneous effects (Goodman-Bacon, 2021).
- **Estimators used:**
  - **Sun & Abraham (2020)** event-study (alignment in event time) → `sunab()`.
  - **Callaway & Sant’Anna (2021)** group-time ATT (staggered adoption, het. effects).
  - **Interactive Fixed Effects** → `fect` (unit-specific factors/trends).
  - **GSCM (`gsynth`)** replicated and clarified (calendar-time averaging; no event-time realignment).

**Controls:** Municipality & year FE; time-varying coca and FARC controls.  
**SEs:** Clustered at municipality level.

## Key Results

### 1) Replication & Dynamics
- **Sun & Abraham** reproduces dynamic ATTs: **null pre-trends**, positive effects **~5 years post-adoption**.
- **IFE (`fect`)** shows a similar trajectory with slightly larger post-treatment magnitudes.
- Conclusion: **Palm adoption increases displacement**, timing aligned across estimators.

### 2) Mechanism via Soil Quality (New Interaction)
- Replaces national production interaction with **municipality-level soil quality**.
- **Finding:** Displacement effect **declines as soil quality increases**; CIs widen at high fertility.
- Interpretation: Violence/displacement more intense in **marginal or weak-capacity areas**, not necessarily the most fertile land — refining a simple opportunism story.

### 3) Placebos & Assumption Checks
- **Placebo period (pre-treatment)** and **equivalence** tests (with `fect`): **no spurious effects** (p ≈ 0.876; pre-ATT indistinguishable from zero).
- **Real-world placebos** (MOE **electoral violence**/**fraud**, 2002–03; C&S 2021): **no detectable effects** pre or post.  
  → Supports **specificity** of palm-related displacement vs. generalized instability.

### 4) GSCM Clarification
- Replicates `gsynth` plot; clarifies it averages in **calendar time** (not event time), thus **not** a dynamic event-study.

---

