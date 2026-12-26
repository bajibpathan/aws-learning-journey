# Amazon Route 53 – Multivalue Answer Routing Policy

Multivalue Answer routing allows Route 53 to return multiple healthy DNS records in response to a DNS query.

Unlike simple routing, it supports individual health checks for each resource, improving application availability through DNS-based routing.

## How Multivalue Answer Routing Works

- Create multiple independent records with the same DNS name and record type.
- Each record points to a separate resource.
- Associate individual health checks with each resource.
- Route 53 returns up to eight healthy records per DNS query.
- The client selects an IP address from the returned records.

```text
                 Amazon Route 53
              Multivalue Answer Routing
                         |
           +------+------+------+
           |      |      |      |
         EC2-1  EC2-2  EC2-3  EC2-4
         Healthy Healthy Failed Healthy
           |      |      X      |
           +------+------+------+
                  |
          Healthy IP addresses
          returned to client
```

## Health Check Behaviour

| Scenario | Route 53 Behaviour |
|---|---|
| More than eight healthy records | Returns up to eight healthy records |
| Eight or fewer healthy records | Returns all healthy records |
| Individual resource unhealthy | Excludes the unhealthy record when healthy records are available |
| All resources unhealthy | Returns up to eight unhealthy records |
| Record without a health check | Considers the record healthy |

## Example Configuration

| Record Name | Record Type | Value | Health Check |
|---|---|---|---|
| www.example.com | A | 192.0.2.10 | Health-Check-1 |
| www.example.com | A | 192.0.2.20 | Health-Check-2 |
| www.example.com | A | 192.0.2.30 | Health-Check-3 |

Each record uses the Multivalue Answer routing policy and has a unique record identifier.

## Simple vs Multivalue Answer Routing

| Feature | Simple Routing | Multivalue Answer Routing |
|---|---|---|
| Multiple IP addresses | Supported | Supported |
| Independent records for the same name and type | No | Yes |
| Individual resource health checks | No | Yes |
| Health-based DNS responses | No for individual non-alias values | Yes |
| Maximum healthy records returned | Not limited to eight | Eight |
| Alias records | Supported | Not supported |

## Important Considerations

- Multivalue Answer routing improves availability through DNS-based traffic distribution.
- DNS caching can delay the removal of unhealthy endpoints from client responses.
- It does not guarantee equal traffic distribution.
- It is not a substitute for Elastic Load Balancing.

## References

- [Multivalue Answer Routing Policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-multivalue.html)
