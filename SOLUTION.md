# LAB M7.07 Solution: S3 Lifecycle Policies and Storage Optimization

## Overview

This lab implements storage optimization for three Amazon S3 data tiers:

- **Logs:** predictable aging pattern, transitioned from Standard to Standard-IA to Glacier, then expired.
- **Analytics data:** unpredictable access pattern, transitioned to S3 Intelligent-Tiering with optional archive tiers.
- **Compliance archives:** retained as a separate archive tier for cost analysis and future archival optimization.
- **S3 Storage Lens:** enabled for account-wide storage and activity visibility.

The bucket suffix used during the lab was `523606`.

## Step 1: Create S3 Buckets for Different Data Tiers

A unique suffix was generated and three buckets were created:

```bash
SUFFIX=$(date +%s | tail -c 7)

aws s3 mb s3://ce-lab-logs-${SUFFIX}
aws s3 mb s3://ce-lab-data-${SUFFIX}
aws s3 mb s3://ce-lab-archive-${SUFFIX}

export BUCKET_SUFFIX=$SUFFIX
```

Created resources:

- `ce-lab-logs-523606`
- `ce-lab-data-523606`
- `ce-lab-archive-523606`

The buckets were tagged for cost allocation:

```bash
aws s3api put-bucket-tagging \
  --bucket ce-lab-logs-${BUCKET_SUFFIX} \
  --tagging 'TagSet=[{Key=Environment,Value=lab},{Key=DataTier,Value=logs}]'

aws s3api put-bucket-tagging \
  --bucket ce-lab-data-${BUCKET_SUFFIX} \
  --tagging 'TagSet=[{Key=Environment,Value=lab},{Key=DataTier,Value=analytics}]'

aws s3api put-bucket-tagging \
  --bucket ce-lab-archive-${BUCKET_SUFFIX} \
  --tagging 'TagSet=[{Key=Environment,Value=lab},{Key=DataTier,Value=compliance}]'
```

**Evidence:** `01-create-s3-buckets-for-different-data-tiers.png`

## Step 2: Upload Sample Objects

Sample files were generated to represent three storage patterns:

- 20 application log files
- 5 analytics Parquet datasets
- 3 compliance archive files

They were uploaded under separate prefixes:

```bash
aws s3 cp /tmp/s3-lab-data/ \
  s3://ce-lab-logs-${BUCKET_SUFFIX}/2026/01/ \
  --recursive --exclude "*" --include "app-log-*"

aws s3 cp /tmp/s3-lab-data/ \
  s3://ce-lab-data-${BUCKET_SUFFIX}/analytics/q1/ \
  --recursive --exclude "*" --include "dataset-*"

aws s3 cp /tmp/s3-lab-data/ \
  s3://ce-lab-archive-${BUCKET_SUFFIX}/compliance/2025/ \
  --recursive --exclude "*" --include "audit-archive-*"
```

The CLI confirmed successful uploads to all three buckets.

**Evidence:** `02-upload-sample-objects-to-simulate-data-tiers.png`

## Step 3: Analyze Current Storage Usage

The buckets were audited before lifecycle optimization:

```bash
aws s3 ls s3://ce-lab-logs-${BUCKET_SUFFIX}/ --recursive --summarize
aws s3 ls s3://ce-lab-data-${BUCKET_SUFFIX}/ --recursive --summarize
aws s3 ls s3://ce-lab-archive-${BUCKET_SUFFIX}/ --recursive --summarize
```

Observed baseline:

| Bucket | Objects | Total Size | Approx. MiB | Current Storage Class |
|---|---:|---:|---:|---|
| Logs | 20 | 6,767,616 bytes | 6.45 MiB | STANDARD |
| Data | 5 | 10,753,024 bytes | 10.25 MiB | STANDARD |
| Archive | 3 | 13,452,288 bytes | 12.83 MiB | STANDARD |
| **Total** | **28** | **30,972,928 bytes** | **29.54 MiB** | **STANDARD** |

A detailed `list-objects-v2` query also confirmed that the uploaded log objects were initially stored as `STANDARD`.

```bash
aws s3api list-objects-v2 \
  --bucket ce-lab-logs-${BUCKET_SUFFIX} \
  --query '{TotalObjects: length(Contents), TotalSizeBytes: sum(Contents[].Size), StorageBreakdown: Contents[].{Key: Key, Size: Size, StorageClass: StorageClass}}' \
  --output json
```

**Evidence:** `03-analyze-current-storage-usage-1.png`, `03-analyze-current-storage-usage-2.png`

## Step 4: Apply Lifecycle Policy to the Logs Bucket

A lifecycle policy was applied to automate the logs retention strategy:

- Days 0-29: S3 Standard
- Days 30-89: S3 Standard-IA
- Days 90-364: S3 Glacier Flexible Retrieval
- Day 365: expire/delete
- Incomplete multipart uploads: abort after 7 days

Configuration:

```json
{
  "Rules": [
    {
      "ID": "TransitionAndExpireLogs",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 365 }
    },
    {
      "ID": "CleanupIncompleteUploads",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "AbortIncompleteMultipartUpload": {
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```

Applied and verified with:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket ce-lab-logs-${BUCKET_SUFFIX} \
  --lifecycle-configuration file:///tmp/logs-lifecycle.json

aws s3api get-bucket-lifecycle-configuration \
  --bucket ce-lab-logs-${BUCKET_SUFFIX}
```

The verification output confirmed both lifecycle rules were enabled.

**Evidence:** `04-apply-lifecycle-policy-to-the-logs-bucket.png`

## Step 5: Configure Intelligent-Tiering for Analytics Data

Analytics objects have less predictable access patterns, so a lifecycle rule was configured for the `analytics/` prefix:

- Days 0-29: S3 Standard
- Day 30 onward: S3 Intelligent-Tiering

```json
{
  "Rules": [
    {
      "ID": "TransitionToIntelligentTiering",
      "Status": "Enabled",
      "Filter": { "Prefix": "analytics/" },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "INTELLIGENT_TIERING"
        }
      ]
    }
  ]
}
```

The Intelligent-Tiering archive configuration was also enabled:

- Archive Access after 90 days
- Deep Archive Access after 180 days

```bash
aws s3api put-bucket-intelligent-tiering-configuration \
  --bucket ce-lab-data-${BUCKET_SUFFIX} \
  --id "ArchiveConfig" \
  --intelligent-tiering-configuration '{
    "Id": "ArchiveConfig",
    "Status": "Enabled",
    "Tierings": [
      {"Days": 90, "AccessTier": "ARCHIVE_ACCESS"},
      {"Days": 180, "AccessTier": "DEEP_ARCHIVE_ACCESS"}
    ]
  }'
```

Verification confirmed:

- lifecycle rule `TransitionToIntelligentTiering` is enabled;
- prefix filter is `analytics/`;
- transition occurs after 30 days;
- `ArchiveConfig` is enabled;
- archive tiers are configured at 90 and 180 days.

**Evidence:** `05-apply-intelligent-tiering-to-the-data-bucket.png`

## Step 6: Enable S3 Storage Lens

An account-level S3 Storage Lens configuration named `lab-storage-lens` was enabled.

Configured visibility includes:

- account-level activity metrics;
- bucket-level activity metrics;
- prefix-level storage metrics;
- maximum prefix depth of 3;
- minimum storage percentage threshold of 1%.

Verification:

```bash
aws s3control get-storage-lens-configuration \
  --account-id $ACCOUNT_ID \
  --config-id "lab-storage-lens"
```

The response confirmed `"IsEnabled": true` and returned the Storage Lens ARN.

Storage Lens metrics can require 24-48 hours to populate, so successful configuration is the relevant completion criterion during the lab window.

**Evidence:** `06-enable-s3-storage-lens-dashboard.png`

## Step 7: Cost Savings Analysis

### Actual lab dataset

For the small generated sample, all 29.54 MiB initially reside in S3 Standard. Using the lab's reference storage prices, storage-only cost is approximately:

| Dataset | Size | Baseline Class | Approx. Monthly Storage Cost |
|---|---:|---|---:|
| Logs | 0.006302 GB | Standard | $0.000145 |
| Data | 0.010015 GB | Standard | $0.000230 |
| Archive | 0.012528 GB | Standard | $0.000288 |
| **Total** | **0.028845 GB** | **Standard** | **$0.000663** |

These values are intentionally tiny because the lab uses MB-scale test objects. They demonstrate the mechanism, not production-scale savings.

### Scenario-based projection

Using the lab's 170 GB business scenario and the supplied reference rates:

**Before optimization**

- 100 GB logs in Standard: $2.30/month
- 50 GB analytics data in Standard: $1.15/month
- 20 GB archive in Standard: $0.46/month
- **Total: $3.91/month**

**Representative optimized steady state**

- 100 GB mature logs in Glacier Flexible Retrieval: $0.36/month
- 50 GB data in Intelligent-Tiering infrequent tier: approximately $0.625/month
- 20 GB archive in Deep Archive: approximately $0.0198/month
- **Total: approximately $1.00/month**

Therefore:

- **Monthly storage savings: approximately $2.91**
- **Percentage reduction: approximately 74.3%**
- **Annualized storage savings: approximately $34.86**

These figures are simplified storage-only projections. Production FinOps estimates should additionally consider request charges, Intelligent-Tiering monitoring/automation charges, minimum storage-duration requirements, retrieval charges, object size, access frequency, and the actual AWS Region.

## Step 8: Storage Optimization Report

A complete report is included in `storage-report.md`.

## Result

The lab success criteria were met:

- Three S3 buckets were created and tagged.
- 28 sample objects were uploaded across the three data tiers.
- Baseline object counts and sizes were measured.
- The logs bucket has lifecycle transitions, expiration, and multipart-upload cleanup.
- The analytics bucket transitions to Intelligent-Tiering.
- Intelligent-Tiering Archive Access and Deep Archive Access tiers were enabled.
- S3 Storage Lens was enabled and verified.
- Storage-cost impact was quantified for both the actual sample and the lab's 170 GB scenario.

## Important Operational Note

Lifecycle transitions are based on **object age**, not the date embedded in an object's filename. The sample files were uploaded on the lab execution date, so they remain in `STANDARD` immediately after configuration. S3 will perform the configured transitions only after the required number of days has elapsed.
