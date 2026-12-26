# Amazon Route 53 – Geolocation Routing Policy

Geolocation routing allows Route 53 to return DNS responses based on the geographic location of users rather than network latency or resource location.

## How Geolocation Routing Works

Route 53 determines the geographic location associated with a DNS query and returns the endpoint configured for that location.

```text
                  Amazon Route 53
                 Geolocation Routing
                         |
       +---------+-------+--------+---------+
       |         |                |         |
      UK        India            USA      Default
       |         |                |         |
   Endpoint A  Endpoint B    Endpoint C  Endpoint D
```

Users from locations without a matching geographic record are directed to the default endpoint, if configured.

## Supported Geographic Locations

Geolocation routing supports the following geographic levels:

- Continent.
- Country.
- US state.

When geographic locations overlap, Route 53 selects the most specific matching location.

For example, a country-specific record takes precedence over a continent-specific record.

## Example Configuration

| Record Name | Record Type | Location | Destination |
|---|---|---|---|
| www.example.com | A | United Kingdom | Endpoint A |
| www.example.com | A | India | Endpoint B |
| www.example.com | A | United States | Endpoint C |
| www.example.com | A | Default | Endpoint D |

All records use the Geolocation routing policy and have unique record identifiers.

## Use Cases

- **Website localization:** Deliver content based on regional languages, currencies, and preferences.
- **Content distribution:** Direct users to region-specific content.
- **Regional compliance:** Support geographic content distribution requirements.
- **Traffic distribution:** Distribute users across resources based on geographic boundaries.

Geolocation routing alone should not be used as a security mechanism to enforce geographic access restrictions.

## Default Record

AWS recommends configuring a default record to handle:

- Locations without a matching geographic record.
- DNS queries whose geographic location cannot be determined.

Without a default record, Route 53 returns a no-answer response when no geographic record matches.

## Geolocation vs Latency-Based Routing

| Feature | Geolocation Routing | Latency-Based Routing |
|---|---|---|
| Routing criteria | User's geographic location | Lowest estimated network latency |
| Primary objective | Regional content delivery | Improved application performance |
| Geographic boundaries | Explicitly configured | Not explicitly enforced |
| Typical use case | Localized content | Global application performance |

## Exam Essentials

- Geolocation routing is based on the user's geographic location, not latency.
- Supports continent, country, and US state-level routing.
- The most specific geographic record takes precedence.
- Configure a default record as a catch-all solution.
- Use CloudFront geographic restrictions or AWS WAF geographic match rules when geographic access restrictions must be enforced.

## References

- [Geolocation Routing Policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html)
- [Amazon Route 53 Routing Policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
