# Amazon Route 53 – Geoproximity Routing Policy

Geoproximity routing allows Route 53 to route traffic based on the geographic location of both users and resources.

It provides the flexibility to expand or shrink the geographic coverage area of a resource using a configurable value called **bias**.

## How Geoproximity Routing Works

By default, Route 53 directs users to the geographically closest resource.

Consider two resources deployed in different AWS Regions:

| Resource | Location | AWS Region |
|---|---|---|
| Resource A | Frankfurt | eu-central-1 |
| Resource B | Sydney | ap-southeast-2 |

With no bias configured, Route 53 determines which resource should serve a user based on geographic proximity.

## Resource Location Configuration

| Resource Type | Location Configuration |
|---|---|
| AWS resource | AWS Region |
| AWS Local Zone resource | Local Zone |
| Non-AWS resource | Latitude and longitude |

This allows geoproximity routing to support both AWS and external resources.

## Geoproximity Bias

Bias allows you to control the size of the geographic area served by a resource.

The supported bias range is **-99 to +99**.

| Bias | Behaviour |
|---|---|
| 0 | Default geographic coverage |
| +1 to +99 | Expands the resource's geographic coverage |
| -1 to -99 | Shrinks the resource's geographic coverage |

Increasing the bias of one resource expands its coverage area and reduces the coverage area of neighbouring resources.

### Example

Consider a customer located in India.

**Before applying bias:**

```text
Frankfurt (Bias: 0)       Sydney (Bias: 0)
        ^
        |
   User in India
```

**After increasing the Sydney resource's bias:**

```text
Frankfurt (Bias: 0)       Sydney (Bias: +20)
                                  ^
                                  |
                             User in India
```

In this illustrative scenario, increasing Sydney's bias expands its geographic coverage, allowing the same customer to be directed to Sydney instead of Frankfurt.

Bias modifies geographic routing boundaries rather than specifying an exact percentage of traffic.

## Use Cases

- Gradual application migration between AWS Regions.
- Regional infrastructure upgrades and maintenance.
- Adjusting geographic traffic distribution.
- Increasing traffic towards regions with additional capacity.
- Managing globally distributed applications.

## Geolocation vs Geoproximity vs Latency Routing

| Feature | Geolocation | Geoproximity | Latency |
|---|---|---|---|
| Routing criteria | User's geographic location | User and resource locations | Estimated network latency |
| Configurable bias | No | Yes | No |
| Geographic coverage adjustment | Explicit location rules | Dynamic through bias | No |
| Typical use case | Localized content | Regional traffic redistribution | Improved application performance |

## Exam Essentials

- Geoproximity routing considers both user and resource locations.
- Bias values range from -99 to +99.
- Positive bias expands geographic coverage.
- Negative bias shrinks geographic coverage.
- Non-AWS resources require latitude and longitude.
- Geoproximity routing does not necessarily select the resource with the lowest network latency.
- Use weighted routing instead when proportional DNS traffic distribution is required.

## References

- [Geoproximity Routing Policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geoproximity.html)
- [Amazon Route 53 Routing Policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
