# Amazon Route 53 – CNAME vs Alias Records

AWS services such as Application Load Balancers, CloudFront, Elastic Beanstalk, and API Gateway provide service-specific DNS endpoints.

Route 53 allows users to access these services using custom domain names instead of AWS-generated endpoints.

## CNAME Records

A CNAME record maps one domain name to another domain name.

Example:

```
www.example.com
        |
      CNAME
        |
Application Load Balancer DNS Name
```

- Supports subdomains.
- Can point to AWS or external DNS names.
- TTL can be configured.
- Standard DNS query charges apply.
- Cannot be created at the zone apex.

## Alias Records

An Alias record is a Route 53-specific extension to DNS that maps a domain name to supported AWS resources or eligible records within the same hosted zone.

Supported AWS resources include:

- Application Load Balancers.
- Network Load Balancers.
- CloudFront distributions.
- S3 static website endpoints.
- Elastic Beanstalk environments.
- API Gateway custom domain endpoints.
- AWS Global Accelerator.

Alias records cannot directly target an EC2 instance's public DNS name.

## Zone Apex

The zone apex is the root domain name without a subdomain.

```
example.com       → Zone Apex
www.example.com  → Subdomain
```

To map a zone apex to a supported AWS resource, use a Route 53 Alias record.

## CNAME vs Alias Records

| Feature | CNAME | Alias |
|---|---|---|
| Zone apex supported | No | Yes |
| Subdomains supported | Yes | Yes |
| Standard DNS record | Yes | No |
| AWS-specific | No | Yes |
| External DNS names | Supported | Not arbitrary external names |
| TTL | Configurable | Inherited from target |
| DNS query charges | Applicable | Free for supported AWS resource targets |
| EC2 public DNS name | Supported | Not directly supported |

## Example Configuration

| Record Name | Record Type | Destination |
|---|---|---|
| example.com | A – Alias | CloudFront distribution |
| www.example.com | CNAME | ritualroast.co.uk |
| api.example.com | A – Alias | API Gateway custom domain |

## Exam Essentials

- Use Alias records when mapping the zone apex to supported AWS resources.
- Prefer Alias records for supported AWS endpoints.
- Alias records automatically accommodate changes to the target resource's IP addresses.
- Alias records cannot directly target EC2 instance DNS names.
- CNAME records cannot be created at the zone apex.

## References

- [Choosing Between Alias and CNAME Records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
