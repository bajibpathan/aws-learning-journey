# Amazon Route 53 – Failover Routing Policy

Failover routing allows applications to implement an active-passive architecture by directing users to a primary resource while it is healthy and returning a secondary resource when the primary becomes unhealthy.

## Architecture

```
                    Users
                      |
                Amazon Route 53
                Failover Routing
                      |
          +-----------+-----------+
          |                       |
       Primary                 Secondary
      eu-west-2                us-east-1
          |                       |
    Application LB          Application LB
          |                       |
     +----+----+                  |
     |         |                  |
   EC2-1     EC2-2              EC2-3
```

## How Failover Routing Works

### Normal Operation

- The primary resource is healthy.
- Route 53 returns the primary endpoint.
- The secondary resource remains on standby.

### Primary Resource Failure

- Health evaluation detects that the primary resource is unhealthy.
- Route 53 returns the secondary endpoint in subsequent DNS responses.
- Users connect to the secondary application.

### Primary Resource Recovery

- The primary resource becomes healthy again.
- Route 53 resumes returning the primary endpoint.

Failover is not instantaneous because it depends on health evaluation and DNS caching.

## Use Cases

- Multi-Region disaster recovery.
- Active-passive application architectures.
- Primary and standby websites.
- Regional outage protection.
- Business continuity.

## Hands-on Configuration

### Infrastructure

| Component | Primary Site | Secondary Site |
|---|---|---|
| Region | eu-west-2 | us-east-1 |
| Location | London | North Virginia |
| Load Balancer | Internet-facing ALB | Internet-facing ALB |
| EC2 Instances | 2 | 1 |
| Role | Active | Standby |

Each EC2 instance hosts a web page displaying its Availability Zone.

Verify that both Application Load Balancers are accessible and their targets are healthy.

### Configure Health Check

If using an explicit endpoint health check, configure the following:

| Parameter | Value |
|---|---|
| Health check name | Example-Primary-Health-Check |
| Health check type | Endpoint |
| Protocol | HTTP |
| Endpoint | Primary ALB DNS name |
| Path | /index.html |
| Request interval | 10 seconds |
| Failure threshold | 3 |

Use the primary ALB DNS name rather than the shared failover domain to ensure the check always monitors the primary endpoint.

Alternatively, use Evaluate Target Health with the ALB Alias records instead of creating a separate endpoint health check.

### Create Failover Records

Navigate to:

Route 53 → Hosted Zones → Create Record

| Configuration | Primary Record | Secondary Record |
|---|---|---|
| Record name | www | www |
| Record type | A | A |
| Alias | Yes | Yes |
| Target | London ALB | North Virginia ALB |
| Routing policy | Failover | Failover |
| Failover record type | Primary | Secondary |
| Evaluate Target Health | Yes | Yes |
| Record ID | UK-Primary | US-Secondary |

For ALB Alias records, TTL is inherited from the target rather than configured directly.

## Validation

### Test 1 – Normal Operation

Access the application using its domain name.

Expected result:

- Application responds from the London Region.
- Traffic is distributed between the two primary EC2 instances by the ALB.

### Test 2 – Primary Site Failure

1. Stop both EC2 instances in the London Region.
2. Verify the primary ALB target group status.
3. Wait for Route 53 health evaluation to detect the failure.
4. Allow existing DNS cache entries to expire.
5. Access the application again.

Expected result:

- Route 53 returns the secondary ALB endpoint.
- Application responds from the North Virginia Region.

### Test 3 – Primary Site Recovery

1. Start both primary EC2 instances.
2. Wait for the primary ALB targets to become healthy.
3. Allow DNS cache entries to expire.
4. Access the application again.

Expected result:

- Route 53 resumes returning the primary ALB endpoint.

## Cleanup

- Delete the failover DNS records.
- Delete any explicitly created Route 53 health checks.
- Delete Application Load Balancers.
- Delete target groups.
- Terminate lab EC2 instances.
- Release any unused Elastic IP addresses.

## Exam Essentials

- Failover routing implements active-passive DNS routing.
- Primary and secondary records use the same DNS name and record type.
- Health evaluation determines which endpoint is returned.
- Evaluate Target Health is supported for ALB Alias records.
- DNS failover does not migrate existing application connections.
- Application and database replication must be designed separately for disaster recovery.

## References

- [Failover Routing Policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-failover.html)
- [Configuring DNS Failover](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
