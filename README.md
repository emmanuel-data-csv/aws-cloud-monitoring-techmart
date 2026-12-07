# TechMart — AWS Cloud Monitoring and Performance Analytics

AWS cloud monitoring and performance analytics project using Amazon CloudWatch, Apache JMeter, Auto Scaling, and cost optimization.

## Overview

TechMart is a portfolio project for monitoring a cloud-hosted e-commerce application on AWS. The goal is to detect performance problems early, scale capacity automatically when demand rises, and keep cloud costs under control — without over-provisioning.

This repository is a work in progress. It is private until the final version is reviewed and approved.

## What this project covers

- **Monitoring with Amazon CloudWatch**
  - Metrics: CPU utilization, memory utilization, disk I/O, network latency, request count, error rate, and response time
  - CloudWatch dashboards for application and infrastructure health
  - CloudWatch alarms to alert on threshold breaches
  - CloudWatch Logs for application and system logs

- **Performance testing with Apache JMeter**
  - Load tests that simulate normal traffic and peak traffic
  - Test plans for key user journeys, such as browsing, searching, and checkout
  - Results used to set realistic alarm thresholds and scaling policies

- **Auto Scaling**
  - Auto Scaling groups that add capacity when demand rises and remove it when demand falls
  - Scaling policies based on CloudWatch metrics, such as CPU utilization
  - Health checks so unhealthy instances are replaced automatically

- **Cost optimization**
  - Right-sizing instances based on observed utilization, not guesses
  - Using on-demand capacity for baseline traffic and scaling out only for peaks
  - Storage tiering and cleanup of unused resources
  - AWS Budgets and Cost Explorer to track spend against the plan

## Project structure

```
.
├── README.md
├── cloudwatch/        # Dashboards, alarms, and log configuration (to be added)
├── jmeter/            # JMeter test plans and test results (to be added)
├── autoscaling/       # Auto Scaling and infrastructure configuration (to be added)
└── docs/              # Cost optimization notes and architecture diagrams (to be added)
```

## Status

- Repository created: private
- README: added
- CloudWatch dashboards and alarms: to be added
- JMeter test plans: to be added
- Auto Scaling configuration: to be added
- Cost optimization analysis: to be added

## Author

Emmanuel Emedeke — Aspiring Data Analyst | SQL, Python, Tableau | ETL & Machine Learning Projects

GitHub: https://github.com/emmanuel-data-csv
