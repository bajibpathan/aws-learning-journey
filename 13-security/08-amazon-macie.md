# Amazon Macie

## What is Amazon Macie?

Amazon Macie is a managed data security service that uses machine learning and pattern matching to discover sensitive data and identify potential data security risks in Amazon S3.

Amazon Macie helps organizations identify, monitor, and protect sensitive information stored in S3 buckets across one or more AWS accounts.

It is particularly useful for data security, privacy, compliance, and data governance requirements.

## 1. Key Features

| Feature | Description |
|---------|-------------|
| Sensitive Data Discovery | Identifies sensitive information stored in Amazon S3 objects. |
| S3 Bucket Inventory | Maintains an inventory of S3 general purpose buckets. |
| Security Monitoring | Evaluates S3 bucket security and access control configurations. |
| Machine Learning | Helps identify and classify sensitive information. |
| Pattern Matching | Detects sensitive data using predefined and custom patterns. |
| Managed Data Identifiers | Provides predefined criteria for detecting common sensitive data types. |
| Custom Data Identifiers | Allows organizations to define their own sensitive data detection criteria. |
| Multi-Account Management | Supports centralized data security management across AWS accounts. |
| Automated Response | Integrates with EventBridge, Lambda, and SNS for notifications and remediation workflows. |

## 2. Amazon Macie Architecture

```mermaid
flowchart TD
    A[S3 Bucket - Account A] --> D[Amazon Macie]
    B[S3 Bucket - Account B] --> D
    C[S3 Bucket - Account C] --> D

    E[Managed Data Identifiers] --> D
    F[Custom Data Identifiers] --> D

    D --> G[Security Findings]
    G --> H[Amazon EventBridge]

    H --> I[AWS Lambda]
    H --> J[Amazon SNS]

    I --> K[Remediation Workflow]
    J --> L[Security Administrator]
```

### How Amazon Macie Works

1. Macie discovers and maintains an inventory of S3 general purpose buckets.
2. It evaluates bucket security and access control configurations.
3. Sensitive data discovery analyzes eligible S3 objects.
4. Macie uses managed and custom data identifiers to detect sensitive information.
5. Macie generates findings when supported security risks or sensitive data are identified.
6. Findings can be published to Amazon EventBridge.
7. EventBridge can trigger notifications or automated remediation workflows.

Amazon Macie generates findings but does not automatically remove sensitive data or correct security configurations by default.

## 3. S3 Bucket Inventory and Security Monitoring

Amazon Macie maintains an inventory of S3 general purpose buckets and evaluates their security posture.

### Monitoring Capabilities

| Security Configuration | Description |
|------------------------|-------------|
| Public Access | Identifies publicly accessible S3 buckets. |
| Block Public Access | Monitors bucket-level Block Public Access settings. |
| Encryption | Evaluates bucket encryption configurations. |
| Bucket Policies | Evaluates access permissions associated with bucket policies. |
| Cross-Account Access | Identifies buckets shared with external AWS accounts. |
| Sensitive Data | Identifies sensitive information through configured discovery capabilities. |

### Example – S3 Public Access

Consider an S3 bucket containing confidential organizational documents.

1. An administrator modifies the bucket's access configuration.
2. The modification makes the bucket publicly accessible.
3. Amazon Macie identifies the security risk.
4. Macie generates a policy finding.
5. EventBridge triggers a notification to the security team.
6. The security team investigates and restores the appropriate access configuration.

Macie can also generate findings when supported security settings, such as Block Public Access, are disabled.

## 4. Sensitive Data Discovery

Amazon Macie analyzes eligible S3 objects to identify sensitive information.

It supports the discovery of multiple categories of sensitive data.

| Data Category | Examples |
|---------------|----------|
| Personally Identifiable Information (PII) | Passport numbers, driver's license numbers, social security numbers, and national identification numbers. |
| Financial Information | Credit card numbers and bank account information. |
| Credentials | AWS secret access keys, private keys, and supported credential formats. |
| Personal Information | Names, addresses, and other supported personal information. |
| Proprietary Information | Organization-specific identifiers and confidential data patterns defined using custom data identifiers. |

Macie provides two approaches to sensitive data discovery.

### Automated Sensitive Data Discovery

Automatically evaluates the S3 bucket inventory and selects representative eligible objects for sensitive data analysis.

It helps organizations understand where sensitive information may reside across their S3 environment.

Automated discovery does not guarantee that every object in every bucket is scanned.

### Sensitive Data Discovery Jobs

Customers can create discovery jobs to analyze specific S3 buckets and eligible objects.

Discovery jobs can be configured as:

- One-time jobs.
- Scheduled recurring jobs.

Discovery jobs provide greater control over the scope and frequency of sensitive data analysis.

## 5. Managed Data Identifiers

Managed data identifiers are predefined detection criteria maintained by AWS.

They allow Amazon Macie to identify common types of sensitive information without requiring customers to create custom detection patterns.

### Examples

| Category | Managed Data Identifier Examples |
|----------|----------------------------------|
| Personal Identification | Passport numbers and driver's license numbers. |
| Government Identification | Social security numbers and supported national identification numbers. |
| Financial Information | Credit card numbers and bank account numbers. |
| AWS Credentials | AWS secret access keys. |
| Security Credentials | Supported private keys and authentication credentials. |

Managed data identifiers use techniques such as pattern matching, contextual analysis, and validation to identify supported sensitive data types.

## 6. Custom Data Identifiers

Custom data identifiers allow organizations to define their own criteria for detecting sensitive or proprietary information.

They are useful when sensitive information does not match an existing managed data identifier.

### Custom Data Identifier Components

| Component | Description |
|-----------|-------------|
| Regular Expression | Defines the pattern used to identify sensitive information. |
| Keywords | Optional words that must appear near a matching pattern. |
| Ignore Words | Optional words used to exclude unwanted matches. |
| Maximum Match Distance | Defines how close required keywords must be to a matching pattern. |

### Example – Employee ID Detection

Consider an organization that assigns employee IDs using the following format:

- One uppercase letter.
- One hyphen.
- Eight numerical digits.

Example employee IDs:

```text
A-12345678
B-87654321
Z-10293847
```

The following regular expression can be used to identify this pattern:

```regex
[A-Z]-[0-9]{8}
```

### Regular Expression Explanation

| Pattern | Description |
|---------|-------------|
| `[A-Z]` | Matches one uppercase letter from A to Z. |
| `-` | Matches a hyphen. |
| `[0-9]` | Matches a numerical digit from 0 to 9. |
| `{8}` | Requires eight consecutive digits. |

Optional keywords such as `Employee ID`, `Employee Number`, or `Staff ID` can help improve detection accuracy and reduce false positives.

### Common Use Cases

- Employee identification numbers.
- Student identification numbers.
- Customer account identifiers.
- Organization-specific reference numbers.
- Proprietary data patterns.
- Confidential business identifiers.

## 7. Managed vs Custom Data Identifiers

| Feature | Managed Data Identifiers | Custom Data Identifiers |
|---------|--------------------------|-------------------------|
| Created By | AWS | Customer |
| Maintenance | AWS | Customer |
| Detection Criteria | Predefined | Customer-defined |
| Regular Expression Configuration | Managed by AWS | Configured by customer |
| Typical Use Case | Common sensitive information | Organization-specific sensitive information |
| Examples | Passport numbers, credit cards, AWS secret access keys | Employee IDs, student IDs, internal account numbers |

Both identifier types can be used together to improve sensitive data discovery coverage.

## 8. Amazon Macie Findings

Amazon Macie generates findings when it identifies supported data security risks or sensitive information.

There are two primary categories of findings.

### Policy Findings

Policy findings identify potential security risks associated with S3 bucket configurations.

Examples include:

- S3 bucket becomes publicly accessible.
- S3 Block Public Access is disabled.
- S3 bucket is shared with an external AWS account.
- Default encryption configuration is disabled or changed in a way that triggers a supported finding.

### Sensitive Data Findings

Sensitive data findings identify sensitive information discovered within eligible S3 objects.

Examples include:

- AWS credentials stored in application source code.
- Personally identifiable information stored in documents.
- Financial information stored in CSV files.
- Proprietary employee identifiers stored in application data.

### Finding Comparison

| Feature | Policy Findings | Sensitive Data Findings |
|---------|-----------------|-------------------------|
| Primary Focus | S3 bucket security configuration | Sensitive information within S3 objects |
| Example | Publicly accessible S3 bucket | AWS secret access key in a file |
| Detection Method | Bucket security monitoring | Sensitive data discovery |
| Remediation | Correct security configuration | Secure, relocate, or remove sensitive information as appropriate |

## 9. Automated Notifications and Remediation

Amazon Macie integrates with Amazon EventBridge to support event-driven security response workflows.

```mermaid
flowchart LR
    A[Amazon Macie Finding] --> B[Amazon EventBridge]
    B --> C[Amazon SNS]
    B --> D[AWS Lambda]

    C --> E[Security Team Notification]
    D --> F[Remediation Workflow]
```

### Example – AWS Credentials Stored in S3

Consider a developer who accidentally stores AWS credentials within application source code uploaded to an S3 bucket.

1. Amazon Macie analyzes the eligible S3 object.
2. Macie identifies a supported AWS credential pattern.
3. Macie generates a sensitive data finding.
4. Amazon EventBridge receives the finding.
5. Amazon SNS sends a notification to the security administrator.
6. The security team investigates the exposed credentials.
7. The affected credentials are deactivated or rotated.
8. The developer removes the hardcoded credentials and uses an appropriate secure credential management solution.

### Potential Remediation Actions

- Enable S3 Block Public Access.
- Correct insecure bucket policies.
- Restrict unauthorized cross-account access.
- Quarantine sensitive objects.
- Deactivate or rotate exposed credentials.
- Notify security administrators.
- Create security incident tickets.

Automated remediation requires additional configuration and should be carefully tested before implementation in production environments.

## 10. Multi-Account Management

Amazon Macie supports centralized data security management across multiple AWS accounts.

Organizations can configure multi-account management using:

- AWS Organizations integration.
- Account membership invitations.

### AWS Organizations Integration

Organizations can designate a delegated Macie administrator account to centrally manage member accounts.

```mermaid
flowchart TD
    A[AWS Organizations] --> B[Macie Delegated Administrator]

    C[Development Account] -->|Security Findings| B
    D[Testing Account] -->|Security Findings| B
    E[Production Account] -->|Security Findings| B

    B --> F[Centralized Data Security Monitoring]
    F --> G[Security Operations Team]
```

### Membership Invitations

Macie also supports multi-account management through account invitations.

An administrator account sends membership invitations to other AWS accounts. After accepting the invitations, those accounts become associated member accounts.

### Benefits

- Centralized sensitive data discovery.
- Consistent data security monitoring.
- Improved visibility across AWS accounts.
- Simplified security administration.
- Centralized findings management.
- Improved data governance and compliance monitoring.

Amazon Macie is a regional service and must be configured in applicable AWS Regions.

## 11. Amazon Macie vs Other AWS Security Services

| AWS Service | Primary Purpose |
|-------------|-----------------|
| Amazon Macie | Discovers sensitive data and identifies S3 data security risks. |
| Amazon GuardDuty | Detects suspicious activity and potential security threats. |
| Amazon Inspector | Identifies software vulnerabilities and unintended network exposure. |
| AWS Security Hub | Provides centralized security findings and security posture visibility. |
| AWS CloudTrail | Records AWS API activity and account events. |
| AWS KMS | Creates and manages cryptographic keys. |
| AWS Secrets Manager | Securely stores, retrieves, and manages secrets. |
| AWS Firewall Manager | Centrally manages firewall security policies. |

### Example Security Requirements

| Requirement | AWS Service |
|-------------|-------------|
| Identify passport numbers stored in S3 | Amazon Macie |
| Discover credit card information stored in S3 | Amazon Macie |
| Identify AWS credentials stored in S3 objects | Amazon Macie |
| Detect publicly accessible S3 buckets | Amazon Macie |
| Detect suspicious S3 object access or data exfiltration | Amazon GuardDuty S3 Protection |
| Identify malware in newly uploaded S3 objects | GuardDuty Malware Protection for S3 |
| Identify vulnerable software packages | Amazon Inspector |
| Centrally review security findings | AWS Security Hub |
| Securely store database credentials | AWS Secrets Manager |
| Manage encryption keys | AWS KMS |

## 12. Amazon Macie Pricing Considerations

Amazon Macie pricing depends on the capabilities used and the amount of data analyzed.

Pricing factors include:

- Number of S3 buckets evaluated for security and access controls.
- Number of S3 objects monitored for automated sensitive data discovery.
- Volume of data analyzed for sensitive data discovery.

Amazon Macie offers a 30-day free trial for eligible bucket monitoring and automated sensitive data discovery usage.

Sensitive data discovery jobs have separate pricing considerations.

Review the applicable free trial conditions and estimated costs before enabling discovery capabilities.

## Key Points for the AWS Certification Exam

- Amazon Macie is a managed data security and sensitive data discovery service.
- Macie primarily focuses on data stored in Amazon S3.
- It uses machine learning and pattern matching to identify sensitive information.
- Macie maintains an inventory of S3 general purpose buckets.
- It monitors S3 bucket security and access control configurations.
- Managed data identifiers detect common sensitive information such as PII, financial information, and credentials.
- Custom data identifiers use regular expressions and optional contextual criteria to identify organization-specific sensitive information.
- Policy findings identify S3 bucket security risks.
- Sensitive data findings identify sensitive information within S3 objects.
- Macie supports automated sensitive data discovery and sensitive data discovery jobs.
- Macie integrates with EventBridge, Lambda, and SNS for notifications and remediation workflows.
- Multi-account management is supported through AWS Organizations and membership invitations.
- Amazon Macie discovers sensitive data, whereas Amazon GuardDuty detects threats and Amazon Inspector identifies vulnerabilities.

## Best Practices

- Enable Macie in applicable AWS accounts and Regions.
- Use managed data identifiers to discover common sensitive information.
- Create custom data identifiers for organization-specific sensitive data.
- Test custom regular expressions before running large discovery jobs.
- Configure EventBridge rules for important security findings.
- Investigate publicly accessible buckets and sensitive data findings promptly.
- Use S3 Block Public Access where public access is not required.
- Apply appropriate encryption and least-privilege access controls.
- Avoid storing hardcoded credentials in application source code.
- Use IAM roles and temporary credentials for AWS workloads.
- Use AWS Secrets Manager for appropriate application secrets.
- Configure centralized administration in multi-account environments.
- Monitor sensitive data discovery usage and associated costs.

## References

- [Amazon Macie](https://aws.amazon.com/macie/)
- [Amazon Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)
- [Amazon Macie Managed Data Identifiers](https://docs.aws.amazon.com/macie/latest/user/managed-data-identifiers.html)
- [Amazon Macie Custom Data Identifiers](https://docs.aws.amazon.com/macie/latest/user/custom-data-identifiers.html)
- [Amazon Macie Findings](https://docs.aws.amazon.com/macie/latest/user/findings.html)
- [Amazon Macie Pricing](https://aws.amazon.com/macie/pricing/)
- [AWS Organizations](https://aws.amazon.com/organizations/)
