# Customer_Behavior_Analysis
End-to-End Customer Behavior Analytics Pipeline: A full-stack data project integrating Python (Colab) for ETL, Supabase (PostgreSQL) for cloud data warehousing, and Power BI for interactive business intelligence. Features automated data cleaning, relational database migration, and SQL-driven insights into customer acquisition and retention trends.
### The Objective
The goal was to transform raw, unstructured customer data into actionable business insights by building a scalable data pipeline that bridges the gap between data science and cloud database management.

### The Technical Journey
Data Orchestration: Used Python in Google Colab to perform exploratory data analysis (EDA), handling complex data cleaning tasks and feature engineering.

Cloud Integration: Established a secure connection to a Supabase instance using the psycopg2 and sqlalchemy libraries, enabling the migration of local DataFrames into a production-ready PostgreSQL environment.

Database Engineering: Leveraged SQL within the Supabase interface to perform advanced queries and data modeling, ensuring the dataset was structured for high-performance reporting.

Interactive Visualization: Developed a comprehensive Power BI dashboard by establishing a live connection to the PostgreSQL database, providing real-time visibility into customer behavior metrics.

### Core Features
Automated ETL: Python scripts that clean and push data to the cloud in one flow.

Relational Mapping: Proper schema design within PostgreSQL for data integrity.

KPI Tracking: Dashboard visualizations for churn analysis, purchase frequency, and demographic segmentation.
