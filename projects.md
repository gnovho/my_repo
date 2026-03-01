---
layout: page
title: Projects
permalink: /projects/
---

## Professional Projects

### Senior Data Scientist / ML Engineer @ Manabie (May 2022 - Present)

#### ML Platform Setup
Built a unified ML platform enabling teams to train, track, and deploy models without deep MLOps expertise.

**Technology Stack**: Pachyderm (data versioning), MLflow (experiment tracking), KServe (autoscaling inference), Google Cloud Storage, Helm, Kubernetes, Git-based CI/CD

**Impact**:
- Reduced monthly cloud spend from $30k to ~$2k
- Model onboarding time reduced from days to under an hour
- Scalable, vendor-agnostic foundation ready for GPU and multi-cluster expansion

#### Content Digitization
Automated the conversion of educational resources from multiple formats into standardized CSV structure for system integration.

**Achievements**:
- 88% recall rate in extracting Math and English content, including complex images and figures
- Reduced manual processing time by 60%
- Implemented automated evaluation tests and module-level consistency checks

#### Auto-Scheduling for Students and Teachers
Developed automated scheduling solution to replace manual timetable creation for learning centers.

**Technology**: Constraint Programming algorithm, optimized DevOps processes

**Impact**:
- Reduced scheduling time by 85% (from 7 hours to 45 minutes per run)
- Operational costs: approximately $1 per schedule
- Led small team to build user-friendly interface

#### Data Pipeline Management
**Streaming Layer**: Hardened Kafka + Debezium CDC feeds with KSQL transformations for sub-second event enrichment

**Batch Layer**: Introduced Airflow-orchestrated Spark jobs for heavy aggregations

**Impact**:
- End-to-end latency dropped by ~70%
- Cluster workload halved
- Pipeline now scales effortlessly

### Data Scientist @ Momo e-wallet (May 2019 - May 2022)

#### eKYC Fraud Detection
Built OCR + fuzzy-matching pipeline with face recognition to flag duplicate national-ID cards in onboarding flow.

**Technology**: Python, Kubernetes microservices, REST API

**Impact**:
- Blocks duplicate-ID attempts in <300ms
- Slashed manual review workload by ~70%
- Strengthened compliance with e-KYC regulations
- Processed 5M+ historical ID-card images

#### Identity Recognition (OCR)
Replaced expensive external OCR vendor with in-house deep-learning solution.

**Technology**: Python, containerized deployment, autoscaling GCP VMs, Prometheus, Grafana

**Impact**:
- Cut OCR spend by 90%
- Processed full 7M-document backlog
- Real-time monitoring with dashboards for latency, throughput, and error metrics

#### Location Aggregation Engine
Built geospatial feature pipeline for user-location signals in recommendations and credit-scoring.

**Technology**: Python, Spark, GPS geocoding

**Features**: Extracted privacy-hashed "popular places" (home, work, spend hubs), visit frequency, mobility radius, distance-to-merchant
