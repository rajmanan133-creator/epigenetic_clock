\# Multi-Tissue Epigenetic Clock for Biological Age Prediction



\## 🧬 Overview



This project develops a multi-tissue epigenetic clock for predicting biological age using DNA methylation data.



The project uses DNA methylation datasets from blood and saliva and develops a machine learning pipeline for biological age prediction.



\## 🎯 Objectives



\- Download and process DNA methylation datasets from NCBI GEO.

\- Explore and preprocess DNA methylation data.

\- Select informative CpG sites.

\- Train a machine learning model for biological age prediction.

\- Evaluate model performance.

\- Apply tissue correction to improve cross-tissue age prediction.

\- Predict biological age for new samples.



\## 📊 Datasets



The project uses two publicly available datasets from the NCBI Gene Expression Omnibus (GEO):



\### Blood



\- Dataset: GSE87571

\- Tissue: Blood

\- Samples: 656

\- Platform: Illumina HumanMethylation450



\### Saliva



\- Dataset: GSE50660

\- Tissue: Saliva

\- Samples: 464

\- Platform: Illumina HumanMethylation450



The raw datasets are not included in this repository. They are downloaded programmatically using the first notebook.



\## 🔬 Methodology



The overall workflow is:



```text

DNA Methylation Data

&#x20;       ↓

Data Download

&#x20;       ↓

Data Exploration \& Preprocessing

&#x20;       ↓

CpG Feature Selection

&#x20;       ↓

Gradient Boosting Regression

&#x20;       ↓

Age Prediction

&#x20;       ↓

Ridge Tissue Correction

&#x20;       ↓

Cross-Tissue Biological Age Prediction

