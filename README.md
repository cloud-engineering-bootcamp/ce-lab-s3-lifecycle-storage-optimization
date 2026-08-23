
# Lab M7.07 - S3 Lifecycle Policies and Storage Optimization

## What I Did

- Created three S3 buckets simulating logs, analytics, and compliance data tiers
- Analyzed storage usage and established a cost baseline
- Applied lifecycle policies: Standard → IA → Glacier → Delete for logs
- Configured Intelligent-Tiering for analytics data
- Enabled S3 Storage Lens for account-wide monitoring

## Key Findings

- XX% of stored data was older than 90 days and still in Standard class
- Lifecycle policies projected to save ~$X.XX/month (XX% reduction)
- Intelligent-Tiering eliminates the need to predict access patterns
- Multipart upload cleanup prevents hidden cost accumulation

## Screenshots

- S3 bucket listing with storage details
- Lifecycle policy configuration
- Storage Lens dashboard
- Cost comparison calculations
