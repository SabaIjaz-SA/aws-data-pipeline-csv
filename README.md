# 🗂️ Data Pipeline for Processing CSV Files Using S3, Lambda, Glue, and QuickSight

---

## 📌 Overview

This project demonstrates a fully serverless data pipeline on AWS for processing and visualizing CSV files. It automates data ingestion, transformation, and visualization using core AWS services: **S3**, **Lambda**, **Glue**, and **QuickSight**.

---

## 📑 Table of Contents

- [Overview](#-overview)  
- [Key Features](#-key-features)  
- [AWS Services Used](#-aws-services-used)  
- [Project Workflow](#-project-workflow)  
- [Architecture Diagram](#-architecture-diagram)  
- [Project Explanation and Screenshots](#-project-explanation-and-screenshots)  
- [How to Reproduce](#-how-to-reproduce)  
- [Prerequisites](#-prerequisites)  
- [Learning Outcome](#-learning-outcome)  
- [Credits](#-credits)  
- [License](#-license)

---

## ✅ Key Features

- Serverless and event-driven design  
- Automated CSV ingestion and preprocessing  
- ETL using AWS Glue  
- Real-time dashboards using QuickSight  
- IAM-based secure access control

---

## 🛠️ AWS Services Used

| Service             | Role                                                    |
|---------------------|---------------------------------------------------------|
| **Amazon S3**       | Stores raw, processed, and final CSV files              |
| **AWS Lambda**      | Automatically triggered to preprocess uploaded files    |
| **AWS Glue**        | Performs ETL operations on processed data               |
| **Amazon QuickSight** | Visualizes final data with interactive dashboards       |
| **IAM Roles**       | Grants secure access to services                         |

---

## 🔁 Project Workflow

1. **CSV Upload to Raw S3 Bucket** `csv-raw-data-a`
2. **Lambda Trigger**: Preprocess and store in `csv-processed-data-b`  
3. **Glue ETL Job**: Transform and write to `csv-final-data-c`  
4. **QuickSight Dashboard**: Connects to final data for analytics  

---

## 🧩 Architecture Diagram
  
![Architecture](architecture/architecture-diagram.png)

---

## 📸 Project Explanation and Screenshots

You can find detailed explanations with screenshots in the following Word documents:

- [Setup and Configuration](screenshots/setup-and-configuration.docx)  
- [Data Ingestion and Preprocessing](screenshots/data-ingestion-and-preprocessing.docx)  
- [Data Transformation with AWS Glue](screenshots/data-transformation-with-aws-glue.docx)  
- [Data Visualization with Amazon QuickSight](screenshots/data-visualization-with-amazon-quicksight.docx)  

---

## 🧪 How to Reproduce

> These are the steps I followed to implement and test the project.

### 🔧 1. Setup S3 Buckets
- `csv-raw-data-a`  
- `csv-processed-data-b`  
- `csv-final-data-c`  

### 🧠 2. Create and Deploy Lambda Function
- Add S3 trigger for `csv-raw-data-a`  
- Upload preprocessing script  

### 🧪 3. Configure AWS Glue
- Create Glue job and ETL script  
- Connect to processed S3 bucket  
- Output to final S3 bucket  

### 📊 4. Build Dashboard in QuickSight
- Connect to S3 `csv-final-data-c`  
- Visualize trends and metrics  

---

## 📋 Prerequisites

- AWS account with permissions for S3, Lambda, Glue, QuickSight, and IAM  
- Basic knowledge of AWS services
- Python environment for Lambda script development

---

## 🧠 Learning Outcome

This project helped reinforce concepts such as:  
- Event-driven automation using S3 + Lambda  
- Data processing pipelines with Glue  
- IAM security practices  
- Visualization using QuickSight  

---

## 👩‍💻 Credits

Project inspired by the course:  
**"5 Intermediate AWS Projects" by Tech With Lucy**  

Hands-on implementation by: **Saba Ijaz**

---

## 📜 License

This implementation is for educational and portfolio purposes. The project idea belongs to **Tech With Lucy**.