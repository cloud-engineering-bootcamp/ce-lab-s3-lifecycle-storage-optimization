# Lab M7.07 - S3 Lifecycle and Storage Optimization

**Repository:** [https://github.com/cloud-engineering-bootcamp/ce-lab-s3-lifecycle-storage-optimization](https://github.com/cloud-engineering-bootcamp/ce-lab-s3-lifecycle-storage-optimization)

**Activity Type:** Individual  
**Estimated Time:** 45-60 minutes

## Learning Objectives

Based on Module 7 Day 4 lessons

## Prerequisites

- [ ] AWS account with appropriate permissions
- [ ] Completed Module 7 lessons through Day 4

## Introduction

This lab applies concepts from the lessons to real AWS resources.

## Your Task

Complete hands-on exercises following lab instructions.

**Time limit:** 45-60 minutes

## Step-by-Step Instructions

### Core Steps

Follow detailed instructions in the lab guide (to be provided by instructor).

Key activities include:
# Lab M7.07 - S3 Lifecycle Policies and Storage Optimization

## What I Did
- Created three S3 buckets simulating logs, analytics, and compliance data tiers
- Analyzed storage usage and established a cost baseline
- Applied lifecycle policies: Standard → IA → Glacier → Delete for logs
- Configured Intelligent-Tiering for analytics data
- Enabled S3 Storage Lens for account-wide monitoring

## Key Findings
78% of stored data was older than 90 days and still in Standard class
(archive bucket: 16.19 MB + data/analytics bucket: 8.94 MB = 25.13 MB of 32.32 MB total still sitting in STANDARD at time of audit)
Lifecycle policies projected to save ~$2.90/month (~74% reduction)
(from $3.91/month all-Standard down to $1.01/month optimized, at a normalized 170 GB production scale using us-east-1 pricing)
Intelligent-Tiering eliminates the need to predict access patterns
(applied to the analytics/data bucket where query frequency is unpredictable — S3 automatically moves objects between Frequent, Infrequent, Archive, and Deep Archive tiers with no retrieval fees)
Multipart upload cleanup prevents hidden cost accumulation
(the AbortIncompleteMultipartUpload rule set to 7 days on the logs bucket cancels orphaned upload parts that would otherwise silently accrue Standard storage charges indefinitely)

## Screenshots
- S3 bucket listing with storage details
- Lifecycle policy configuration
- Storage Lens dashboard
- Cost comparison calculations




## Submission

Submit GitHub repository with:
1. Lab report documenting your work
2. Screenshots of results
3. README with summary

## Verification Checklist

- [ ] Completed all required steps
- [ ] Documented findings
- [ ] Captured screenshots
- [ ] Submitted to GitHub

## Additional Resources

Refer to Module 7 Day 4 lessons and AWS documentation.

**Good luck! 🚀**
