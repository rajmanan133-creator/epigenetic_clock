# 🧬 Multi-Tissue Epigenetic Clock for Biological Age Prediction

Predicting biological age from DNA methylation data — and making it work across **blood and saliva** samples using a single model.


---

## 📖 Overview

DNA methylation patterns at specific CpG sites change predictably with age, acting as a "biological clock." Most published epigenetic clocks are trained on a single tissue (usually blood) and lose accuracy when applied to other sample types.

This project builds a **blood-trained Gradient Boosting age predictor** and extends it to **saliva samples** using a Ridge regression tissue-correction layer — achieving accuracy competitive with landmark published clocks, using far fewer training samples.

| Model | Tissue | MAE | R² |
|-------|--------|-----|----|
| Blood model | Blood | **4.78 years** | 0.86 |
| Multi-tissue model | Saliva (corrected) | **3.78 years** | 0.88 |

**Comparison to published clocks:**

| Clock | Year | MAE |
|-------|------|-----|
| Horvath | 2013 | 3.60y |
| **This project — Saliva** | 2024 | **3.78y** |
| CheekAge | 2024 | 3.87y |
| **This project — Blood** | 2024 | **4.78y** |
| Hannum | 2013 | 4.90y |
| PhenoAge | 2018 | 5.20y |
| Precious1GPT | 2023 | 5.62y |

---

## 🗂️ Datasets

Two public datasets from the [NCBI Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/), both based on the Illumina HumanMethylation450 (450K) array:

| Dataset | Tissue | Samples | Age Range | Role |
|---------|--------|---------|-----------|------|
| [`GSE40279`](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE40279) | Whole blood | 656 | 19–101 years | Model training |
| [`GSE50660`](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE50660) | Saliva | 464 | 38–67 years | Multi-tissue validation |

Both datasets are based on the same 450K array platform, enabling comparison of overlapping CpG sites across blood and saliva (the exact overlap and per-site differences are computed in `Multi-Tissue Visualization.ipynb`).

---

## 🔬 Methodology

1. **Data acquisition** — Methylation matrices are downloaded directly from the NCBI GEO FTP server via programmatic requests. Blood data (`GSE40279`) and saliva data (`GSE50660`) are each fetched and parsed from their series matrix files.
2. **Preprocessing** — Quality control (drop probes with >20% missing values), median imputation, standardization.
3. **Feature selection** — `SelectKBest` with F-regression reduces the CpG site space down to the **top 5,000** most age-correlated sites.
4. **Model training** — `GradientBoostingRegressor` (500 trees, depth=4, learning_rate=0.05) trained on blood data with a 70/15/15 train/val/test split.
5. **Multi-tissue correction** — A **Ridge regression** model learns the systematic methylation offset between blood and saliva at each selected CpG site, mapping saliva values into "blood-equivalent" space.
6. **Prediction pipeline** — `Saliva sample → Ridge correction → StandardScaler → Gradient Boosting model → Predicted age`.

---

## 📁 Repository Structure

```
epigenetic_clock/
├── notebook/
│   ├── 01_Download_Data.ipynb
│   ├── 02_Data_Exploration.ipynb
│   ├── 03_Feature_Selection.ipynb
│   ├── 04_Train_Model_Simple.ipynb
│   ├── 05_Final_Evaluation.ipynb
│   ├── 06_Predict_New_Samples.ipynb
│   └── Multi-Tissue Visualization.ipynb
├── data/
│   └── multi_tissue/
│       └── GSE50660_series_matrix.txt.gz   # downloaded locally, not committed
├── results/                                 # generated outputs (models, figures, predictions)
├── .gitignore
├── Project_Report.md
├── README.md
└── requirements.txt
```

`data/` and `results/` are populated by running the notebooks locally and are excluded from version control via `.gitignore` (methylation matrices and trained model files are too large to commit).

---

## ⚙️ Installation

```bash
git clone https://github.com/rajmanan133-creator/epigenetic_clock.git
cd epigenetic_clock
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

---

## 🚀 Usage

Launch Jupyter and run the notebooks in order (01 through 06, then the multi-tissue notebook):

```bash
jupyter notebook
```

Then open each notebook from the `notebook/` folder in sequence.

Once trained, the saved model can be used directly for inference:

```python
import pickle
import numpy as np

model = pickle.load(open("results/trained_model.pkl", "rb"))
scaler = pickle.load(open("data/scaler.pkl", "rb"))

# beta_values: array of methylation beta values for the 5,000 selected CpG sites
X_scaled = scaler.transform(beta_values.reshape(1, -1))
predicted_age = model.predict(X_scaled)[0]

print(f"Predicted biological age: {predicted_age:.1f} years")
```

For saliva samples, apply the tissue-correction step first:

```python
correction_model = pickle.load(open("results/tissue_correction/correction_model.pkl", "rb"))

blood_equivalent = correction_model.predict(saliva_beta_values.reshape(1, -1))
X_scaled = scaler.transform(blood_equivalent)
predicted_age = model.predict(X_scaled)[0]
```

---

## 📊 Key Results

- **Feature selection:** reduced to the top 5,000 CpG sites most correlated with age (top site: `cg16867657`, ELOVL2 gene)
- **Blood model:** MAE = 4.78 years, R² = 0.86, 90.9% of predictions within ±10 years
- **Multi-tissue model:** MAE = 3.78 years on saliva, representing a ~21% lower MAE than the blood-model baseline, and competitive with the Horvath (2013) and CheekAge (2024) clocks
- **Age acceleration:** Mean = −0.52 years (well-calibrated), range −15.75 to +19.16 years across the test set

---

## ⚠️ Limitations

- Modest training sample size (656 blood samples) relative to some published clocks (e.g., CheekAge used 8,000+)
- Blood dataset age distribution skewed toward older adults (mean 64 years)
- Validated on only two tissue types (blood, saliva); no mortality/outcome data available for validation
- Population diversity (ethnicity, health status) not characterized in the source datasets

---

## 📚 References

- Horvath, S. (2013). *DNA methylation age of human tissues and cell types.* Genome Biology, 14(10), R115.
- Hannum, G. et al. (2013). *Genome-wide methylation profiles reveal quantitative views of human aging rates.* Molecular Cell, 49(2), 359–367.
- Levine, M. E. et al. (2018). *An epigenetic biomarker of aging for lifespan and healthspan.* Aging, 10(4), 573–591.
- Shokhirev, M. N. et al. (2024). *CheekAge, a next-generation epigenetic buccal clock, is predictive of mortality in human blood.* Frontiers in Aging, 5.
- Trejo-Lopez, J. A. et al. (2023). *Precious1GPT: multimodal transformer-based epigenetic clock for age prediction.* Journal of Computational Biology, 30(8), 892–904.

---

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.