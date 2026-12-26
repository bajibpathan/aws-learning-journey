# Amazon Route 53 – Simple Routing Policy

Simple routing is the most basic Route 53 routing policy, commonly used to route users to a single resource without advanced routing decisions.

## How Simple Routing Works

- Supports one record for a given DNS name and record type.
- Supported non-alias record types, such as A and AAAA, can contain multiple values.
- Route 53 returns multiple values in a randomized order.
- The client determines which returned IP address to use.
- Does not provide intelligent traffic distribution or health-based selection among individual non-alias values.

## Architecture

```
                  Client
                     |
               Amazon Route 53
               Simple Routing
                     |
        Returns multiple IP addresses
                     |
        +------------+------------+
        |            |            |
      EC2-1        EC2-2        EC2-3
    us-east-1    eu-west-2    eu-west-2
```

## Simple Routing with Alias Records

When using a simple Alias record, only one target resource can be configured per record.

Examples:

- One Application Load Balancer.
- One CloudFront distribution.
- One S3 static website endpoint.

The target resource itself may distribute traffic across multiple backend servers.

## Hands-on Configuration

### Infrastructure

- One public EC2 instance in `us-east-1`.
- Two public EC2 instances in `eu-west-2`.
- Each instance hosts a web page displaying its Availability Zone.
- An existing Route 53 public hosted zone.

### Create DNS Record

Navigate to:

Route 53 → Hosted Zones → Create Record

| Configuration | Value |
|---|---|
| Record name | www |
| Record type | A |
| Alias | No |
| Values | Public IP addresses of all three EC2 instances |
| TTL | 30 seconds |
| Routing policy | Simple |

### Validation

Query the DNS record:

```bash
dig www.example.com A +short
```

Verify that the response contains the configured IP addresses.

Access the website using:

```
http://www.ritualroast.co.uk
```

Repeat the test after the TTL expires. Different servers may respond depending on DNS caching and client address selection.

## Limitations

- No guaranteed equal traffic distribution.
- No configurable traffic weights.
- No health-based selection among individual non-alias record values.
- DNS caching influences client connections.

Simple routing should not be considered a replacement for Elastic Load Balancing.

## Exam Essentials

- Simple routing supports multiple values for supported non-alias record types.
- A simple Alias record supports one target.
- Simple routing is different from Multivalue Answer routing.
- Simple routing does not automatically exclude unhealthy individual IP addresses.

## References

- [Simple Routing Policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-simple.html)
