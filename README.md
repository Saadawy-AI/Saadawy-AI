<p align="center">
  <img src="assets/banner.png" alt="Muhammad Saadawy — Data Engineering" width="100%" />
</p>

<h1 align="center">Muhammad Mostafa Saadawy Amin</h1>

<h3 align="center">Data Engineer | Big Data & Distributed Systems | Analytics Engineering</h3>

<p align="center">
  <a href="https://saadawy-portfolio.vercel.app">Portfolio</a> ·
  <a href="https://linkedin.com/in/muhammad-saadawy">LinkedIn</a> ·
  <a href="https://github.com/Saadawy-AI">GitHub</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Saadawy-AI&label=Profile%20Views&color=0e75b6&style=for-the-badge" alt="Profile views" />
</p>

---

## About

I'm a final-year **B.Sc. Computer Science & Artificial Intelligence student at Minya National University (Class of 2027)**, focused on building end-to-end data engineering solutions.

I enjoy turning raw data into reliable, analytics-ready systems — from ingestion and transformation to distributed processing, orchestration, storage, and visualization. My hands-on work spans batch and streaming pipelines, data lake architectures, dimensional modeling, and machine learning applications.

**Currently open to Data Engineering Internships and Junior Data Engineer opportunities** in Cairo, hybrid, or remote.

## Engineering Highlights

- **Distributed Big Data Platform:** Built a four-device Kubernetes (K3s) environment with three Spark worker nodes, **32 CPU cores**, and approximately **20 GiB RAM**, connected through a Tailscale mesh network.
- **Data Lake Architecture:** Implemented Bronze, Silver, and Gold storage layers on MinIO, with Spark for distributed processing and Airflow for pipeline orchestration.
- **Batch & Streaming:** Worked with Apache Spark, PySpark, Kafka, and Spark Structured Streaming to build data processing workflows.
- **Analytics Engineering:** Developed an OLTP-to-warehouse pipeline using **Star Schema** modeling, then added XGBoost-based sales forecasting and a Streamlit dashboard.
- **Applied Machine Learning:** Built end-to-end predictive applications, including a road-collision severity model with **92.6% accuracy** using CatBoost.

## Experience & Training

### Huawei Big Data Associate Trainee
**Huawei Big Data Associate Training Program**  
**August 4 – August 30, 2026** · **80 training hours** · **Final score: 95%**

Completed an intensive, hands-on program focused on Big Data technologies, distributed processing, and the Hadoop and Huawei Big Data ecosystem. The training included practical exercises and a graduation project applying the concepts in a working environment.

**Technologies covered**
- **Hadoop ecosystem:** HDFS, MapReduce, YARN
- **Distributed processing:** Apache Spark, Apache Flink
- **Data storage & querying:** Hive, HBase, SQL
- **Streaming & messaging:** Apache Kafka, Apache Flume
- **Search & coordination:** Elasticsearch, Apache ZooKeeper
- **Programming & environment:** Python, Linux, Jupyter Notebook

[View Huawei Big Data Associate Certificate](https://github.com/Saadawy-AI/Certifications/blob/main/09_Huawei_Big_Data_Associate_Certificate.pdf)

---

## Certifications

| Certification | Issuer | Result / Date |
|---|---|---|
| [Huawei Big Data Associate](https://github.com/Saadawy-AI/Certifications/blob/main/09_Huawei_Big_Data_Associate_Certificate.pdf) | Huawei | **95% · 80 hours · Aug 2026** |
| [Microsoft Data Engineer — DEPI](https://github.com/Saadawy-AI/Certifications/blob/main/02_DEPI_Microsoft_Data_Engineer_Certificate_of_Achievement.pdf) | MCIT / Digital Egypt Pioneers Initiative | Jun–Dec 2025 |
| [DEPI Top Performer Recognition](https://github.com/Saadawy-AI/Certifications/blob/main/01_DEPI_Microsoft_Data_Engineer_Top_Performer_Recognition.pdf) | Ministry of Communications & Information Technology | 2025 |
| [Machine Learning for Data Analysis](https://github.com/Saadawy-AI/Certifications/blob/main/03_NTI_Machine_Learning_for_Data_Analysis_Certificate_of_Achievement.pdf) | NTI — Digital Egypt Youth Program | **92% · 2025** |
| [Business English Track — DEPI Star Certified](https://github.com/Saadawy-AI/Certifications/blob/main/04_DEPI_English_Business_Track_Certified.pdf) | DEPI / OTO Courses | 2025 |
| [Build with AI](https://github.com/Saadawy-AI/Certifications/blob/main/05_Build_with_AI_GDG_Certificate.pdf) | GDG OnCampus — Arab Open University | 2026 |
| [The Principles of Writing Clean Code](https://github.com/Saadawy-AI/Certifications/blob/main/06_Mahara_Tech_Clean_Code_Certificate.pdf) | Mahara-Tech / ITI | 2026 |
| [Business Plan & Financial Feasibility](https://github.com/Saadawy-AI/Certifications/blob/main/07_Edraak_Business_Plan_Financial_Feasibility.pdf) | Edraak | 2024 |
| [AI and Personal Brand](https://github.com/Saadawy-AI/Certifications/blob/main/08_The_Way_Foundation_AI_Personal_Brand.pdf) | The Way Foundation | 2024 |

[Explore all certificates](https://github.com/Saadawy-AI/Certifications)

---

## Featured Projects

### 1. FHVHV Distributed Data Cluster — Big Data & ML Platform
An end-to-end platform for NYC For-Hire Vehicle trip-duration prediction, deployed across a **four-device K3s cluster**. It brings together distributed data processing, lake storage, orchestration, streaming infrastructure, and machine learning.

**Highlights**
- Kubernetes (K3s) across four physical devices connected with Tailscale.
- Three Spark worker nodes with 32 total CPU cores and approximately 20 GiB RAM.
- MinIO data lake with Bronze, Silver, and Gold layers.
- PySpark processing and distributed regression experiments.
- Airflow orchestration, Kafka streaming, PostgreSQL metadata, and a Streamlit analytics dashboard.

**Stack:** Kubernetes · Apache Spark · PySpark · Airflow · Kafka · MinIO · PostgreSQL · Tailscale · Docker · Python

[Repository](https://github.com/Saadawy-AI/fhvhv-distributed-data-cluster) · [Live Dashboard](https://fhvhv-distributed-data-cluster.streamlit.app/)

### 2. IKEA Shopping — Data Engineering & ML Platform
An end-to-end analytics platform that extends an operational Java Swing and SQL Server application with synthetic transactional data, a dimensional ETL pipeline, sales forecasting, and a deployed dashboard.

**Highlights**
- Generated realistic sales data covering 18 months.
- Transformed OLTP data into a **Star Schema** with fact and dimension tables.
- Built an XGBoost model for daily sales forecasting.
- Delivered an interactive Streamlit dashboard for actual-versus-forecast analysis.

**Stack:** Java · SQL Server · Python · Pandas · SQLite · XGBoost · Streamlit

[Repository](https://github.com/Saadawy-AI/Ikea-Shopping-Data-ML-Platform) · [Live Dashboard](https://saadawy-ai-ikea-shopping-dashboardapp-kpdswe.streamlit.app/)

### 3. Smart City — Real-Time Data Pipeline
A real-time streaming platform that simulates a smart-city IoT environment, including vehicle telemetry, traffic, weather, GPS, and emergency events.

**Highlights**
- Kafka-based event ingestion and messaging.
- Spark Structured Streaming for real-time processing.
- Containerized services using Docker Compose.

**Stack:** Python · Apache Kafka · Apache Spark · Spark Structured Streaming · Docker

[Repository](https://github.com/Saadawy-AI/SmartCity)

### 4. Road Collision Severity Prediction
A machine learning application that predicts road-collision severity from accident and environmental features.

**Highlights**
- Data cleaning, exploratory analysis, and feature engineering.
- Model benchmarking and hyperparameter tuning.
- **CatBoost achieved 92.6% accuracy** on the evaluated dataset.
- Interactive Streamlit application for predictions.

**Stack:** Python · Pandas · NumPy · Scikit-learn · CatBoost · Streamlit

[Repository](https://github.com/Saadawy-AI/Road-Collisions-ML) · [Live App](https://road-collision-severity-app.streamlit.app/)

### More Projects
- [Spam Email Classifier](https://github.com/Saadawy-AI/spam-classifier-streamlit) — NLP classification with TF-IDF and a deployed Streamlit interface.
- [FIFA 2022 Players Clustering](https://github.com/Saadawy-AI/FIFA-2022-Players-clustering) — exploratory analysis and unsupervised player segmentation.
- [Breast Cancer Classification](https://github.com/Saadawy-AI/Breast-Canser-Model) — machine learning classification using the Wisconsin Breast Cancer dataset.

---

## Technical Skills

| Area | Technologies |
|---|---|
| **Programming** | Python, SQL, Java, C++, C# |
| **Data Engineering** | ETL / ELT, Data Warehousing, Star Schema, Data Modeling, Batch Processing |
| **Big Data & Streaming** | Apache Spark, PySpark, Kafka, Flink, Hadoop, HDFS, MapReduce, YARN, Hive, HBase, Flume |
| **Orchestration & Storage** | Apache Airflow, dbt, MinIO, Delta Lake, PostgreSQL, MySQL, SQL Server, SQLite |
| **Machine Learning** | Scikit-learn, XGBoost, CatBoost, LightGBM, Feature Engineering, Model Evaluation, NLP |
| **Cloud & DevOps** | Azure Data Factory, Azure Synapse Analytics, Azure Databricks, Azure Stream Analytics, Docker, Kubernetes (K3s), GitHub Actions |
| **Tools** | Git, Linux, Jupyter Notebook, Streamlit, Tailscale |

## Education

**B.Sc. in Computer Science & Artificial Intelligence**  
Minya National University (MNU)  
Expected graduation: **2027**

---

## GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats-gilt-three-78.vercel.app/api?username=Saadawy-AI&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats-gilt-three-78.vercel.app/api/top-langs/?username=Saadawy-AI&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Saadawy-AI&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />
</p>

---

## Connect

<p align="center">
  <a href="https://saadawy-portfolio.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-36BCF7?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/muhammad-saadawy">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Saadawy-AI">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="mailto:elsameenm@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="center">
  <i>Building reliable data systems that turn complex data into useful decisions.</i>
</p>
