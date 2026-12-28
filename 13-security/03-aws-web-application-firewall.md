# AWS Web Application Firewall (AWS WAF)

## What is AWS WAF?

AWS Web Application Firewall (WAF) is a managed security service that protects web applications and APIs against common web exploits and malicious HTTP and HTTPS requests.

AWS WAF allows organizations to monitor, inspect, and control incoming web requests before they reach protected application resources.

AWS WAF operates at **Layer 7 (Application Layer)** of the OSI model.

### Common Threats

- SQL Injection (SQLi).
- Cross-Site Scripting (XSS).
- Malicious HTTP requests.
- Automated bot traffic.
- Application-layer attacks.
- Excessive request rates.
- Requests originating from known malicious IP addresses.

## 1. Supported AWS Resources

AWS WAF integrates with several AWS services that process HTTP and HTTPS traffic.

| AWS Resource | Supported |
|--------------|-----------|
| Amazon CloudFront | Yes |
| Application Load Balancer (ALB) | Yes |
| Amazon API Gateway REST API | Yes |
| AWS AppSync GraphQL API | Yes |
| Amazon Cognito User Pools | Yes |
| AWS App Runner | Yes |
| AWS Verified Access | Yes |
| Network Load Balancer (NLB) | No |
| Gateway Load Balancer (GWLB) | No |
| Amazon EC2 directly | No |

AWS WAF cannot be directly associated with a Network Load Balancer because NLB operates at Layer 4, whereas AWS WAF operates at Layer 7.

AWS Shield can complement AWS WAF by providing DDoS protection.

## 2. AWS WAF Architecture

```mermaid
flowchart TD
    A[Internet Users] --> B[HTTP / HTTPS Requests]
    B --> C[AWS WAF Inspection]
    C --> D{Web ACL Evaluation}

    D -->|Allow| E[Protected AWS Resource]
    D -->|Block| F[HTTP 403 Response]
    D -->|Count| G[Record Match and Continue Evaluation]

    E --> H[CloudFront]
    E --> I[Application Load Balancer]
    E --> J[API Gateway REST API]

    I --> K[EC2 / ECS Applications]
```

AWS WAF is associated with a supported AWS resource rather than deployed as a standalone network appliance.

Incoming requests are evaluated against configured security rules before being allowed to reach the protected application.

## 3. Web Access Control Lists (Web ACLs)

A Web Access Control List (Web ACL) defines the protection strategy for an AWS resource.

A Web ACL contains rules and rule groups that determine how incoming HTTP and HTTPS requests are inspected and processed.

### Web ACL Components

| Component | Description |
|-----------|-------------|
| Rules | Define inspection criteria and actions. |
| Rule Groups | Collections of reusable security rules. |
| Rule Priority | Determines the order in which rules are evaluated. |
| Rule Actions | Define how matching requests are handled. |
| Default Action | Determines how requests are handled when no terminating rule action applies. |
| Resource Association | Identifies the AWS resources protected by the Web ACL. |

### Default Actions

A Web ACL supports two default actions:

- **Allow:** Permit requests that have not been terminated by a matching rule.
- **Block:** Deny requests that have not been terminated by a matching rule.

For publicly accessible web applications, a common configuration is to allow legitimate traffic by default and block requests matching malicious traffic patterns.

## 4. AWS WAF Rules

Rules define the conditions used to inspect incoming web requests and the actions to perform when those conditions are met.

### Rule Inspection Criteria

| Inspection Criteria | Description |
|---------------------|-------------|
| IP Address | Match requests originating from specified IP addresses or CIDR ranges. |
| Geographic Location | Match requests originating from specific countries. |
| String Matching | Inspect requests for specific strings or patterns. |
| Regex Matching | Inspect requests using regular expressions. |
| Size Constraints | Inspect the size of specific request components. |
| SQL Injection | Detect malicious SQL injection patterns. |
| Cross-Site Scripting | Detect potentially malicious scripting patterns. |
| Rate-Based Rules | Identify excessive request rates based on configured aggregation criteria. |
| HTTP Headers | Inspect HTTP request headers. |
| URI Path | Inspect requested application paths. |
| Query Parameters | Inspect URL query parameters. |
| Request Body | Inspect supported portions of the HTTP request body. |

Multiple inspection conditions can be combined using logical statements such as `AND`, `OR`, and `NOT`.

### Example Rule Configuration

| Priority | Rule | Action |
|----------|------|--------|
| 0 | Block known malicious IP addresses | Block |
| 1 | Detect SQL injection | Block |
| 2 | Detect cross-site scripting | Block |
| 3 | Rate-based protection | Block |
| 4 | Monitor suspicious request patterns | Count |
| Default | Remaining requests | Allow |

AWS WAF evaluates rules in ascending numerical priority order.

## 5. AWS WAF Rule Actions

AWS WAF supports the following rule actions.

| Action | Description |
|--------|-------------|
| Allow | Allows the request to reach the protected resource. |
| Block | Prevents the request from reaching the protected resource. |
| Count | Records matching requests and continues rule evaluation. |
| CAPTCHA | Requires the client to complete a CAPTCHA when a valid token is not available. |
| Challenge | Uses a silent browser challenge to validate the client when a valid token is not available. |

### Allow

Allows a matching request to reach the protected application and terminates further Web ACL rule evaluation.

### Block

Blocks a matching request and terminates further Web ACL rule evaluation.

By default, AWS WAF returns an HTTP `403 Forbidden` response.

Custom block responses can also be configured.

### Count

Records requests that match a rule without directly allowing or blocking them.

Count mode is useful for:

- Testing new security rules.
- Identifying potential false positives.
- Monitoring suspicious traffic.
- Evaluating managed rules before enforcing them.

### CAPTCHA

Presents a CAPTCHA puzzle when required to help distinguish human users from automated traffic.

### Challenge

Performs a silent browser challenge to help identify legitimate browser clients and reduce automated malicious traffic.

CAPTCHA and Challenge actions can continue rule evaluation when a valid token is present. Otherwise, they terminate evaluation and return the appropriate challenge response.

## 6. Web ACL Rule Evaluation

```mermaid
flowchart TD
    A[Incoming HTTP Request] --> B[Evaluate Rule 0]
    B --> C{Rule Match?}

    C -->|No| D[Evaluate Next Rule]
    C -->|Yes| E{Rule Action}

    E -->|Allow| F[Forward Request]
    E -->|Block| G[Reject Request]
    E -->|Count| D
    E -->|CAPTCHA or Challenge| H{Valid Token?}

    H -->|Yes| D
    H -->|No| I[Return Challenge Response]

    D --> J{More Rules?}
    J -->|Yes| C
    J -->|No| K[Apply Default Action]
```

A terminating action, such as Allow or Block, stops further rule evaluation.

If no terminating action applies, AWS WAF applies the Web ACL default action.

## 7. AWS WAF Rule Groups

A rule group is a collection of security rules that can be reused across multiple Web ACLs.

### Custom Rule Groups

Custom rule groups are created and maintained by customers according to their application-specific security requirements.

Examples:

- Organization-specific IP blocklists.
- Geographic restrictions.
- Application-specific request validation.
- Custom rate-based protection.

### Managed Rule Groups

Managed rule groups are predefined security rules maintained by AWS or third-party security providers.

They simplify application protection without requiring customers to develop every security rule manually.

### Common AWS Managed Rule Groups

| Managed Rule Group | Purpose |
|--------------------|---------|
| Core Rule Set | Protection against common web vulnerabilities. |
| Known Bad Inputs | Detects known malicious request patterns. |
| SQL Database | Protects against SQL injection attacks. |
| Amazon IP Reputation List | Blocks or identifies requests from known malicious IP addresses. |
| Anonymous IP List | Identifies traffic from anonymous proxies and similar sources. |
| Bot Control | Provides visibility and control over automated bot traffic. |

Some managed rule groups incur additional charges.

## 8. AWS WAF Protection Packs

Protection packs are part of the newer AWS WAF console experience and simplify the configuration of application protection.

A protection pack provides a way to configure Web ACL protection using recommended security rules and managed rule groups.

### Key Benefits

- Simplified security configuration.
- Recommended protection based on application requirements.
- Preconfigured managed rule groups.
- Reduced manual configuration effort.
- Consistent security policies.

Customers can customize the recommended protection by adding individual rules or reusable rule groups.

## 9. Web ACL Capacity Units (WCUs)

AWS WAF uses Web ACL Capacity Units (WCUs) to measure the computational capacity required to process configured security rules.

Different rules consume different numbers of WCUs depending on their complexity.

### Factors Affecting WCU Consumption

- Type of inspection rule.
- Complexity of inspection criteria.
- Number of statements.
- Text transformations.
- Managed rule group capacity.
- Regular expression matching.

### Capacity and Pricing

| Configuration | Capacity |
|---------------|----------|
| Base Web ACL pricing capacity | Up to 1,500 WCUs |
| Maximum Web ACL capacity | 5,000 WCUs |
| Capacity above 1,500 WCUs | Additional charges apply |

WCUs measure rule-processing complexity rather than the number of requests received.

AWS WAF provides capacity-checking capabilities to determine the WCU requirements of configured rules.

### Important Exam Point

Do not confuse AWS WAF WCUs with Amazon DynamoDB WCUs.

| Service | WCU Meaning |
|---------|-------------|
| AWS WAF | Web ACL Capacity Unit |
| Amazon DynamoDB | Write Capacity Unit |

## 10. AWS WAF Regional and Global Scope

AWS WAF supports two deployment scopes.

### Regional Scope

Regional Web ACLs protect supported resources within a specific AWS Region.

Examples:

- Application Load Balancer.
- Amazon API Gateway REST API.
- AWS AppSync.
- Amazon Cognito User Pools.

The Web ACL must be created in the same Region as the protected resource.

### CloudFront Scope

Amazon CloudFront is a global content delivery network.

To associate AWS WAF with a CloudFront distribution, the Web ACL must use the CloudFront scope and be managed through the US East (N. Virginia) Region (`us-east-1`).

The protection applies globally to requests processed by the associated CloudFront distribution.

### Scope Comparison

| Feature | Regional | CloudFront |
|---------|----------|------------|
| Scope | REGIONAL | CLOUDFRONT |
| Deployment | Resource's AWS Region | us-east-1 |
| Protection Coverage | Associated regional resources | Associated global CloudFront distributions |
| Typical Resources | ALB, API Gateway, AppSync | CloudFront |

## 11. Rate-Based Rules

Rate-based rules help protect applications against excessive request rates.

AWS WAF monitors requests over a configured evaluation window and applies the configured action when the estimated request rate exceeds the specified threshold.

### Common Use Cases

- Application-layer DDoS mitigation.
- API abuse prevention.
- Login endpoint protection.
- Excessive automated requests.
- Web scraping mitigation.

Rate-based rules can aggregate requests using IP addresses or other supported aggregation criteria.

Rate-based rules are not intended to provide precise application-level rate limiting.

## 12. Monitoring and Logging

AWS WAF provides monitoring and logging capabilities to help organizations understand application traffic and identify security threats.

| Service / Feature | Purpose |
|-------------------|---------|
| Amazon CloudWatch Metrics | Monitor allowed, blocked, counted, and challenged requests. |
| Sampled Requests | Review samples of requests evaluated by AWS WAF. |
| Amazon CloudWatch Logs | Store and analyze WAF request logs. |
| Amazon S3 | Store WAF logs for retention and analysis. |
| Amazon Data Firehose | Deliver WAF logs to supported destinations. |

Monitoring helps security teams identify attack patterns, evaluate rule effectiveness, and investigate false positives.

## 13. AWS WAF vs Security Groups vs AWS Shield

| Feature | AWS WAF | Security Groups | AWS Shield |
|---------|---------|-----------------|------------|
| Primary Purpose | Web application protection | Network access control | DDoS protection |
| OSI Layer | Layer 7 | Primarily Layers 3 and 4 | Layers 3 and 4, with application-layer capabilities in Shield Advanced |
| Inspection | HTTP/HTTPS request content | IP addresses, protocols, and ports | DDoS traffic patterns |
| SQL Injection Protection | Yes | No | Not directly |
| Cross-Site Scripting Protection | Yes | No | Not directly |
| Network Load Balancer Association | No | Supported | Supported for applicable protection |
| Custom Web Security Rules | Yes | No | Uses AWS WAF for applicable application-layer protection |

These services complement each other as part of a defense-in-depth security architecture.

## Key Points for the AWS Certification Exam

- AWS WAF operates at Layer 7 of the OSI model.
- AWS WAF protects applications against common web exploits such as SQL injection and cross-site scripting.
- AWS WAF supports Application Load Balancers but not direct association with Network Load Balancers.
- Web ACLs contain rules, rule groups, and a default action.
- Web ACL default actions are Allow or Block.
- Rule actions include Allow, Block, Count, CAPTCHA, and Challenge.
- Count mode is useful for testing security rules without blocking traffic.
- Managed rule groups simplify protection against common web vulnerabilities.
- Rate-based rules help mitigate excessive application requests.
- WCUs measure the capacity required to evaluate WAF rules.
- The base Web ACL pricing includes up to 1,500 WCUs.
- Regional Web ACLs must be created in the same Region as the protected resource.
- CloudFront Web ACLs use the CloudFront scope and are managed through us-east-1.
- AWS WAF and AWS Shield can be used together to strengthen application protection.

## Best Practices

- Use AWS Managed Rules as a baseline for application protection.
- Test new rules in Count mode before enabling Block actions.
- Configure rate-based rules for sensitive application endpoints.
- Monitor CloudWatch metrics and WAF logs.
- Review and tune rules regularly to reduce false positives.
- Configure IP and geographic restrictions based on business requirements.
- Monitor WCU consumption and associated costs.
- Protect public-facing applications using multiple security layers.
- Avoid exposing application origins through paths that bypass AWS WAF.
- Use AWS WAF alongside AWS Shield where appropriate.
- Manage Web ACL configurations through Infrastructure as Code for consistent deployments.

## References

- [AWS WAF](https://aws.amazon.com/waf/)
- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS WAF Web ACLs](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl.html)
- [AWS WAF Rules](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rules.html)
- [AWS WAF Rule Actions](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-action.html)
- [AWS Managed Rules](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups.html)
- [Web ACL Capacity Units](https://docs.aws.amazon.com/waf/latest/developerguide/aws-waf-capacity-units.html)
- [AWS WAF Pricing](https://aws.amazon.com/waf/pricing/)
- [AWS Shield](https://aws.amazon.com/shield/)
