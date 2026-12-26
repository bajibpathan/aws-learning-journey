# Amazon Route 53 – Weighted Routing Policy

Weighted routing allows multiple resources to be associated with the same domain name and distributes DNS responses according to configured relative weights.

## Use Cases

- Canary deployments.
- Blue-green deployments.
- A/B testing.
- Gradual application migrations.
- Controlled traffic distribution between resources.

## Architecture

```
                   Users
                     |
               Amazon Route 53
               Weighted Routing
                     |
          +----------+----------+
          |                     |
      Weight: 90            Weight: 10
          |                     |
    Application V1       Application V2
       (Existing)              (New)
```

## How Weighted Routing Works

- Multiple records must have the same DNS name and record type.
- Each record requires a unique record identifier.
- Each record is assigned a weight between 0 and 255.
- Higher weights receive a greater proportion of DNS responses.

### Weight Calculation

```
Percentage = (Individual Weight / Total Weight) × 100
```

Example:

| Resource | Weight | Expected DNS Response Share |
|---|---:|---:|
| Application V1 | 245 | 94.23% |
| Application V2 | 15 | 5.77% |
| Total | 260 | 100% |

Weights are relative values. Their combined total does not need to equal 100 or 255.

## Gradual Application Deployment

| Deployment Stage | Version 1 | Version 2 |
|---|---:|---:|
| Initial deployment | 100 | 0 |
| Canary testing | 90 | 10 |
| Gradual rollout | 70 | 30 |
| Expanded rollout | 50 | 50 |
| Full migration | 0 | 100 |

## Zero Weight Behaviour

- Setting a record's weight to zero normally prevents it from being selected.
- If all records have a weight of zero, Route 53 considers them with equal probability, subject to health evaluation.
- When health checks are configured, zero-weight records may be considered if all nonzero-weight records are unhealthy.

## Health Check Integration

Weighted records can be associated with Route 53 health checks.

Route 53 considers resource health when selecting eligible records according to their weights.

## Hands-on Configuration

### Infrastructure

- Existing application in `us-east-1`.
- New application version in `eu-west-2`.

### Create Weighted Records

| Configuration | Record 1 | Record 2 |
|---|---|---|
| Record name | www | www |
| Record type | A | A |
| Value | US EC2 public IP | UK EC2 public IP |
| TTL | 30 seconds | 30 seconds |
| Routing policy | Weighted | Weighted |
| Weight | 245 | 15 |
| Record ID | US-Version-1 | UK-Version-2 |

### Validation

Access the application using its domain name and observe which application version responds.

Query Route 53 authoritative name servers repeatedly to validate DNS response distribution.

For easier lab validation, use weights such as 60 and 40.

## Important Considerations

- Weighted routing distributes DNS responses, not individual HTTP requests.
- DNS caching can affect the actual distribution of application traffic.
- Configured percentages are statistical expectations rather than guaranteed traffic ratios.

## Exam Essentials

- Use weighted routing to distribute traffic proportionally.
- Supported weights range from 0 to 255.
- Records must have the same name and record type.
- Supports gradual deployment and application migration.
- Supports health-based routing decisions.

## References

- [Weighted Routing Policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-weighted.html)
