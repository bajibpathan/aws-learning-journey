# Domain Name System (DNS) – Fundamentals

## Overview

The Domain Name System (DNS) is a distributed, hierarchical naming system that translates human-readable domain names into IP addresses that computers use to communicate with each other.

For example:

```text
www.example.com → 203.0.113.10
```

DNS is used across both public internet and private networks, allowing users and applications to access services using meaningful names instead of IP addresses.

## Core DNS Components

### Recursive Resolver

A recursive resolver receives DNS queries from clients and resolves domain names on their behalf.

- Checks its local cache for existing DNS records.
- Queries other DNS servers when the requested record is unavailable.
- Returns the resolved DNS record to the client.
- Caches responses to improve subsequent lookups.

Examples of public DNS resolvers:

| Provider | IP Address |
|---|---|
| Google Public DNS | `8.8.8.8` |
| Cloudflare DNS | `1.1.1.1` |
| Quad9 DNS | `9.9.9.9` |

### Root Name Server

Root name servers are at the top of the DNS hierarchy.

- Direct recursive resolvers to the appropriate Top-Level Domain (TLD) name servers.
- Do not typically store the IP addresses of individual websites.

### Top-Level Domain (TLD) Name Server

TLD name servers manage DNS delegations for specific top-level domains.

Examples:

- `.com`
- `.org`
- `.net`
- `.uk`
- `.ca`

They direct recursive resolvers towards the authoritative name servers responsible for the requested domain, potentially through additional delegation levels.

### Authoritative Name Server

An authoritative name server maintains the official DNS records for a domain and provides authoritative answers to DNS queries.

Common DNS records include:

| Record | Purpose |
|---|---|
| A | Maps a domain name to an IPv4 address |
| AAAA | Maps a domain name to an IPv6 address |
| CNAME | Maps a domain name to another domain name |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text-based information |

Amazon Route 53 provides authoritative DNS services for domains configured with its hosted zones.

## DNS Resolution Process

Consider a user accessing `www.ritualroast.co.uk` through a web browser.

```text
Browser
   |
   v
Browser DNS Cache
   |
   | Cache Miss
   v
Operating System DNS Cache
   |
   | Cache Miss
   v
Recursive DNS Resolver
   |
   | Cache Miss
   |
   +--> Root Name Server
   |       Returns .com name servers
   |
   +--> TLD / Delegation Name Servers
   |       Returns authoritative name servers
   |
   +--> Authoritative Name Server
           Returns requested DNS record
```

The DNS resolution process works as follows:

1. The browser checks its local DNS cache.
2. If unresolved, the operating system checks its DNS cache.
3. If unresolved, the query is forwarded to a recursive resolver.
4. The recursive resolver checks its own cache.
5. If the record is unavailable, it queries a root name server.
6. The root name server returns a referral to the appropriate TLD name servers.
7. The resolver follows DNS delegations to locate the authoritative name server.
8. The authoritative name server returns the requested DNS record.
9. The recursive resolver returns the resolved IP address to the client.
10. The browser connects to the destination web server.

## DNS Caching and TTL

DNS responses are cached at multiple levels:

- Browser.
- Operating system.
- Recursive resolver.

Time to Live (TTL) determines how long a DNS record can be cached before it needs to be resolved again.

| Higher TTL | Lower TTL |
|---|---|
| Fewer DNS queries | More DNS queries |
| Reduced DNS lookup overhead | Increased DNS lookup overhead |
| DNS changes may take longer to become visible | DNS changes can become visible sooner |

## Recursive vs Authoritative DNS Servers

| Feature | Recursive Resolver | Authoritative Name Server |
|---|---|---|
| Primary purpose | Resolves DNS queries | Maintains official DNS records |
| Queries other DNS servers | Yes, when required | Not required for its own authoritative records |
| Caches DNS responses | Yes | Not its primary purpose |
| Source of DNS records | Other DNS servers or cache | Hosted DNS zone |
| Example | Google Public DNS | Amazon Route 53 authoritative DNS |

## Amazon Route 53

Amazon Route 53 is a highly available and scalable AWS DNS service.

Its primary capabilities include:

- Domain registration.
- Public and private DNS hosting.
- DNS-based traffic routing.
- Endpoint health checks.

Route 53 can manage DNS records for domains registered with AWS or third-party domain registrars.

## Exam Essentials

- DNS translates domain names into IP addresses and other DNS records.
- Recursive resolvers perform DNS lookups on behalf of clients.
- Root and TLD name servers provide DNS referrals.
- Authoritative name servers maintain official DNS records.
- TTL controls DNS record cache duration.
- Amazon Route 53 provides authoritative DNS services.
- DNS resolves the destination; it does not forward application traffic to the destination.

## References

- [What is DNS?](https://aws.amazon.com/route53/what-is-dns/)
- [What is Amazon Route 53?](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
