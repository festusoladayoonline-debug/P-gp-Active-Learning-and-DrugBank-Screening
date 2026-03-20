# Active Learning for P‑gp Inhibitor Discovery & DrugBank Virtual Screening

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![RDKit](https://img.shields.io/badge/RDKit-2023.09.3-green.svg)](https://www.rdkit.org/)

This repository contains two Jupyter notebooks that implement an **active learning** pipeline for predicting P‑glycoprotein (P‑gp) inhibitors and then using the trained model to screen DrugBank compounds for repurposing candidates.

- **Notebook 1 (`01_Active_Learning_P-gp.ipynb`)**  
  Simulates an active learning workflow using ChEMBL data to build a Random Forest classifier for P‑gp inhibition. It demonstrates that uncertainty‑based sampling can reduce the number of experimental labels needed to achieve a target model performance by ~15%.

- **Notebook 2 (`02_Active_Learning_P-gp-Drugbank_Screening.ipynb`)**  
  Loads the final model from Notebook 1 and screens all drug‑like compounds in DrugBank, ranking them by their predicted probability of being a potent P‑gp inhibitor. The top candidates are saved for further investigation.

---

## Table of Contents
- [Overview](#overview)
- [Methodology](#methodology)
- [Results](#results)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Usage](#usage)
- [Repository Structure](#repository-structure)
- [File Descriptions](#file-descriptions)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview

P‑glycoprotein (P‑gp) is a major efflux transporter that contributes to multidrug resistance in cancer, limiting the efficacy of many chemotherapeutics. Identifying inhibitors of P‑gp is crucial for overcoming resistance, but experimental screening is expensive and time‑consuming.

**Active learning** offers a way to build predictive models with fewer labeled examples by iteratively selecting the most informative compounds to label next. This project simulates an active learning pipeline for P‑gp inhibition using publicly available ChEMBL data. After building a robust classifier, we virtually screen all drug‑like compounds in DrugBank to identify potential repurposing candidates.

The results show that active learning reduces the number of required experimental labels by **15.4%** to reach an AUC of 0.90, compared to random sampling. The final model ranks thousands of DrugBank compounds; the top candidates are provided for experimental validation.

---

## Methodology

### Notebook 1 – Active Learning Simulation
1. **Data Acquisition**  
   - Retrieve P‑gp activity data (IC50) from ChEMBL for target `CHEMBL4302`.
   - Filter for `standard_type='IC50'`, `standard_units='nM'`, and `standard_relation='='`.
   - Obtain canonical SMILES and standardize them (uncharge, largest fragment, remove stereochemistry).

2. **Class Definition**  
   - Potent inhibitor: `pIC50 ≥ 6.0` (class 1)  
   - Non/weak inhibitor: `pIC50 < 5.0` (class 0)  
   - Intermediate values are discarded to create a balanced classification problem.

3. **Feature Engineering**  
   - Compute Morgan fingerprints (radius 2, 1024 bits) for each compound.

4. **Active Learning Simulation**  
   - Split data into an initial labeled set (10% of the pool) and a test set (20% of all data).  
   - For each iteration:
     - Train a Random Forest on currently labeled data.
     - Evaluate on the test set (AUC).
     - Select the 20 most uncertain compounds from the unlabeled pool using **margin‑based uncertainty** (1 – |p – 0.5|).
     - Add them to the labeled set.
   - Compare with a random sampling baseline.

5. **Final Model**  
   - Train a final Random Forest on **all** ChEMBL data and save it (`final_model.pkl`) for use in Notebook 2.

### Notebook 2 – DrugBank Virtual Screening
1. **Load Model and ChEMBL Data**  
   - Load the saved Random Forest model.  
   - Load the ChEMBL canonical SMILES to later remove overlapping compounds.

2. **DrugBank Data Preparation**  
   - Load `drugbank.csv` and standardize SMILES using the same protocol.  
   - Filter for drug‑like properties: MW 200–800, rotatable bonds ≤ 10, no metal atoms.  
   - Remove compounds that appear in the ChEMBL training set.

3. **Fingerprint Computation & Prediction**  
   - Compute Morgan fingerprints for the filtered DrugBank compounds (same parameters).  
   - Predict the probability of being a potent inhibitor for each compound.

4. **Ranking & Validation**  
   - Rank compounds by predicted probability.  
   - Check the ranks of known P‑gp inhibitors (Verapamil, Elacridar, etc.) to validate the model.

5. **Output**  
   - Save the top 100 candidates with DrugBank IDs, drug groups, SMILES, and probabilities.

---

## Results

| Metric | Active Learning | Random Sampling |
|--------|-----------------|-----------------|
| Labels needed to reach AUC 0.90 | 219 | 259 |
| Reduction | – | **15.4%** |

- **Active learning** significantly reduced the number of experimental labels required to achieve the same model performance.
- The final model, trained on all ChEMBL data, was used to screen 8,342 drug‑like compounds from DrugBank.
- **Top 100 candidates** are saved in `outputs/top100_repurposing_candidates.csv`.
- Known potent inhibitor **Elacridar (DB11845)** ranked #150 with a high predicted probability (0.600), supporting the model’s validity.

---

## Getting Started

### Prerequisites
- Python 3.9 or later
- [RDKit](https://www.rdkit.org/) (2023.09.3 or later)
- [ChemBL web resource client](https://github.com/chembl/chembl_webresource_client)
- scikit‑learn, pandas, numpy, matplotlib, seaborn, tqdm, joblib

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/p-gp-active-learning.git
   cd p-gp-active-learning
