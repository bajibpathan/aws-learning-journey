# AWS Shield

## What is AWS Shield?

AWS Shield is a managed Distributed Denial of Service (DDoS) protection service that helps protect applications running on AWS against malicious traffic intended to disrupt application availability.

AWS Shield provides automatic attack detection and mitigation capabilities to minimize application downtime and maintain availability for legitimate users.

Depending on the protection tier, AWS Shield helps protect against attacks targeting:

- Layer 3 – Network Layer.
- Layer 4 – Transport Layer.
- Layer 7 – Application Layer.

AWS Shield is an important component of a defense-in-depth security architecture.

## 1. What is a DDoS Attack?

A Distributed Denial of Service (DDoS) attack occurs when multiple distributed systems generate excessive traffic or requests against a target application or infrastructure resource.

The objective is to overwhelm the available resources and prevent legitimate users from accessing the application.

Attack traffic may originate from compromised computers, servers, or internet-connected devices collectively known as a botnet.

### Potential Impact

- Application unavailability.
- Increased response times.
- Network bandwidth exhaustion.
- Infrastructure resource exhaustion.
- Increased infrastructure costs.
- Business and revenue loss.
- Violation of application availability objectives.

### DDoS Attack Types

| Attack Type | OSI Layer | Description |
|-------------|-----------|-------------|
| Volumetric Attacks | Layer 3/4 | Attempt to exhaust available network bandwidth. |
| UDP Flood | Layer 4 | Overwhelms network resources with excessive UDP traffic. |
| TCP SYN Flood | Layer 4 | Attempts to exhaust available TCP connection resources. |
| HTTP Flood | Layer 7 | Overwhelms application resources with excessive HTTP requests. |

## 2. How AWS Shield Works

AWS Shield continuously monitors traffic patterns and uses automated detection and mitigation techniques to protect supported AWS resources.

Potential attack indicators include:

- Sudden increases in traffic volume.
- Abnormal request patterns.
- Unusual network traffic characteristics.
- Unexpected geographical traffic patterns.
- Abnormal connection rates.

Detection and mitigation capabilities depend on the protected resource and Shield protection tier.

```mermaid
flowchart TD
    A[Internet Traffic] --> B[AWS Shield Protection]
    B --> C{Traffic Analysis}
    C -->|Attack Traffic| D[Mitigate Malicious Traffic]
    C -->|Legitimate Traffic| E[Protected AWS Resource]
    E --> F[Application]
```

AWS Shield helps mitigate malicious traffic while allowing legitimate users to continue accessing protected applications.

## 3. AWS Shield Protection Tiers

AWS Shield provides two protection tiers:

- AWS Shield Standard.
- AWS Shield Advanced.

### AWS Shield Standard

AWS Shield Standard provides automatic protection against common network and transport-layer DDoS attacks.

It is available to AWS customers at no additional charge and does not require a separate subscription.

### Key Features

- Automatically enabled.
- No additional subscription cost.
- Protection against common Layer 3 and Layer 4 DDoS attacks.
- Automatic attack detection and mitigation.
- No additional configuration required for standard protection.
- Enhanced infrastructure protection when using AWS edge services such as CloudFront and Route 53.

AWS Shield Standard does not include AWS WAF usage or dedicated access to the Shield Response Team.

### AWS Shield Advanced

AWS Shield Advanced is a paid subscription service that provides enhanced DDoS protection for eligible AWS resources.

It is designed for organizations that require greater visibility, advanced mitigation capabilities, and additional support during DDoS attacks.

### Key Features

- Enhanced network and transport-layer DDoS protection.
- Application-layer DDoS protection through AWS WAF integration.
- Resource-specific attack detection and mitigation.
- Detailed DDoS event visibility and reporting.
- Integration with Amazon CloudWatch.
- Access to the AWS Shield Response Team, subject to support plan requirements.
- Automatic application-layer DDoS mitigation when configured.
- DDoS-related cost protection for eligible charges.
- Coverage of eligible AWS WAF usage charges.

AWS Shield Advanced requires customers to subscribe and configure protection for eligible resources.

## 4. Supported AWS Resources

AWS Shield Advanced supports protection for selected internet-facing AWS resources.

| AWS Resource | Protection Supported |
|--------------|----------------------|
| Amazon CloudFront | Yes |
| Amazon Route 53 Hosted Zones | Yes |
| AWS Global Accelerator | Yes |
| Application Load Balancer | Yes |
| Classic Load Balancer | Yes |
| Network Load Balancer | Through associated Elastic IP addresses |
| Amazon EC2 | Through associated Elastic IP addresses |

AWS Shield Advanced protection is configured for eligible resources rather than an entire VPC directly.

## 5. AWS Shield Standard vs AWS Shield Advanced

| Feature | Shield Standard | Shield Advanced |
|---------|-----------------|-----------------|
| Pricing | No additional charge | Paid subscription |
| Activation | Automatic | Subscription and resource configuration |
| Layer 3 Protection | Yes | Enhanced |
| Layer 4 Protection | Yes | Enhanced |
| Layer 7 DDoS Protection | Not included as dedicated application-layer mitigation | Supported through AWS WAF integration |
| Attack Detection | Standard | Enhanced |
| Attack Visibility | Limited | Detailed |
| AWS WAF Usage Included | No | Eligible usage included |
| Automatic Application-Layer Mitigation | No | Supported when configured |
| Shield Response Team | No | Available subject to support plan requirements |
| DDoS Cost Protection | No | Available for eligible charges |
| Typical Use Case | General AWS workloads | Business-critical public-facing applications |

## 6. AWS Shield Response Team (SRT)

The AWS Shield Response Team (SRT) consists of AWS security specialists who assist eligible Shield Advanced customers during DDoS attacks.

The team provides 24/7 assistance with DDoS-related incidents.

### Responsibilities

- Assist with DDoS attack investigation.
- Analyze malicious traffic patterns.
- Recommend mitigation strategies.
- Assist with configuring appropriate security protections.
- Support incident response during DDoS events.

Direct access to the Shield Response Team requires AWS Shield Advanced and an eligible AWS Support plan.

Customers can also configure proactive engagement, subject to the applicable requirements, so AWS can contact designated representatives when qualifying DDoS events affect application health.

## 7. AWS Shield and AWS WAF Integration

AWS Shield and AWS WAF complement each other by protecting different layers of an application architecture.

| Service | Primary Responsibility |
|---------|------------------------|
| AWS Shield | DDoS detection and mitigation. |
| AWS WAF | Inspection and filtering of HTTP and HTTPS requests. |

### Defense-in-Depth Architecture

```mermaid
flowchart TD
    A[Internet Users] --> B[Amazon CloudFront]

    S[AWS Shield] -. DDoS Protection .-> B
    W[AWS WAF] -. HTTP Request Inspection .-> B

    B --> C[Application Load Balancer]
    C --> D[Application Servers]
    D --> E[Database]
```

In this architecture:

1. AWS Shield helps protect the public-facing infrastructure against DDoS attacks.
2. AWS WAF inspects HTTP and HTTPS requests against configured security rules.
3. Legitimate requests are forwarded to the application.
4. Application infrastructure processes the requests.

AWS WAF provides protection against common web exploits such as SQL injection and cross-site scripting, while AWS Shield focuses on maintaining application availability during DDoS attacks.

## 8. DDoS Cost Protection

AWS Shield Advanced provides DDoS-related cost protection for eligible AWS charges resulting from qualifying DDoS attacks.

During a DDoS attack, infrastructure consumption may increase because of:

- Additional data transfer.
- Increased load balancer usage.
- Increased CloudFront request processing.
- Auto Scaling activities.

Eligible customers may request service credits for qualifying DDoS-related charges, subject to AWS terms and conditions.

DDoS cost protection is not an automatic reimbursement for every infrastructure cost incurred during an attack.

## 9. Monitoring and Visibility

AWS Shield provides visibility into DDoS events and protected resources.

Shield Advanced provides more detailed monitoring and reporting capabilities.

| Monitoring Feature | Purpose |
|--------------------|---------|
| AWS Shield Dashboard | View protection status and DDoS events. |
| Global Threat Dashboard | View aggregated DDoS threat activity across AWS. |
| Amazon CloudWatch | Monitor supported DDoS metrics and configure alarms. |
| AWS WAF Logs | Analyze application-layer request patterns. |
| Route 53 Health Checks | Monitor application health and improve health-based detection for supported configurations. |

Monitoring helps security and operations teams investigate incidents and evaluate mitigation effectiveness.

## 10. AWS Shield Management Console

AWS WAF and AWS Shield can be accessed through the combined AWS WAF & Shield Management Console.

### Accessing AWS Shield

1. Sign in to the AWS Management Console.
2. Search for AWS Shield.
3. Open the AWS WAF & Shield console.
4. Navigate to the Shield section.
5. Review the available protection options and threat dashboard.

AWS Shield Standard is automatically available without requiring a subscription.

### Shield Advanced Configuration Overview

For organizations subscribing to Shield Advanced, the configuration process includes:

1. Subscribe to AWS Shield Advanced.
2. Identify eligible business-critical resources.
3. Configure resource protection.
4. Associate AWS WAF Web ACLs where applicable.
5. Configure application health checks where supported.
6. Configure monitoring and notifications.
7. Configure Shield Response Team access where required.
8. Review protection status and DDoS event information.

AWS Shield Advanced should only be enabled after reviewing its pricing, subscription commitments, and organizational requirements.

## 11. AWS Shield vs AWS WAF

| Feature | AWS Shield | AWS WAF |
|---------|------------|---------|
| Primary Purpose | DDoS protection | Web application protection |
| Network-Layer Protection | Yes | No |
| Transport-Layer Protection | Yes | No |
| Application-Layer Protection | DDoS mitigation through applicable Advanced capabilities | Yes |
| SQL Injection Protection | Not directly | Yes |
| Cross-Site Scripting Protection | Not directly | Yes |
| Custom HTTP Inspection Rules | Through AWS WAF integration | Yes |
| Rate-Based Rules | Through AWS WAF integration | Yes |
| Dedicated DDoS Response Team | Shield Advanced with eligible support plan | No |
| Primary Security Objective | Application availability | Protection against malicious web requests |

## 12. Common Use Cases

| Use Case | Recommended Protection |
|----------|------------------------|
| General AWS-hosted applications | Shield Standard |
| Public-facing websites | Shield Standard and AWS WAF |
| Business-critical e-commerce platforms | Shield Advanced and AWS WAF |
| Financial services applications | Shield Advanced where justified by risk and availability requirements |
| Public-facing APIs | Shield Standard and AWS WAF where supported |
| Critical DNS infrastructure | Shield Advanced for eligible Route 53 hosted zones |
| Applications requiring specialized DDoS response support | Shield Advanced with an eligible AWS Support plan |

## Key Points for the AWS Certification Exam

- AWS Shield is a managed DDoS protection service.
- Shield Standard is automatically enabled at no additional charge.
- Shield Standard protects against common Layer 3 and Layer 4 DDoS attacks.
- Shield Advanced is a paid subscription that provides enhanced DDoS protection.
- Shield Advanced supports application-layer DDoS mitigation through AWS WAF integration.
- Shield Advanced protection must be configured for eligible resources.
- The Shield Response Team is available to eligible Shield Advanced customers.
- Shield Advanced provides DDoS-related cost protection for qualifying charges.
- AWS WAF protects against common application-layer exploits such as SQL injection and cross-site scripting.
- AWS Shield and AWS WAF complement each other in a defense-in-depth architecture.

## Best Practices

- Use Amazon CloudFront for public-facing web applications where appropriate.
- Use Amazon Route 53 for resilient DNS infrastructure.
- Combine AWS Shield with AWS WAF for comprehensive application protection.
- Configure rate-based rules to mitigate excessive application requests.
- Prevent direct access to application origins that bypass edge protection.
- Monitor application health and DDoS-related metrics.
- Configure appropriate CloudWatch alarms.
- Maintain an incident response plan for DDoS events.
- Evaluate Shield Advanced based on business criticality, availability requirements, and cost.
- Obtain organizational approval before subscribing to Shield Advanced.

## References

- [AWS Shield](https://aws.amazon.com/shield/)
- [AWS Shield Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [AWS Shield Advanced](https://aws.amazon.com/shield/features/)
- [AWS Shield Pricing](https://aws.amazon.com/shield/pricing/)
- [AWS WAF](https://aws.amazon.com/waf/)
- [AWS Best Practices for DDoS Resiliency](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/welcome.html)
