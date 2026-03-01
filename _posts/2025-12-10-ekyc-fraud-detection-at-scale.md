---
layout: post
title: "Building eKYC Fraud Detection: Processing 5M+ ID Cards with <300ms Latency"
date: 2025-12-10 09:00:00 -0000
categories: machine-learning computer-vision
---

At Momo e-wallet, we faced a critical security challenge: fraudsters were re-using the same national-ID cards across multiple accounts. Manual review was costly and didn't scale. Here's how we built an automated fraud detection system that processes millions of documents while maintaining sub-300ms latency.

## The Challenge

**Problem**: Applicants were creating multiple accounts using the same ID card, exploiting our onboarding flow.

**Scale**: 7 million existing users + thousands of daily sign-ups

**Requirements**:
- Real-time detection (<500ms)
- High accuracy (minimize false positives)
- Process historical backlog
- Comply with e-KYC regulations

## Solution Architecture

### 1. OCR Pipeline

First, we extract text from ID cards:

```python
def extract_id_card_text(image):
    # Preprocess image
    preprocessed = preprocess_image(image)

    # OCR extraction
    text_data = ocr_model.predict(preprocessed)

    # Parse structured fields
    id_number = parse_id_number(text_data)
    name = parse_name(text_data)
    dob = parse_date_of_birth(text_data)

    return {
        'id_number': id_number,
        'name': name,
        'dob': dob
    }
```

### 2. Fuzzy Matching

Since OCR isn't perfect, we use fuzzy matching to catch variations:

```python
from fuzzywuzzy import fuzz

def check_duplicate(candidate, database):
    for existing in database:
        # Exact ID match
        if candidate['id_number'] == existing['id_number']:
            return True

        # Fuzzy name + DOB match
        name_similarity = fuzz.ratio(
            candidate['name'],
            existing['name']
        )

        if name_similarity > 85 and candidate['dob'] == existing['dob']:
            return True

    return False
```

### 3. Face Recognition

For additional verification, we compare face photos:

```python
def verify_face_match(new_image, existing_image):
    # Extract face embeddings
    embedding1 = face_model.get_embedding(new_image)
    embedding2 = face_model.get_embedding(existing_image)

    # Calculate similarity
    similarity = cosine_similarity(embedding1, embedding2)

    return similarity > THRESHOLD
```

### 4. Microservice Deployment

Deployed as a Kubernetes service with autoscaling:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fraud-detection-service
spec:
  replicas: 5
  template:
    spec:
      containers:
      - name: fraud-detector
        image: gcr.io/momo/fraud-detection:v1
        resources:
          requests:
            cpu: "500m"
            memory: "1Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: fraud-detection
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 5000
```

## Data Processing Pipeline

### Historical Backlog (5M+ documents)

```python
# Spark job for batch processing
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("ID-Cleanup").getOrCreate()

def process_batch(partition):
    results = []
    for row in partition:
        # Extract features
        features = extract_id_features(row['image_path'])
        # Check for duplicates
        is_duplicate = check_against_db(features)
        results.append((row['user_id'], is_duplicate))
    return results

# Process in parallel
df = spark.read.parquet("s3://momo/id-cards/")
df.rdd.mapPartitions(process_batch).saveAsTable("fraud_results")
```

## The Results

**Performance**:
- **Latency**: <300ms per request
- **Throughput**: 1000+ requests/second
- **Accuracy**: 95%+ duplicate detection rate

**Business Impact**:
- Manual review workload reduced by 70%
- Blocked thousands of fraudulent accounts
- Strengthened regulatory compliance
- Processed 5M+ historical documents

## Key Learnings

### 1. Optimize the Critical Path

Our initial version took 2+ seconds. We optimized by:
- Caching embeddings for existing users
- Using approximate nearest neighbor search (FAISS)
- Parallelizing OCR and face recognition

### 2. Handle OCR Errors Gracefully

ID cards come in various conditions:
- Worn/damaged cards
- Poor lighting in photos
- Different ID card formats

Fuzzy matching was essential for real-world robustness.

### 3. Monitor Everything

We track:
- Request latency (p50, p95, p99)
- OCR confidence scores
- Face matching scores
- False positive rates

Grafana dashboards give us real-time visibility.

### 4. Balance Security and UX

Too aggressive = false positives = frustrated users

Too lenient = fraud gets through

We continuously tune thresholds based on feedback.

## Architecture Diagram

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Load Balancer│
└──────┬──────┘
       │
       ▼
┌─────────────────────────┐
│  Fraud Detection API    │
│  (Kubernetes Pod)       │
│                         │
│  ┌──────────────────┐   │
│  │  OCR Engine      │   │
│  └──────────────────┘   │
│  ┌──────────────────┐   │
│  │  Fuzzy Matcher   │   │
│  └──────────────────┘   │
│  ┌──────────────────┐   │
│  │  Face Recognition│   │
│  └──────────────────┘   │
└─────────┬───────────────┘
          │
          ▼
    ┌─────────┐
    │Database │
    └─────────┘
```

## What's Next

Future improvements:
- Liveness detection to prevent photo spoofing
- Document forgery detection
- Multi-modal biometric verification
- Federated learning for privacy-preserving models

Building fraud detection at scale requires balancing accuracy, speed, and user experience. Start with clear requirements, instrument everything, and iterate based on real-world data.
