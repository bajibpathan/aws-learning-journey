# Amazon GuardDuty

## What is Amazon GuardDuty?

Amazon GuardDuty is a managed threat detection service that continuously monitors and analyzes AWS data sources to identify suspicious activity, malicious behavior, and potential security threats within AWS accounts and workloads.

GuardDuty uses machine learning, anomaly detection, and threat intelligence to identify potential security risks.

It helps organizations detect threats without having to build and maintain their own threat detection infrastructure.

## 1. Key Features

| Feature | Description |
|---------|-------------|
| Continuous Monitoring | Continuously analyzes supported AWS data sources. |
| Threat Detection | Identifies suspicious activity and potentially compromised resources. |
| Machine Learning | Detects abnormal behavior and activity patterns. |
| Threat Intelligence | Uses known malicious IP addresses, domains, and other threat indicators. |
| Malware Detection | Detects malware through supported malware protection capabilities. |
| Automated Response | Integrates with EventBridge and Lambda to enable automated remediation. |
| Security Notifications | Integrates with services such as Amazon SNS to notify security teams. |
| Multi-Account Management | Supports centralized threat detection across AWS accounts. |
| Managed Service | Does not require customers to maintain threat detection infrastructure. |

## 2. Amazon GuardDuty Data Sources

GuardDuty analyzes multiple AWS data sources to identify potential security threats.

### Foundational Data Sources

| Data Source | Purpose |
|-------------|---------|
| AWS CloudTrail Management Events | Detects suspicious AWS API calls and unauthorized account activity. |
| VPC Flow Logs | Analyzes network traffic metadata to identify suspicious network communication. |
| DNS Logs | Identifies communication with potentially malicious domains through the AWS DNS resolver. |

GuardDuty obtains independent streams of these foundational data sources.

Customers do not need to manually enable VPC Flow Logs or configure CloudTrail trails for GuardDuty to analyze its foundational data sources.

### Additional Protection Plans

GuardDuty provides additional protection capabilities for supported AWS workloads.

| Protection Plan | Purpose |
|-----------------|---------|
| S3 Protection | Analyzes S3 data events to identify suspicious object-level activity. |
| EKS Protection | Analyzes Kubernetes audit logs to detect suspicious activity. |
| Runtime Monitoring | Detects suspicious operating system and runtime activity in supported workloads. |
| Malware Protection for EC2 | Scans supported EBS volumes for malware. |
| Malware Protection for S3 | Scans supported newly uploaded S3 objects for malware. |
| RDS Protection | Detects suspicious database login activity for supported databases. |
| Lambda Protection | Detects suspicious network activity associated with supported Lambda functions. |

Additional protection plans may require separate configuration and incur additional charges.

## 3. Amazon GuardDuty Architecture

```mermaid
flowchart TD
    A[CloudTrail Management Events] --> G[Amazon GuardDuty]
    B[VPC Flow Logs] --> G
    C[DNS Logs] --> G
    D[S3 Data Events] --> G
    E[Additional Protection Plans] --> G

    T[Threat Intelligence Feeds] --> G
    M[Machine Learning and Anomaly Detection] --> G

    G --> F[Security Findings]
    F --> EB[Amazon EventBridge]
    EB --> L[AWS Lambda]
    EB --> S[Amazon SNS]

    L --> R[Automated Remediation]
    S --> N[Security Team Notifications]
```

### How GuardDuty Works

1. GuardDuty collects information from supported AWS data sources.
2. It analyzes activity using threat intelligence, machine learning, and anomaly detection.
3. It identifies suspicious or potentially malicious behavior.
4. GuardDuty generates security findings.
5. Findings are published to Amazon EventBridge.
6. EventBridge rules can trigger notifications or automated remediation workflows.

GuardDuty detects threats and generates findings. It does not automatically block malicious activity or remediate resources by default.

## 4. Threat Detection Mechanisms

GuardDuty combines multiple detection techniques to identify potential security threats.

### Threat Intelligence

GuardDuty uses threat intelligence from AWS and supported external sources.

Threat indicators may include:

- Known malicious IP addresses.
- Malicious domains.
- Malware file hashes.
- Known command-and-control infrastructure.
- Previously identified malicious activity patterns.

### Machine Learning

Machine learning helps identify abnormal activity that may not match previously known threat signatures.

Examples include:

- Unusual AWS API activity.
- Unexpected geographical access patterns.
- Abnormal network communication.
- Suspicious credential usage.
- Unusual resource access patterns.

### Anomaly Detection

GuardDuty identifies activity that deviates from expected behavioral patterns.

For example, an IAM role that normally performs a limited set of AWS API operations suddenly starts performing unusual operations across multiple AWS services.

GuardDuty may identify this behavior as a potential security threat.

## 5. Types of Security Threats Detected

| Threat | Description |
|--------|-------------|
| Compromised Credentials | Identifies suspicious use of AWS credentials. |
| Credential Exfiltration | Detects potentially stolen credentials being used from unexpected locations. |
| Cryptocurrency Mining | Identifies activity associated with unauthorized cryptocurrency mining. |
| Data Exfiltration | Detects suspicious activity associated with unauthorized data transfers. |
| Data Destruction | Identifies potentially malicious deletion of data. |
| Malware | Detects malicious files through supported malware protection capabilities. |
| Command-and-Control Activity | Identifies communication with known malicious infrastructure. |
| Unauthorized API Activity | Detects suspicious AWS API operations. |
| Runtime Threats | Detects suspicious processes, file activity, and network connections in supported workloads. |
| Suspicious Database Access | Detects unusual database login activity through supported RDS Protection capabilities. |

The types of threats detected depend on the enabled protection plans and supported resources.

## 6. Amazon GuardDuty S3 Protection

GuardDuty S3 Protection analyzes CloudTrail S3 data events to identify suspicious activity involving Amazon S3 objects.

Unlike CloudTrail management events, S3 data events provide visibility into object-level API operations.

### Example Object-Level Operations

- GetObject.
- PutObject.
- DeleteObject.
- CopyObject.

GuardDuty analyzes supported S3 activity to identify potential threats such as:

- Unauthorized access to sensitive data.
- Suspicious object downloads.
- Potential data exfiltration.
- Malicious object deletion.
- Unusual access patterns.

When S3 Protection is enabled, GuardDuty monitors supported S3 data events across buckets in the account and Region.

### S3 Protection vs Malware Protection for S3

| Feature | S3 Protection | Malware Protection for S3 |
|---------|---------------|---------------------------|
| Primary Purpose | Detect suspicious S3 activity | Detect malware in uploaded objects |
| Data Analyzed | S3 object-level API activity | Supported S3 object contents |
| Example Threat | Potential data exfiltration | Malicious uploaded file |
| Detection Method | Behavioral analysis and threat intelligence | Malware scanning |

These capabilities complement each other but address different security requirements.

## 7. GuardDuty Findings

A finding is a security notification generated when GuardDuty detects potentially suspicious or malicious activity.

A finding contains information that helps security teams investigate the detected threat.

### Finding Information

| Attribute | Description |
|-----------|-------------|
| Finding Type | Classification of the detected security threat. |
| Severity | Indicates the seriousness of the finding. |
| Resource | Identifies the affected AWS resource. |
| Account ID | Identifies the affected AWS account. |
| Region | Identifies the AWS Region associated with the finding. |
| Threat Details | Provides information about the detected activity. |
| First Seen | Indicates when the suspicious activity was first observed. |
| Last Seen | Indicates when the suspicious activity was most recently observed. |

### Finding Severity

| Severity | Score | Description |
|----------|-------|-------------|
| Low | 1.0–3.9 | Suspicious activity with relatively low immediate risk. |
| Medium | 4.0–6.9 | Potential security threat requiring investigation. |
| High | 7.0–8.9 | Significant security threat requiring prompt attention. |
| Critical | 9.0–10.0 | Severe security threat requiring immediate attention. |

Security teams should prioritize findings based on severity, affected resources, business impact, and investigation results.

A GuardDuty finding indicates a potential security issue and should be investigated before concluding that a resource has been compromised.

## 8. Automated Remediation Using EventBridge and Lambda

GuardDuty integrates with Amazon EventBridge to support event-driven security response workflows.

```mermaid
flowchart LR
    A[GuardDuty Finding] --> B[Amazon EventBridge]
    B --> C[AWS Lambda]
    B --> D[Amazon SNS]

    C --> E[Security Remediation]
    D --> F[Security Administrator]
```

### Example – Suspicious EC2 Activity

Consider an EC2 instance exhibiting suspicious network communication.

1. GuardDuty detects the suspicious activity.
2. GuardDuty generates a security finding.
3. Amazon EventBridge receives the finding.
4. An EventBridge rule matches the finding type or severity.
5. AWS Lambda executes a predefined remediation workflow.
6. Amazon SNS sends a notification to the security team.

### Potential Remediation Actions

- Isolate a potentially compromised EC2 instance.
- Restrict suspicious network communication.
- Disable potentially compromised IAM access keys.
- Initiate an incident investigation.
- Notify security administrators.
- Create an incident management ticket.

Automated remediation must be carefully designed and tested to avoid disrupting legitimate production workloads.

## 9. Multi-Account GuardDuty Management

Amazon GuardDuty integrates with AWS Organizations to centrally manage threat detection across multiple AWS accounts.

An organization can designate a delegated GuardDuty administrator account to manage member accounts.

```mermaid
flowchart TD
    A[AWS Organizations] --> B[GuardDuty Delegated Administrator]

    C[Development Account] -->|Findings| B
    D[Testing Account] -->|Findings| B
    E[Production Account] -->|Findings| B

    B --> F[Centralized Security Monitoring]
    F --> G[Security Operations Team]
```

### Benefits

- Centralized security findings.
- Consistent threat detection configuration.
- Simplified security administration.
- Automatic enablement for organization accounts when configured.
- Improved visibility across multiple AWS accounts.

GuardDuty is a regional service and should be enabled in applicable AWS Regions to provide comprehensive threat detection coverage.

## 10. Amazon GuardDuty Pricing and Free Trial

Amazon GuardDuty provides a 30-day free trial for eligible customers and protection capabilities.

After the applicable free trial ends, charges depend on the volume of data analyzed and the protection plans enabled.

Pricing factors may include:

- CloudTrail events analyzed.
- VPC Flow Log data analyzed.
- DNS log data analyzed.
- S3 data events analyzed.
- Malware scanning volume.
- Runtime monitoring coverage.
- Additional protection plans.

Some protection capabilities have separate pricing and free trial conditions.

Review the estimated usage costs and enabled protection plans before continuing beyond the free trial.

## 11. Amazon GuardDuty vs Other AWS Security Services

| AWS Service | Primary Purpose |
|-------------|-----------------|
| Amazon GuardDuty | Continuous threat detection and suspicious activity identification. |
| AWS CloudTrail | Records AWS API activity and account events. |
| AWS WAF | Protects web applications against common web exploits. |
| AWS Shield | Protects applications against DDoS attacks. |
| AWS Firewall Manager | Centrally manages firewall policies across AWS accounts. |
| Amazon Inspector | Identifies software vulnerabilities and unintended network exposure in supported workloads. |
| Amazon Macie | Discovers sensitive data stored in Amazon S3. |
| AWS Security Hub | Provides centralized security posture management and security findings visibility. |

### Example Security Requirements

| Requirement | AWS Service |
|-------------|-------------|
| Detect potentially compromised AWS credentials | Amazon GuardDuty |
| Identify suspicious cryptocurrency mining activity | Amazon GuardDuty |
| Investigate who performed an AWS API operation | AWS CloudTrail |
| Detect software package vulnerabilities | Amazon Inspector |
| Discover sensitive personal information in S3 | Amazon Macie |
| Block SQL injection attacks | AWS WAF |
| Protect against DDoS attacks | AWS Shield |
| Centrally enforce firewall policies | AWS Firewall Manager |

## Key Points for the AWS Certification Exam

- Amazon GuardDuty is a managed threat detection service.
- GuardDuty continuously analyzes supported AWS data sources.
- Foundational data sources include CloudTrail management events, VPC Flow Logs, and DNS logs.
- GuardDuty does not require customers to manually enable foundational log sources.
- S3 Protection analyzes S3 object-level data events.
- GuardDuty uses machine learning, anomaly detection, and threat intelligence.
- GuardDuty detects compromised credentials, suspicious network activity, cryptocurrency mining, and other potential threats.
- Additional protection plans provide workload-specific threat detection and malware scanning.
- GuardDuty generates security findings with severity levels.
- GuardDuty integrates with EventBridge, Lambda, and SNS for automated response and notifications.
- GuardDuty does not automatically remediate detected threats by default.
- AWS Organizations supports centralized multi-account GuardDuty management.
- GuardDuty is a regional service.
- GuardDuty offers a 30-day free trial for eligible usage.

## Best Practices

- Enable GuardDuty across applicable AWS Regions.
- Use centralized administration through AWS Organizations in multi-account environments.
- Enable additional protection plans according to workload requirements.
- Investigate high and critical severity findings promptly.
- Configure EventBridge rules for important security findings.
- Integrate security notifications with Amazon SNS.
- Implement carefully tested automated remediation workflows.
- Preserve relevant evidence during security incident investigations.
- Regularly review findings and investigate recurring threats.
- Monitor GuardDuty usage and associated costs.
- Use GuardDuty alongside other AWS security services as part of a defense-in-depth strategy.

## References

- [Amazon GuardDuty](https://aws.amazon.com/guardduty/)
- [Amazon GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [GuardDuty Foundational Data Sources](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html)
- [GuardDuty S3 Protection](https://docs.aws.amazon.com/guardduty/latest/ug/s3-protection.html)
- [GuardDuty Findings](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings.html)
- [GuardDuty Finding Severity Levels](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-severity.html)
- [GuardDuty Integration with EventBridge](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html)
- [Amazon GuardDuty Pricing](https://aws.amazon.com/guardduty/pricing/)
