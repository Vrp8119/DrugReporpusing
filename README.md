# Drug Repurposing via Adverse Effect Profile Similarity (SIDER)

Computational identification of drug repurposing candidates using side effect profile similarity from the SIDER 4.1 database.

## Overview

This project implements the hypothesis from [Campillos et al. (2008)](https://www.science.org/doi/10.1126/science.1158140) that drugs sharing similar adverse drug reaction (ADR) profiles likely share molecular targets — and therefore may have overlapping therapeutic indications. Adverse effects are treated as **implicit human phenotypes** that encode biological information not captured in vitro.

## Dataset

**SIDER 4.1** (Side Effect Resource) — ~1,430 approved drugs with side effects and indications extracted from drug labels, coded in MedDRA terminology. Analysis uses **Preferred Term (PT)** level to reduce redundancy.

Required files (download from [sideeffects.embl.de](http://sideeffects.embl.de/)):


## Methodology

### Level 1 — Retrospective Validation
For each drug, retrieve the *k* most similar neighbors by cosine similarity of their binary ADR vectors. Evaluate whether those neighbors share known therapeutic indications with the query drug.

**Metrics:** Precision@k, Recall@k, MAP — compared against a random baseline.

### Level 2 — Hold-out Generalization
For drugs with ≥2 known indications, hold out one indication and test whether it appears among the top-k neighbors' indications. Simulates the real drug repurposing discovery scenario.

**Metric:** Recall@k for held-out indications vs. random baseline.

### Level 3 — Repurposing Hypothesis Generation
For the 3 most frequent therapeutic indications, score all unlabeled drugs by their mean cosine similarity to drugs already labeled with that indication.

## Requirements

```bash
pip install numpy pandas scikit-learn matplotlib seaborn
```

Python 3.8+

## Usage

1. Download SIDER 4.1 files and place them in the project root.
2. Open `drug_repurposing_sider.ipynb` in Jupyter.
3. Run all cells in order. Outputs are saved to `outputs/`.

## Limitations

- Binary ADR vectors ignore frequency and severity of side effects.
- Repurposing candidates are **computational hypotheses** requiring experimental validation.

## References

Campillos et al. (2008). Drug target identification using side-effect similarity. *Science*, 321(5886), 263–266.

Kuhn et al. (2016). The SIDER database of drugs and side effects. *Nucleic Acids Research*, 44(D1), D1075–D1079.

---
*Part of an MSc in Data Science project exploring computational approaches to drug discovery.*