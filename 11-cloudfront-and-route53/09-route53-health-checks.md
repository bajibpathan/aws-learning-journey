# Amazon Route 53 – Health Checks

Route 53 health checks monitor the availability and responsiveness of resources.

When combined with appropriate routing policies, they help Route 53 return healthy endpoints in DNS responses and improve application availability.

## Types of Health Checks

| Type | Description |
|---|---|
| Endpoint health check | Monitors a publicly accessible endpoint |
| Calculated health check | Evaluates the status of other Route 53 health checks |
| CloudWatch alarm health check | Determines health based on a CloudWatch alarm's underlying metric data |

## Endpoint Health Checks

Endpoint health checks can monitor resources using an IP address or domain name.

Supported protocols:

- TCP.
- HTTP.
- HTTPS.
- HTTP with string matching.
- HTTPS with string matching.

### Health Check Configuration

| Parameter | Description |
|---|---|
| Request interval | 30 seconds by default |
| Fast interval | 10 seconds at additional cost |
| Failure threshold | Number of consecutive failures required to change health status |
| Endpoint | IP address or domain name |
| Path | Application health endpoint, such as `/health` |

For HTTP and HTTPS health checks, a successful response must return an HTTP 2xx or 3xx status code.

For string-matching health checks, the expected string must appear within the first 5,120 bytes of the response body.

## Calculated Health Checks

Calculated health checks monitor the status of multiple child Route 53 health checks.

A parent health check can be configured to become healthy when a specified number of child health checks are healthy.

```
          Calculated Health Check
                     |
         +-----------+-----------+
         |           |           |
      Check 1     Check 2     Check 3
```

This is useful when application availability depends on multiple resources.

## Health Checks for Private Resources

Route 53 endpoint health checkers operate outside customer VPCs and cannot directly access private IP addresses or private endpoints.

To monitor private resources:

1. Monitor the private resource using CloudWatch metrics.
2. Create a CloudWatch alarm.
3. Configure a Route 53 health check that monitors the alarm's underlying metric data.
4. Associate the health check with the appropriate DNS record.

```
       Private Resource
              |
       CloudWatch Metrics
              |
       CloudWatch Alarm
              |
     Route 53 Health Check
              |
       DNS Routing Decision
```

## Monitoring and Notifications

Route 53 health check metrics can be monitored using Amazon CloudWatch.

CloudWatch alarms and Amazon SNS can be configured to notify administrators when resources become unhealthy.

## Evaluate Target Health

When creating supported Alias records, Route 53 can evaluate the health of the target AWS resource.

For example, Route 53 can evaluate an Application Load Balancer's health based on its associated target groups.

This can eliminate the need to create a separate Route 53 endpoint health check for the load balancer.

## Exam Essentials

- Default health check interval: 30 seconds.
- Fast health check interval: 10 seconds.
- String matching examines the first 5,120 bytes of the response body.
- Calculated health checks evaluate other Route 53 health checks.
- Use CloudWatch alarm-based health checks for private resources.
- Evaluate Target Health can use the health information of supported AWS Alias targets.

## References

- [Route 53 Health Checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
- [How Route 53 Determines Health](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html)
