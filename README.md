# -Real-Estate-Data-Pipeline
Built an end-to-end Real Estate Data Pipeline using Python, AWS S3, Apache Airflow, Snowflake, and Power BI. Automated data extraction, transformation, and loading (ETL) workflows with scalable cloud architecture and interactive dashboards for real estate analytics and insights.


### Real Estate Data Pipeline with AWS, Airflow, Snowflake & Power BI
### 🏗️ Architecture
<img width="1246" height="590" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/d36d20f4-3089-4811-a2ba-bcc927d53f5c" />
Extract real estate data using Python scripts from Redfin API
Store raw data in AWS S3 bucket
Transform and clean data using Python
Store transformed data in another S3 bucket
Use Snowpipe to automatically load data into Snowflake
Create analytical dashboards in Power BI
Orchestrate the entire workflow using Apache Airflow on AWS EC2

### Tech Stack
Technology	Purpose
Python	Data Extraction & Transformation
AWS S3	Cloud Storage
Apache Airflow	Workflow Orchestration
AWS EC2	Airflow Hosting
Snowflake	Cloud Data Warehouse
Snowpipe	Automated Data Loading
Power BI	Data Visualization
Redfin API	Real Estate Data Source

### Features
Automated ETL pipeline
Cloud-based architecture
Raw & transformed data storage
Workflow scheduling with Airflow
Automated Snowflake ingestion using Snowpipe
Scalable and modular pipeline design
Interactive Power BI dashboards
Real estate market analytics and insights

### Project Workflow
1️⃣ Data Extraction

Python scripts fetch real estate market data from the Redfin API.

2️⃣ Raw Data Storage

Extracted raw JSON/CSV data is stored in an AWS S3 bucket.

3️⃣ Data Transformation

Data cleaning and transformation are performed using Python.

4️⃣ Transformed Data Storage

Processed datasets are uploaded to another S3 bucket.

5️⃣ Data Loading

Snowpipe automatically detects new files from S3 and loads them into Snowflake tables.

6️⃣ Data Visualization

Power BI connects with Snowflake to create dashboards and reports.

###  Dashboard Insights

The Power BI dashboard provides insights such as:

Housing price trends
Market performance analysis
Regional comparisons
Property sales analytics
Real estate growth patterns

### Airflow DAG Automation

Apache Airflow automates the pipeline tasks including:

Data extraction
File upload to S3
Data transformation
Snowflake loading process
Monitoring and scheduling

### Project Structure
real-estate-data-pipeline/
│
├── dags/
├── scripts/
├── data/
├── transformed_data/
├── airflow/
├── powerbi/
├── screenshots/
├── requirements.txt
└── README.md
