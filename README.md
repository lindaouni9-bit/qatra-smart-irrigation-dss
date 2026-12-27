# QATRA — Smart Irrigation Decision Support System

An end-to-end Decision Support System combining **Talend ETL**, a **PostgreSQL Star Schema Data Warehouse**, **Power BI** dashboards, and a **two-stage Machine Learning pipeline** trained on 5,000 agricultural records to classify farm irrigation efficiency and help optimize water usage.

## Key Results
* **Core Insight:** Strong negative correlation (**−0.72**) between water usage and crop yield—over-irrigation reduces productivity.
* **Unsupervised Label Engineering:** **KMeans (k=2)** separated farms into two balanced groups:
  * **Efficient (47.64%):** ~35,258 m³ avg water usage | **36.59 tons** avg yield
  * **Inefficient (52.36%):** ~80,039 m³ avg water usage | **9.37 tons** avg yield
* **Supervised Classification (Best Model):** **Random Forest** achieved **99.70% accuracy**, **99.58% precision**, **99.79% recall**, and **99.69% F1-score** (only 3 misclassifications out of 1,000 test records), outperforming SVM (99.00%) and KNN (99.10%).

## Architecture & Tech Stack
* **Dataset:** Smart Agriculture Features CSV (5,000 records, 10 features, 0 missing values, 0 outliers)
* **ETL Layer:** Talend (4 sequential jobs feeding dimensions and facts)
* **Data Warehouse:** PostgreSQL Star Schema (`Fact_Irrigation`, `Dim_Crop`, `Dim_Farm`, `Dim_Date`)
* **Visualization:** Power BI interactive dashboards
* **Machine Learning:** Python, scikit-learn (StandardScaler, PCA, KMeans, DBSCAN, Agglomerative Clustering, Random Forest, SVM, KNN)

## Files in This Repository
* `Qatra_Presentation.pdf` – Full project presentation (readable directly in the browser)
* `Qatra_Presentation.pptx` – PowerPoint source file

## Team
Built by **Linda Ouni**, Azza Jouini, Hanna Hmouda, Salsabil Ben ElHadj, Firas Ben Salem, and Salah Chebbi.
