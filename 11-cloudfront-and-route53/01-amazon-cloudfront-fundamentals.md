# Amazon CloudFront – Fundamentals

## Overview

Amazon CloudFront is a globally distributed Content Delivery Network (CDN) service that delivers static and dynamic content to users with low latency.

Without CloudFront, geographically distributed users must retrieve content directly from the origin server, potentially resulting in:

- High network latency.
- Poor user experience.
- Repeated requests to the origin.
- Increased load on backend infrastructure.

CloudFront addresses these challenges by delivering content through a global network of edge locations.

## Core Components

### Origin

An origin is the source location from which CloudFront retrieves content.

Common origins include:

- Amazon S3 buckets.
- Application Load Balancers.
- EC2-hosted web applications.
- Custom HTTP/HTTPS servers.

A CloudFront distribution can have multiple origins, allowing different application components to be served from different backend services.

### CloudFront Distribution

A distribution defines how CloudFront delivers content to end users.

Each distribution receives a unique domain name, such as:

```
d123456789.cloudfront.net
```

Users access the CloudFront distribution URL instead of directly accessing the origin URL.

### Edge Locations

Edge locations are geographically distributed points of presence (PoPs) that cache and deliver content closer to users.

- Reduce latency and improve application performance.
- Serve cached content without contacting the origin.
- Reduce requests to backend infrastructure.
- Are not AWS Regions or Availability Zones where customers provision infrastructure.

CloudFront directs users to an appropriate edge location based on network latency.

### Regional Edge Caches

Regional edge caches provide an additional caching layer between edge locations and origins.

- Have larger cache capacity than individual edge locations.
- Support multiple edge locations.
- Help retain less frequently accessed content.
- Reduce unnecessary requests to the origin.

## CloudFront Architecture

```
                   Global Users
                        |
              CloudFront Distribution
                        |
          +-------------+-------------+
          |                           |
    Edge Location               Edge Location
       (Europe)                (North America)
          |                           |
    Regional Edge               Regional Edge
        Cache                       Cache
          |                           |
          +-------------+-------------+
                        |
                     Origin
              (Amazon S3 - Sydney)
```

## How CloudFront Works

Consider an application hosted in an S3 bucket in Sydney, Australia, with users distributed across the globe.

### Cache Miss

When requested content is unavailable in the local edge location:

1. CloudFront checks the regional edge cache, where applicable.
2. If the content is unavailable, CloudFront retrieves it from the origin.
3. The cacheable content is stored in the applicable caching layers.
4. The content is delivered to the user.

Retrieving content directly from the origin is called an **origin fetch**.

### Cache Hit

When requested content is already available and fresh in the edge location:

1. CloudFront retrieves the content from the local cache.
2. The content is delivered directly to the user.
3. No request to the origin is required.

This improves response time and reduces origin workload.

### Regional Edge Cache Hit

When content is unavailable in the local edge location but available in the regional edge cache:

1. CloudFront retrieves the content from the regional edge cache.
2. The content is cached at the local edge location.
3. The content is delivered to the user without contacting the origin.

## Time to Live (TTL)

TTL determines how long cached content remains fresh before CloudFront needs to revalidate or retrieve it again.

- Higher TTL improves cache efficiency and reduces origin requests.
- Lower TTL helps deliver frequently updated content.
- Expired content may be revalidated with the origin.
- Cached objects may also be evicted before their TTL expires.

## Multiple Origins

A single CloudFront distribution can route requests to different origins using cache behaviors.

| Request path | Origin |
|---|---|
| `/images/*` | Amazon S3 |
| `/static/*` | Amazon S3 |
| `/api/*` | Application Load Balancer |

CloudFront can also use origin groups to provide origin failover.

## Benefits

- Low-latency global content delivery.
- Improved application performance.
- Reduced origin workload.
- Support for static and dynamic content.
- Integration with AWS and custom origins.
- Global delivery without deploying application infrastructure in multiple Regions.

## Exam Essentials

- CloudFront is a global CDN service.
- Edge locations deliver content closer to users.
- Regional edge caches provide an additional caching layer.
- Cache hits avoid unnecessary origin requests.
- CloudFront supports multiple origins within a single distribution.
- CloudFront uses the AWS global network to optimize content delivery.
- S3 Transfer Acceleration also uses AWS edge locations but is designed to accelerate transfers to and from S3.

## References

- [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [How CloudFront Delivers Content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
