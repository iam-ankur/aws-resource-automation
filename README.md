# aws-resource-automation
Serverless AWS automation system that monitors EC2 utilization and automatically manages resources to improve efficiency and reduce operational overhead.
# 🚀 AWS Resource Automation

## 📌 Overview
This project automates AWS EC2 resource management using Python and Boto3. It monitors CPU utilization and automatically stops idle instances to optimize cloud costs and improve operational efficiency.

## 🛠️ Tech Stack
- Python
- AWS Lambda
- Amazon EC2
- Amazon CloudWatch
- Boto3

## ⚙️ Features
- Automated EC2 start/stop
- CPU utilization monitoring
- Cost optimization by stopping idle instances
- Serverless execution using Lambda

## 🧠 How It Works
1. Lambda function runs on schedule.
2. Fetches EC2 instances.
3. Checks CPU utilization using CloudWatch.
4. Stops instances below threshold.

## 📂 Project Structure
