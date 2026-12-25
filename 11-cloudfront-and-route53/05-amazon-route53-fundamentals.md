# Amazon Route 53 – Fundamentals

## Overview

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) service that enables domain registration, DNS resolution, traffic routing, and resource health monitoring.

Route 53 is a global AWS service and does not require selecting a specific AWS Region for managing hosted zones.

## Core Capabilities

| Capability | Description |
|---|---|
| Domain Registration | Purchase, register, and manage domain names |
| DNS Management | Create and manage DNS records using hosted zones |
| Traffic Routing | Route users to AWS or external resources using DNS routing policies |
| Health Checks | Monitor endpoint availability and support DNS failover |

Route 53 can route traffic to resources hosted within AWS, on-premises environments, or other cloud platforms.

## Domain Registration

When a domain is registered through Route 53:

1. Route 53 registers the domain with the appropriate domain registry.
2. A public hosted zone is automatically created.
3. Four authoritative name servers are assigned to the hosted zone.
4. The domain is configured to use these authoritative name servers.

Route 53 can also manage DNS records for domains registered with third-party registrars by updating their name server configuration.

## DNS Resolution with Route 53

```text
Client / Browser
       |
Recursive DNS Resolver
       |
       +--> Root Name Server
       |
       +--> TLD / Delegation Name Servers
       |
       +--> Route 53 Authoritative Name Servers
                       |
                  Hosted Zone
                       |
                   DNS Record
```

Route 53 authoritative name servers return the requested DNS records to the recursive resolver, which then returns the result to the client.

Route 53 provides DNS resolution rather than directly forwarding application traffic.

## Hosted Zones

A hosted zone is a container that holds DNS records for a domain and its subdomains.

Route 53 supports two types of hosted zones.

### Public Hosted Zone

A public hosted zone manages DNS records that are resolvable over the public internet.

Common destinations include:

- CloudFront distributions.
- Elastic Load Balancers.
- Public EC2 instances.
- External web servers.
- On-premises public endpoints.

Example:

```text
www.ritualroast.co.uk → CloudFront Distribution
```

### Private Hosted Zone

A private hosted zone manages DNS records that are resolvable within one or more associated VPCs.

It is commonly used for:

- Internal application communication.
- Private service discovery.
- Internal load balancers.
- Private EC2 instances.
- Internal database endpoints.

Example:

```text
webserver1.ritualroast.internal → 10.0.1.10
```

### Public vs Private Hosted Zones

| Feature | Public Hosted Zone | Private Hosted Zone |
|---|---|---|
| DNS resolution | Public internet | Associated VPCs |
| Publicly resolvable | Yes | No |
| VPC association required | No | Yes |
| Typical use case | Public websites | Internal applications |
| Example | `www.example.com` | `app.example.internal` |

## DNS Record Types

| Record Type | Purpose | Example |
|---|---|---|
| NS | Identifies authoritative name servers | `ns-123.awsdns-45.com` |
| A | Maps a hostname to an IPv4 address | `192.0.2.10` |
| AAAA | Maps a hostname to an IPv6 address | `2001:db8::1` |
| CNAME | Maps a hostname to another domain name | `www.example.com` → `app.example.com` |
| MX | Identifies mail servers for a domain | `10 mail.example.com` |
| TXT | Stores text-based information | Domain verification, SPF |
| SOA | Contains administrative information about a DNS zone | Primary name server, serial number |

Route 53 automatically creates NS and SOA records when a hosted zone is created.

### NS Record

Identifies the authoritative name servers responsible for a domain.

Route 53 assigns four authoritative name servers to each public hosted zone for redundancy and availability.

### A and AAAA Records

Map domain names to IPv4 and IPv6 addresses, respectively.

```text
www.example.com    A       192.0.2.10
www.example.com    AAAA    2001:db8::1
```

### CNAME Record

Maps one hostname to another hostname instead of directly mapping it to an IP address.

```text
portal.example.com    CNAME    app.example.com
```

A CNAME record cannot be created at the zone apex.

### MX Record

Identifies mail servers responsible for receiving emails for a domain.

```text
example.com    MX    10 mail.example.com
example.com    MX    20 backup.example.com
```

- Lower numerical values indicate higher priority.
- Multiple MX records can provide redundancy.
- MX records point to hostnames rather than IP addresses.

### TXT Record

Stores text-based information associated with a domain.

Common use cases include:

- Domain ownership verification.
- SPF email authentication.
- DKIM email authentication.
- DMARC policies.

## Zone Apex

The zone apex is the root domain name without any additional hostname or subdomain.

```text
example.com          → Zone Apex
www.example.com      → Subdomain
portal.example.com   → Subdomain
```

Standard DNS does not allow CNAME records at the zone apex.

Route 53 addresses this limitation through Alias records.

## Route 53 Alias Records

An Alias record is a Route 53-specific DNS extension that allows a domain name to point to supported AWS resources or eligible records within the same hosted zone.

Supported AWS destinations include:

- CloudFront distributions.
- Elastic Load Balancers.
- S3 static website endpoints.
- API Gateway endpoints.
- Global Accelerator accelerators.

Alias records can be created at both the zone apex and subdomain levels.

### CNAME vs Alias Records

| Feature | CNAME | Alias |
|---|---|---|
| Zone apex supported | No | Yes |
| Subdomain supported | Yes | Yes |
| Standard DNS record | Yes | No, Route 53-specific |
| Destination | Another domain name | Supported AWS resources or eligible Route 53 records |
| TTL | Configurable | Determined by the target |
| DNS query charges | Standard charges apply | No additional query charges for supported AWS resource targets |

**Example:**

```text
example.com        A (Alias)    CloudFront Distribution
www.example.com    CNAME        example.com
```

## Route 53 Health Checks

Route 53 health checks monitor the availability of resources and endpoints.

When combined with appropriate DNS routing policies, health checks can help direct subsequent DNS queries towards healthy resources.

```text
                 Route 53
                     |
          Health-Based DNS Routing
                     |
          +----------+----------+
          |                     |
    Primary Endpoint      Secondary Endpoint
       (Unhealthy)             (Healthy)
          X                     |
                                v
                         Client Connection
```

DNS failover is subject to health check detection time and DNS caching.

## Exam Essentials

- Route 53 is a global DNS service.
- Domain registration and DNS hosting are separate capabilities.
- Public hosted zones provide public DNS resolution.
- Private hosted zones provide DNS resolution within associated VPCs.
- CNAME records cannot be created at the zone apex.
- Use Alias records to point a root domain to supported AWS resources.
- Lower MX priority values indicate higher preference.
- Route 53 health checks and routing policies support DNS-based failover.

## References

- [Amazon Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Working with Hosted Zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html)
- [Supported DNS Record Types](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
- [Choosing Between Alias and CNAME Records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
