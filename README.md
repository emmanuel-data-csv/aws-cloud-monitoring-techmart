# AWS Cloud Monitoring – TechMart

## Project Overview

An academic cloud computing portfolio project exploring scalable AWS infrastructure, performance monitoring, load testing, and cost optimization for a fictional e-commerce company.

## Project Objectives

* Explore scalable and highly available cloud infrastructure.
* Monitor application performance using Amazon CloudWatch.
* Evaluate application workloads using Apache JMeter.
* Analyze response times, throughput, and error rates.
* Identify opportunities for cloud cost optimization.

## Technologies

* Amazon Web Services (AWS)
* Amazon EC2
* Amazon CloudWatch
* Amazon RDS
* Amazon CloudFront
* Amazon SNS
* AWS Auto Scaling
* Elastic Load Balancing
* Apache JMeter

## Performance Analysis

The following results are reported in the CLCS 615 academic case study; they have not been independently reproduced for this portfolio.

| Metric | Normal load | Peak load |
| --- | ---: | ---: |
| Concurrent users | 10 | 38 |
| Requests | 2,529 | 9,170 |
| Average response time | 158 ms | 157 ms |
| 95th-percentile response time | 159 ms | 159 ms |
| Throughput (requests/sec) | 8.5 | 30.7 |
| Error rate | 0% | 0% |

Throughput increased approximately 3.61 times while the 95th-percentile latency remained stable. The peak test met the two-second response-time target. A separate controlled stress test, using a temporarily lowered CPU target, reported scale-out from two to three instances; the 38-user test itself did not trigger scaling. The reported RDS Multi-AZ failover took 61.14 seconds.

## Cloud Cost Optimization

| Estimated cost | Amount (USD) |
| --- | ---: |
| Baseline monthly cost | $315.50 |
| Optimized monthly cost | $266.63 |
| Potential monthly savings | $48.87 |
| Potential annual savings | $586.44 |
| Potential reduction | 15.49% |

The proposed saving depends on reviewing 30 days of database utilization and removing the read replica only if reporting demand does not justify it. Multi-AZ availability is retained. These are modeled estimates, not actual billing savings. The cost model represents the proposed full design, not necessarily the smaller test environment.

## AWS Architecture

![TechMart AWS Architecture](architecture/aws-architecture.png)

## CloudWatch Monitoring

![CloudWatch Dashboard](screenshots/cloudwatch-dashboard.png)

## Performance Testing

### Normal Load – 10 Concurrent Users

![JMeter Normal Load](screenshots/jmeter-normal-load.jpg)

### Peak Load – 38 Concurrent Users

![JMeter Peak Load](screenshots/jmeter-peak-load.png)

### Peak-Load Monitoring

![CloudWatch Peak Load](screenshots/cloudwatch-peak-load.png)

## Infrastructure Scalability

![Automatic Scaling](screenshots/auto-scaling.png)

## Database High Availability

![RDS Failover](screenshots/rds-failover.png)

## Skills Demonstrated

* Cloud architecture and monitoring
* Performance and KPI analysis
* Load testing concepts
* Cloud cost analysis
* Infrastructure scalability
* Technical documentation

## Project Status

Academic portfolio project in development. Independent testing and validation are planned.

## Author

Emmanuel Emedeke

Master of Science in Data Analytics
University of Maryland Global Campus
