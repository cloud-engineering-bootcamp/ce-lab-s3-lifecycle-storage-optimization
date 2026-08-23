# S3 Storage Optimization Report

## Executive Summary

This report documents the storage baseline, lifecycle policies, Intelligent-Tiering configuration, Storage Lens monitoring, and projected storage-cost savings implemented in Lab M7.07.

Three S3 buckets were used:

- `ce-lab-logs-523606`
- `ce-lab-data-523606`
- `ce-lab-archive-523606`

A total of **28 objects** and **30,972,928 bytes (29.54 MiB)** were uploaded. All objects initially use S3 Standard. Lifecycle automation was then configured for logs and analytics data, while S3 Storage Lens was enabled for account-wide visibility.

## Current State

| Bucket | Purpose | Objects | Size (Bytes) | Approx. Size | Initial Storage Class |
|---|---|---:|---:|---:|---|
| `ce-lab-logs-523606` | Application logs | 20 | 6,767,616 | 6.45 MiB | STANDARD |
| `ce-lab-data-523606` | Analytics datasets | 5 | 10,753,024 | 10.25 MiB | STANDARD |
| `ce-lab-archive-523606` | Compliance archives | 3 | 13,452,288 | 12.83 MiB | STANDARD |
| **Total** |  | **28** | **30,972,928** | **29.54 MiB** | **STANDARD** |

### Baseline storage-only cost of actual lab data

Using the lab reference price of **$0.023/GB-month** for S3 Standard and decimal GB for billing-style estimates:

| Bucket | Approx. GB | Approx. Monthly Cost |
|---|---:|---:|
| Logs | 0.006768 | $0.000156 |
| Data | 0.010753 | $0.000247 |
| Archive | 0.013452 | $0.000309 |
| **Total** | **0.030973** | **$0.000712** |

The sample dataset is intentionally small. The dollar impact is therefore negligible, while the same policies become financially significant at production scale.

## Lifecycle Policies Applied

### Logs Bucket

Policy: `TransitionAndExpireLogs`

| Object Age | Storage Treatment |
|---|---|
| Days 0-29 | S3 Standard |
| Days 30-89 | S3 Standard-IA |
| Days 90-364 | S3 Glacier Flexible Retrieval (`GLACIER`) |
| Day 365+ | Expire/delete |

A second rule, `CleanupIncompleteUploads`, aborts incomplete multipart uploads after **7 days**, preventing abandoned upload parts from generating unnecessary storage charges.

### Data Bucket

Policy: `TransitionToIntelligentTiering`

The lifecycle rule applies to objects under the `analytics/` prefix.

| Object Age | Storage Treatment |
|---|---|
| Days 0-29 | S3 Standard |
| Day 30+ | S3 Intelligent-Tiering |

Intelligent-Tiering configuration `ArchiveConfig` adds:

| Inactivity Threshold | Intelligent-Tiering Access Tier |
|---|---|
| 90 days | Archive Access |
| 180 days | Deep Archive Access |

This approach is appropriate for analytics datasets because future access is unpredictable. Frequently used data can remain in responsive tiers, while sufficiently inactive objects can move to lower-cost archive tiers automatically.

### Archive Bucket

The archive bucket contains compliance data and was retained as a distinct data tier in the core lab. No separate lifecycle configuration for this bucket is evidenced in the supplied lab screenshots.

For a production implementation, archival movement should be based on the organization's legal retention requirements, retrieval SLA, minimum storage duration, and compliance controls rather than applying a deletion or Deep Archive policy without those requirements.

## S3 Storage Lens

Storage Lens configuration: `lab-storage-lens`

Enabled features:

- Account-level activity metrics
- Bucket-level activity metrics
- Prefix-level storage metrics
- Prefix depth: 3
- Minimum storage percentage: 1%
- Configuration status: enabled

Storage Lens requires time to aggregate and publish metrics, commonly 24-48 hours after configuration. The lab verification confirms that the configuration itself is active.

## Projected Savings

### Lab reference scenario

The lab provides a production-style scenario of:

- 100 GB logs
- 50 GB analytics data
- 20 GB archive
- Total: 170 GB

Reference storage rates used in the lab:

| Storage Class | Reference Price |
|---|---:|
| S3 Standard | $0.023/GB-month |
| S3 Standard-IA | $0.0125/GB-month |
| S3 Glacier Flexible Retrieval | $0.0036/GB-month |
| S3 Glacier Deep Archive | $0.00099/GB-month |

### Before optimization

| Data Tier | Volume | Storage Class | Monthly Cost |
|---|---:|---|---:|
| Logs | 100 GB | Standard | $2.30 |
| Analytics | 50 GB | Standard | $1.15 |
| Archive | 20 GB | Standard | $0.46 |
| **Total** | **170 GB** |  | **$3.91** |

### Representative optimized steady state

For a simplified steady-state comparison, assume mature logs have reached Glacier Flexible Retrieval, analytics data is in the Intelligent-Tiering infrequent tier at the Standard-IA-equivalent reference rate, and compliance archive data is in Deep Archive:

| Data Tier | Volume | Optimized Tier | Monthly Cost |
|---|---:|---|---:|
| Logs | 100 GB | Glacier Flexible Retrieval | $0.36 |
| Analytics | 50 GB | IT infrequent tier, reference $0.0125/GB | $0.625 |
| Archive | 20 GB | Glacier Deep Archive | $0.0198 |
| **Total** | **170 GB** |  | **$1.0048** |

### Savings Summary

- **Baseline monthly storage cost:** $3.91
- **Representative optimized monthly storage cost:** $1.0048
- **Projected monthly savings:** $2.9052
- **Projected reduction:** approximately **74.3%**
- **Projected annual storage savings:** approximately **$34.86**

Rounded for reporting:

> **Approximately $2.91/month or $34.86/year saved, representing a 74% reduction in storage-only cost for the 170 GB reference workload.**

## FinOps Interpretation

The lifecycle design aligns storage cost with access characteristics:

1. **Logs** become progressively less valuable operationally as they age, so deterministic lifecycle transitions are suitable.
2. **Analytics data** has uncertain future access, making Intelligent-Tiering more appropriate than forcing all objects into a fixed infrequent-access class.
3. **Compliance archives** should be optimized according to retention and retrieval obligations. Deep Archive can materially reduce storage cost where long retrieval times are acceptable.
4. **Storage Lens** provides the visibility required to identify noncurrent data, inefficient storage-class usage, object-count growth, and other optimization opportunities at scale.

## Cost Model Limitations

The estimates above compare storage capacity charges only. A real AWS cost model should also evaluate:

- S3 request and lifecycle-transition charges
- Intelligent-Tiering monitoring and automation charges
- Retrieval charges
- Minimum storage-duration charges
- Minimum billable object sizes for applicable storage classes
- Data transfer
- Actual object-size distribution
- Actual access frequency
- Regional AWS pricing
- Retention and compliance requirements

Because the lab objects are newly uploaded, applying a lifecycle policy does **not** immediately change their `StorageClass`. Transitions occur when each object's actual age reaches the configured threshold.

## Conclusion

The implementation establishes a practical S3 FinOps pattern: measure the baseline, classify data by access behavior, automate lifecycle transitions, enable account-level visibility, and quantify expected savings. At the lab's 170 GB reference scale, the simplified steady-state model reduces storage-only cost from **$3.91/month to about $1.00/month**, or roughly **74%**.
