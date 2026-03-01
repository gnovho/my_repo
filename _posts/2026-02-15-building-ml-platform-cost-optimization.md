---
layout: post
title: "Building an ML Platform: How We Cut Cloud Costs from $30k to $2k"
date: 2026-02-15 10:00:00 -0000
categories: mlops infrastructure
---

At Manabie, we faced a common challenge: teams needed to train, track, and deploy machine learning models, but lacked deep MLOps expertise. More critically, our monthly cloud spend was ballooning to $30k with no clear path to sustainable scaling.

## The Challenge

Our initial setup was a patchwork of tools and services:
- No unified data versioning
- Manual experiment tracking
- Expensive managed services
- No autoscaling for inference
- Long model onboarding times (days!)

## The Solution Stack

We built a unified ML platform using open-source tools deployed on Kubernetes:

### Data Versioning with Pachyderm
Pachyderm gave us Git-like data versioning, enabling reproducible experiments and efficient data lineage tracking.

### Experiment Tracking with MLflow
MLflow became our central hub for tracking experiments, parameters, metrics, and models across all projects.

### Model Serving with KServe
KServe provided autoscaling inference with zero downtime deployments, automatically scaling down during low usage periods.

### Infrastructure as Code
Everything deployed via Helm on Kubernetes, integrated with Git-based CI/CD for full automation.

## The Results

The impact was dramatic:

- **Monthly cloud spend**: $30k → ~$2k (93% reduction)
- **Model onboarding time**: Days → <1 hour
- **Scalability**: Vendor-agnostic foundation ready for GPU clusters
- **Developer experience**: Teams can now deploy models without MLOps expertise

## Key Learnings

1. **Right-size your infrastructure**: Managed services are convenient but expensive at scale
2. **Leverage autoscaling**: Most ML workloads are bursty - why pay for idle resources?
3. **Open source wins**: Commercial MLOps platforms couldn't match our cost/performance ratio
4. **Invest in automation**: The upfront cost pays off exponentially

## What's Next

We're now expanding the platform to support:
- Multi-cluster deployments
- GPU workload optimization
- Advanced A/B testing capabilities
- Real-time feature stores

Building ML infrastructure is a journey. Start simple, measure everything, and optimize relentlessly.
