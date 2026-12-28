# AWS Firewall Manager

## What is AWS Firewall Manager?

AWS Firewall Manager is a centralized security management service that enables organizations to configure, manage, and enforce firewall rules and security policies across multiple AWS accounts and resources within AWS Organizations.

Instead of configuring firewall rules individually in each AWS account, administrators can define security policies centrally and automatically apply them to resources within the defined policy scope.

**Define security policies once and enforce them across the organization.**

## 1. Key Features

| Feature | Description |
|---------|-------------|
| Centralized Management | Manage security policies from a central administrator account. |
| Multi-Account Protection | Enforce security policies across multiple AWS accounts. |
| Automatic Protection | Apply security policies to newly created resources and accounts within the policy scope. |
| Policy Enforcement | Maintain consistent firewall configurations across environments. |
| Resource-Based Protection | Apply policies to specific resource types or resources with particular tags. |
| Managed Rules | Supports AWS and third-party managed security rules. |
| Custom Rules | Supports organization-specific security requirements. |
| Compliance Monitoring | Identify resources that do not comply with defined security policies. |
| Automatic Remediation | Automatically correct supported noncompliant resource configurations when enabled. |

## 2. Supported AWS Security Services

AWS Firewall Manager integrates with multiple AWS security services.

| AWS Service | Purpose |
|-------------|---------|
| AWS WAF | Centrally manage web application firewall rules and Web ACLs. |
| AWS Shield Advanced | Centrally manage DDoS protection for eligible resources. |
| AWS Network Firewall | Manage network firewall policies across VPCs. |
| VPC Security Groups | Enforce consistent security group configurations. |
| Network ACLs | Centrally manage supported subnet-level network access control rules. |
| Route 53 Resolver DNS Firewall | Manage DNS filtering rules across VPCs. |
| Third-Party Firewalls | Centrally manage supported third-party firewall solutions. |

Firewall Manager does not replace these security services. It provides a centralized management and policy enforcement layer.

## 3. AWS Firewall Manager Architecture

```mermaid
flowchart TD
    A[AWS Organizations] --> B[Firewall Manager Administrator Account]
    B --> C[Centralized Security Policies]

    C --> D[Development Account]
    C --> E[Testing Account]
    C --> F[Production Account]

    D --> G[Protected AWS Resources]
    E --> H[Protected AWS Resources]
    F --> I[Protected AWS Resources]

    C -.-> J[Compliance Monitoring]
    J -.-> K[Automatic Remediation]
```

The Firewall Manager administrator defines security policies and specifies the accounts and resources to which those policies apply.

Firewall Manager continuously evaluates supported resources against the configured policies.

## 4. Prerequisites

Before using AWS Firewall Manager, the following prerequisites generally apply:

- Configure AWS Organizations with all features enabled.
- Designate a Firewall Manager administrator account.
- Enable AWS Config where required for the selected policy types.
- Configure the necessary IAM permissions.
- Complete any service-specific prerequisites.

The exact prerequisites depend on the security policy type being implemented.

## 5. Firewall Manager Security Policies

A Firewall Manager security policy defines the security configuration that must be applied to resources within its scope.

### Policy Components

| Component | Description |
|-----------|-------------|
| Policy Type | Identifies the security service being managed. |
| Account Scope | Defines the AWS accounts included or excluded. |
| Organizational Unit Scope | Defines the organizational units covered by the policy. |
| Resource Type | Identifies the resources to be protected. |
| Resource Tags | Includes or excludes resources based on tags. |
| Security Rules | Defines the required security configurations. |
| Remediation | Determines whether supported noncompliant resources are automatically corrected. |

### Policy Scope

Firewall Manager policies can target:

- All applicable accounts within an organization.
- Specific AWS accounts.
- Specific Organizational Units (OUs).
- Supported resources of a particular type.
- Resources with specific tags.

This allows organizations to implement different security requirements for development, testing, and production environments.

### Example – Environment-Based Security Policies

| Environment | Resource Tag | Security Policy |
|-------------|--------------|-----------------|
| Development | Environment=Dev | Baseline security protection |
| Testing | Environment=Test | Application security and monitoring |
| Production | Environment=Prod | Strict security rules and enhanced protection |

## 6. How AWS Firewall Manager Works

1. Configure AWS Organizations.
2. Designate a Firewall Manager administrator account.
3. Create a centralized security policy.
4. Select the security service to be managed.
5. Configure the accounts, organizational units, and resources within the policy scope.
6. Define the required security rules.
7. Configure automatic remediation where appropriate.
8. Deploy the policy.
9. Monitor resource compliance.
10. Review and remediate noncompliant resources.

### Automatic Protection of New Resources

Firewall Manager continuously evaluates newly created accounts and resources within the configured policy scope.

For example, if a new Application Load Balancer is created in a production account, Firewall Manager can automatically associate the required AWS WAF protection when the resource matches the policy scope and automatic remediation is enabled.

```mermaid
flowchart TD
    A[Centralized Security Policy] --> B[Monitor Organization Resources]
    B --> C[New Resource Created]
    C --> D{Resource Within Policy Scope?}

    D -->|No| E[No Policy Applied]
    D -->|Yes| F{Resource Compliant?}

    F -->|Yes| G[Continue Monitoring]
    F -->|No| H[Report Noncompliance]

    H --> I{Automatic Remediation Enabled?}
    I -->|Yes| J[Apply Required Security Configuration]
    I -->|No| K[Manual Remediation]
```

## 7. Managed Rules and Custom Rules

### Managed Rules

Managed rules are predefined security rules maintained by AWS or third-party security vendors.

AWS Firewall Manager can centrally deploy supported AWS WAF managed rule groups across multiple accounts and resources.

Examples of protection include:

- SQL injection protection.
- Cross-site scripting protection.
- Known malicious IP address filtering.
- Common web vulnerability protection.
- Malicious bot traffic detection.

Third-party managed rule groups and supported firewall solutions may be available through AWS Marketplace.

Examples of security vendors include Fortinet, F5, and Sophos, depending on the supported offering.

### Custom Rules

Organizations can define custom security rules based on their specific security requirements.

Examples include:

- Blocking unauthorized IP address ranges.
- Restricting access to administrative ports.
- Enforcing approved security group configurations.
- Applying geographic restrictions.
- Configuring application-specific rate-based rules.
- Blocking access to malicious DNS domains.

Firewall Manager enables organizations to centrally enforce these rules across applicable resources.

## 8. Compliance Monitoring and Remediation

AWS Firewall Manager continuously monitors resources against configured security policies.

| Compliance Status | Description |
|-------------------|-------------|
| Compliant | Resource satisfies the configured security policy. |
| Noncompliant | Resource does not satisfy the configured security policy. |

When automatic remediation is enabled, Firewall Manager can correct supported noncompliant configurations.

### Example

An organization requires all production Application Load Balancers to be protected by AWS WAF.

- A developer creates a new Application Load Balancer.
- Firewall Manager identifies that the resource is within the production security policy scope.
- Firewall Manager detects that the required WAF protection is missing.
- Firewall Manager reports the resource as noncompliant.
- If automatic remediation is enabled, Firewall Manager applies the required protection.

This helps reduce configuration drift and maintain consistent security controls.

## 9. Common Use Cases

| Use Case | Description |
|----------|-------------|
| Organization-Wide WAF Protection | Enforce consistent web application protection across multiple accounts. |
| Centralized DDoS Protection | Manage Shield Advanced protection for eligible resources. |
| Security Group Governance | Enforce approved security group configurations. |
| Network Firewall Management | Maintain consistent network firewall policies across VPCs. |
| DNS Security | Centrally block malicious or unauthorized DNS domains. |
| Regulatory Compliance | Enforce standardized security controls across environments. |
| Account Onboarding | Apply required security policies to newly added accounts within the policy scope. |
| Security Configuration Drift | Detect and remediate supported noncompliant configurations. |

## 10. AWS Firewall Manager vs AWS WAF vs AWS Shield

| Feature | AWS Firewall Manager | AWS WAF | AWS Shield |
|---------|----------------------|---------|------------|
| Primary Purpose | Centralized security management | Web application protection | DDoS protection |
| Multi-Account Management | Yes | Not its primary purpose | Not its primary purpose |
| AWS Organizations Integration | Yes | Can be centrally managed through Firewall Manager | Can be centrally managed through Firewall Manager |
| SQL Injection Protection | Through AWS WAF policies | Yes | No |
| Cross-Site Scripting Protection | Through AWS WAF policies | Yes | No |
| DDoS Protection | Through Shield Advanced policies | Application-layer mitigation through configured rules | Yes |
| Automatic Policy Enforcement | Yes, when configured | Evaluates configured Web ACL rules | Provides DDoS detection and mitigation |
| Primary Use Case | Enterprise-wide security governance | Protect web applications and APIs | Maintain application availability during DDoS attacks |

### Service Relationship

```mermaid
flowchart TD
    A[AWS Firewall Manager] --> B[AWS WAF]
    A --> C[AWS Shield Advanced]
    A --> D[AWS Network Firewall]
    A --> E[VPC Security Groups]
    A --> F[Network ACLs]
    A --> G[Route 53 Resolver DNS Firewall]

    B --> H[Web Application Protection]
    C --> I[DDoS Protection]
    D --> J[Network Traffic Inspection]
    E --> K[Resource-Level Access Control]
    F --> L[Subnet-Level Access Control]
    G --> M[DNS Traffic Filtering]
```

## Key Points for the AWS Certification Exam

- AWS Firewall Manager is a centralized security management service.
- It integrates with AWS Organizations to manage security policies across multiple AWS accounts.
- Administrators define security policies centrally and enforce them across resources within the policy scope.
- Policies can target accounts, organizational units, resource types, and resource tags.
- Firewall Manager supports AWS WAF, Shield Advanced, Network Firewall, Security Groups, Network ACLs, and Route 53 Resolver DNS Firewall.
- It can automatically protect newly created resources within the configured policy scope.
- It supports compliance monitoring and automatic remediation.
- It supports AWS managed rules, supported third-party managed rules, and custom security rules.
- AWS Firewall Manager manages security policies rather than directly inspecting application or network traffic.
- Firewall Manager is particularly useful for enterprise multi-account environments.

## Best Practices

- Use a dedicated security administrator account for centralized security management.
- Organize AWS accounts into appropriate organizational units.
- Define standardized security policies across environments.
- Use resource tags to control policy scope.
- Test security policies in non-production environments before production deployment.
- Enable automatic remediation where appropriate.
- Monitor resource compliance regularly.
- Apply least-privilege permissions to security administrators.
- Review managed rule groups and custom security rules periodically.
- Monitor Firewall Manager and associated security service costs.

## References

- [AWS Firewall Manager](https://aws.amazon.com/firewall-manager/)
- [AWS Firewall Manager Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)
- [AWS Firewall Manager Prerequisites](https://docs.aws.amazon.com/waf/latest/developerguide/fms-prereq.html)
- [AWS Firewall Manager Pricing](https://aws.amazon.com/firewall-manager/pricing/)
- [AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [AWS Marketplace](https://aws.amazon.com/marketplace/)
