<h1 align="center">Hi, I'm Arya Jadhav 👋</h1>

<p align="center">
  <strong>Built Data pipelines and ML systems for fraud detection and medical AI | 2× IEEE first author | Hackathon winner</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/arya-jadhav-b979a2250/">
    <img src="https://img.shields.io/badge/LinkedIn-Arya%20Jadhav-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn">
  </a>
</p>

## About Me

I'm pursuing a B.Tech in Artificial Intelligence and Data Science at Vishwakarma Institute of Information Technology, Pune.

I enjoy taking machine learning ideas beyond a model notebook—building the data pipelines, evaluation workflows, APIs, and deployment pieces that make them useful. My work spans fraud detection, healthcare AI, federated learning, and LLM-powered systems.

I’m especially interested in:
- Building leakage-safe, well-evaluated ML pipelines.
- Applying AI to consequential problems such as financial crime and healthcare.
- Developing dependable systems with clear monitoring, explainability, and human oversight.
- Building data pipelines, MLOps workflows, and agentic AI systems.

## Featured Projects

### [Sentinel AI — AML Investigation Platform & Data Pipeline](https://github.com/Arya036/AML_investigation_detection)

An AML investigation platform built on its own batch data pipeline. Fixed-threshold AML rules bury compliance officers in false positives and miss mule networks, round-tripping, and structuring spread across accounts. Sentinel scores transactions, traces multi-hop fund flows, and drafts citation-backed Suspicious Transaction Reports for human review.

**[Live demo](https://aml-investigation-detection.vercel.app/)**

**Data engineering** (pipeline repo: [sentinel-data-pipeline](https://github.com/Arya036/sentinel-data-pipeline))
- Engineered a decoupled **batch ELT pipeline** (DuckDB, Parquet, Airflow) with **Bronze/Silver/Gold medallion layers**, day-partitioned Parquet with batch-ID lineage, and **idempotent partition rewrites**.
- Added **6 data-quality gates** that route bad rows to a quarantine table, with a **Bronze = Silver + Quarantine reconciliation check**. **9 pytest tests** cover the pipeline.
- Modeled a **Kimball star schema** (1 fact, 4 dimensions) and computed velocity features with **SQL window functions** into a **49-feature offline feature store**, parity-tested against the Python feature code.
- Remapped **499K PaySim records** to an Indian banking schema in indexed SQLite, with a time-based split and training-only graph features to prevent leakage.
- Built an **Airflow DAG** that triggers retraining and registers a challenger model in MLflow.

**Machine learning & agent**
- Achieved **0.9666 ROC-AUC** and **0.7224 PR-AUC** on a time-based holdout at **1.8% fraud prevalence**.
- Trained a class-weighted XGBoost model with SHAP, and built NetworkX 4-hop fund tracing, mule scoring, and cycle detection.
- Built RAG over **1,088 regulatory chunks** and a **LangGraph ReAct agent** with five tools, guardrails requiring 3+ tools and a verified citation, and a deterministic fallback if the LLM fails.

**MLOps & monitoring**
- Added prediction logging, **PSI drift alerts (0.25)**, an MLflow champion/challenger registry, and Modal retraining gated on drifted and canonical test sets.
- Set up GitHub Actions CI.

### [SilicoSense — Silicosis Screening & Reporting](https://github.com/Arya036/Industry_project_rises_ai)

An AI-assisted chest X-ray screening project for occupational silicosis, built in collaboration with Rises.io. It combines image classification, explainability, and clinical report generation.

- Trained an **EfficientNet-B4** classifier on SilicoData and augmented VinDr-CXR to separate silicosis from tuberculosis and normal scans, reaching **0.8888 test AUC**, **87.9% sensitivity**, and **77.5% specificity** on a held-out test set.
- Built a **multi-label classifier for 8 radiological findings** (consolidation, fibrosis, cavity, nodules, and more) with per-class thresholds calibrated from k-fold cross-validation AUC.
- Engineered a **lung-masked Grad-CAM** pipeline (OpenCV morphology and anatomical exclusion zones) that suppresses non-lung attention and produces clinically interpretable heatmaps.
- Fine-tuned **MedGemma 4B** with **LoRA** adapters (4-bit quantization) for structured radiology-report generation, served as a REST API on a Kaggle GPU via ngrok.
- Packaged the application with Flask and Docker.

### [Bone Age Prediction Ensemble](https://github.com/Arya036/Bone_age_Detection)

A pediatric bone-age regression project that ensembles ResNet-50, EfficientNet-B4, and DenseNet-169 to estimate bone age from X-rays.

- Achieved **0.6572 years (~6.7 months) MAE** on the official evaluation set.
- Built **gender-aware feature fusion** and a production inference pipeline with image preprocessing.
- **Led a 5-member team** across architecture, ensemble tuning, and deployment compliance.
- Won **1st Prize** in the Bone Age Track at the NHA × IIT Kanpur × ICMR Federated Intelligence Hackathon.

## Research & Publications

- **Privacy-Preserving Federated Learning for Multi-Disease ICU Outcome Prediction** — First author, 2nd IEEE International Conference on Computing, Communication and Green Engineering (CCGE-2026), May 2026.
  - Built a multi-task neural network across **10 federated hospitals** on **70,240 MIMIC-IV v3.1 ICU patients**, predicting 5 clinical outcomes at once without sharing raw patient data.
  - Engineered non-IID partitioning from real ICU care-unit assignments (16–25× prevalence variation). Adaptive Differential Privacy recovered **98.2% of centralized performance** (AUC 0.8949 vs 0.9127).
- **AI-Based Intrusion Detection Using Ensemble Learning** — First author, IEEE International Conference on Blockchain and Distributed Systems Security (ICBDS-2025), Kolhapur, India, October 2025.
  - Proposed a stacking ensemble (Random Forest, XGBoost, SVM) with SMOTE on UNSW-NB15 for imbalanced multi-class classification.

## Awards

- **1st Prize**, Bone Age Track — NHA × IIT Kanpur × ICMR Federated Intelligence Hackathon.
- Awarded **INR 1.8 lakh** with the winning team.

## Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite_%7C_DuckDB-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Data Engineering**  
![ELT/ETL Pipelines](https://img.shields.io/badge/ELT%2FETL_Pipelines-555555?style=flat-square)
![Medallion Architecture](https://img.shields.io/badge/Medallion_Architecture-555555?style=flat-square)
![Star Schema](https://img.shields.io/badge/Star_Schema-555555?style=flat-square)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-333333?style=flat-square)
![Data Quality](https://img.shields.io/badge/Data_Quality-555555?style=flat-square)
![Feature Engineering](https://img.shields.io/badge/Feature_Engineering-555555?style=flat-square)
![Leakage-Safe Splitting](https://img.shields.io/badge/Leakage--Safe_Splitting-555555?style=flat-square)
![PSI Drift Monitoring](https://img.shields.io/badge/PSI_Drift_Monitoring-555555?style=flat-square)

**Cloud, MLOps & Backend**  
![AWS](https://img.shields.io/badge/AWS-S3_%7C_EC2_%7C_Lambda_%7C_SageMaker-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Modal](https://img.shields.io/badge/Modal-7FEE64?style=flat-square&logoColor=black)

**Machine Learning & Deep Learning**  
![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-555555?style=flat-square)
![EfficientNet](https://img.shields.io/badge/EfficientNet-555555?style=flat-square)
![Stacking Ensembles](https://img.shields.io/badge/Stacking_Ensembles-555555?style=flat-square)
![SMOTE](https://img.shields.io/badge/SMOTE-555555?style=flat-square)

**GenAI & Agents**  
![LangGraph](https://img.shields.io/badge/LangGraph_(ReAct)-1C3C3C?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-ChromaDB-555555?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![LoRA Fine-Tuning](https://img.shields.io/badge/LoRA_Fine--Tuning-555555?style=flat-square)
![OpenAI / Gemini API](https://img.shields.io/badge/OpenAI_%2F_Gemini_API-412991?style=flat-square)

**Research & Medical AI**  
![Federated Learning](https://img.shields.io/badge/Federated_Learning-555555?style=flat-square)
![Differential Privacy](https://img.shields.io/badge/Differential_Privacy-555555?style=flat-square)
![Grad-CAM](https://img.shields.io/badge/Grad--CAM-555555?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![DICOM](https://img.shields.io/badge/DICOM-555555?style=flat-square)
![MIMIC-IV](https://img.shields.io/badge/MIMIC--IV-555555?style=flat-square)

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arya%20Jadhav-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/arya-jadhav-b979a2250/)
