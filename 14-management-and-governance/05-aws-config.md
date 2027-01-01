# AWS Config

## 1. What is AWS Config?

AWS Config is a managed service that enables organizations to assess, audit, monitor, and evaluate the configurations of supported AWS resources.

AWS Config provides visibility into:

- Current resource configurations.
- Historical resource configurations.
- Relationships between AWS resources.
- Resource configuration changes over time.
- Compliance with organizational policies.
- Compliance with AWS recommended best practices.
- Previously recorded configurations of deleted resources.

AWS Config helps organizations maintain consistent resource configurations and identify resources that do not comply with defined security and governance requirements.

## 2. Why Do We Need AWS Config?

Consider an organization managing hundreds of AWS resources across multiple environments.

The security and operations teams need to ensure that:

- S3 buckets are not unintentionally publicly accessible.
- S3 bucket versioning is enabled.
- EBS volumes are encrypted.
- Security groups do not allow unrestricted SSH access.
- RDS database instances are not publicly accessible.
- Resources comply with organizational security policies.

Manually evaluating every resource can be time-consuming and difficult to scale.

AWS Config helps automate resource configuration recording, compliance evaluation, and remediation.

## 3. Key Features of AWS Config

| Feature | Description |
|---------|-------------|
| Configuration Recording | Records configurations of supported AWS resources. |
| Configuration History | Tracks resource configuration changes over time. |
| Configuration Snapshots | Provides a point-in-time view of recorded resource configurations. |
| Resource Relationships | Identifies relationships between supported AWS resources. |
| Compliance Evaluation | Evaluates resource configurations against defined rules. |
| Managed Rules | Provides predefined rules maintained by AWS. |
| Custom Rules | Supports organization-specific compliance requirements. |
| Remediation | Integrates with Systems Manager Automation to remediate noncompliant resources. |
| Conformance Packs | Deploys collections of compliance rules and remediation actions. |
| Multi-Account Governance | Supports centralized configuration and compliance visibility across accounts and Regions. |

## 4. AWS Config Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> B[AWS Config Recorder]

    B --> C[Configuration Items]
    C --> D[Configuration History]
    C --> E[AWS Config Rules]

    D --> F[Amazon S3]

    E --> G{Compliance Evaluation}

    G -->|Compliant| H[Compliant Resource]
    G -->|Noncompliant| I[Noncompliant Resource]

    I --> J[Amazon SNS Notifications]
    I --> K[SSM Automation Remediation]

    K --> L[Updated Resource Configuration]
    L --> B
```

### How AWS Config Works

1. Enable AWS Config and configure resource recording.
2. AWS Config records configurations of supported resources.
3. Configuration changes are captured as configuration items.
4. AWS Config evaluates resources against configured rules.
5. Resources are identified as compliant or noncompliant.
6. Administrators can receive notifications about compliance changes.
7. Noncompliant resources can be remediated manually or automatically.
8. AWS Config reevaluates the updated resource configuration.

AWS Config primarily provides detective governance capabilities. It does not prevent noncompliant resources from being created.

## 5. AWS Config Components

### Configuration Recorder

The configuration recorder determines which supported resource types AWS Config records and how frequently their configurations are recorded.

AWS Config supports recording frequencies such as:

- Continuous recording.
- Daily recording.

Recording options depend on the resource type and applicable service requirements.

### Configuration Item

A configuration item represents a point-in-time view of a supported AWS resource.

It can contain information such as:

- Resource ID.
- Resource type.
- Resource ARN.
- AWS account ID.
- AWS Region.
- Resource configuration.
- Resource relationships.
- Resource tags.
- Configuration capture time.
- Configuration item status.

### Configuration History

Configuration history represents the recorded configuration changes of an individual resource over time.

It enables administrators to investigate how a resource was configured before and after a particular change.

### Configuration Snapshot

A configuration snapshot is a collection of configuration items representing the recorded resources at a particular point in time.

### Delivery Channel

A delivery channel defines where AWS Config delivers configuration information.

Supported destinations include:

- Amazon S3 for configuration history and snapshots.
- Amazon SNS for supported configuration notifications.

AWS Config requires appropriate IAM permissions to record resources and deliver configuration information.

## 6. Resource Configuration History

AWS Config maintains historical configuration information for recorded resources.

### Example – Security Group Configuration Changes

| Time | Configuration Change |
|------|----------------------|
| 09:00 | Security group created. |
| 10:00 | HTTP port 80 allowed. |
| 11:00 | HTTPS port 443 allowed. |
| 12:00 | SSH port 22 opened to all IPv4 addresses. |
| 13:00 | Unrestricted SSH access removed. |
| 14:00 | Security group deleted. |

AWS Config allows administrators to review the recorded configuration changes and investigate how the resource configuration evolved.

```mermaid
flowchart LR
    A[Resource Created] --> B[Configuration Version 1]
    B --> C[Configuration Version 2]
    C --> D[Configuration Version 3]
    D --> E[Resource Deleted]
    E --> F[Retained Configuration History]
```

Historical configuration information can remain available after a resource has been deleted, subject to the configured retention period.

AWS Config cannot reconstruct configuration changes that occurred before recording was enabled.

## 7. Resource Relationships

AWS Config records relationships between supported AWS resources.

For example, an EC2 instance can have relationships with:

- Amazon VPC.
- Subnet.
- Security groups.
- Elastic Network Interfaces.
- EBS volumes.

```mermaid
flowchart TD
    A[Amazon VPC] --> B[Subnet]
    B --> C[EC2 Instance]

    D[Security Group] --> C
    E[Elastic Network Interface] --> C
    F[EBS Volume] --> C
```

Resource relationships help administrators understand infrastructure dependencies and investigate the potential impact of configuration changes.

## 8. AWS Config Rules

AWS Config rules evaluate resource configurations against defined compliance requirements.

Rules can be used to determine whether AWS resources comply with:

- AWS recommended best practices.
- Organizational security standards.
- Internal governance policies.
- Regulatory compliance requirements.
- Application-specific configuration requirements.

AWS Config supports two primary rule types.

| Rule Type | Description |
|-----------|-------------|
| AWS Managed Rules | Predefined compliance rules developed and maintained by AWS. |
| Custom Rules | Rules created by customers to evaluate organization-specific requirements. |

## 9. AWS Config Managed Rules

AWS Config provides predefined managed rules for common security, operational, and compliance requirements.

Administrators can enable these rules without developing their own evaluation logic.

### Examples of Managed Rules

| Managed Rule Identifier | Purpose |
|-------------------------|---------|
| `S3_BUCKET_PUBLIC_READ_PROHIBITED` | Evaluates whether S3 buckets allow public read access. |
| `S3_BUCKET_PUBLIC_WRITE_PROHIBITED` | Evaluates whether S3 buckets allow public write access. |
| `S3_BUCKET_VERSIONING_ENABLED` | Checks whether S3 bucket versioning is enabled. |
| `S3_BUCKET_SSL_REQUESTS_ONLY` | Checks whether S3 bucket policies require secure transport. |
| `ENCRYPTED_VOLUMES` | Checks whether attached EBS volumes are encrypted. |
| `INCOMING_SSH_DISABLED` | Checks whether security groups allow unrestricted incoming SSH traffic. |
| `RDS_INSTANCE_PUBLIC_ACCESS_CHECK` | Checks whether RDS database instances are publicly accessible. |
| `CLOUD_TRAIL_ENABLED` | Checks whether CloudTrail is enabled. |

Managed rules can support configurable parameters depending on the rule.

### Example – S3 Bucket Public Access Evaluation

Consider two S3 buckets with different configurations.

| Resource | Public Read Access | Compliance Status |
|----------|--------------------|-------------------|
| Bucket A | Allowed | NON_COMPLIANT |
| Bucket B | Prohibited | COMPLIANT |

The AWS Config managed rule `S3_BUCKET_PUBLIC_READ_PROHIBITED` evaluates the buckets.

```mermaid
flowchart TD
    A[AWS Config Managed Rule] --> B[S3 Bucket A]
    A --> C[S3 Bucket B]

    B --> D[Public Read Access Allowed]
    C --> E[Public Read Access Prohibited]

    D --> F[NON_COMPLIANT]
    E --> G[COMPLIANT]

    F --> H[Notify Administrator]
```

The security team can investigate the noncompliant bucket and determine whether remediation is required.

A noncompliant resource does not necessarily indicate a security incident. It indicates that the resource does not satisfy the configured rule.

Some configurations may represent approved business exceptions.

## 10. AWS Config Custom Rules

Custom rules enable organizations to evaluate resource configurations against requirements that are not adequately addressed by existing AWS managed rules.

AWS Config supports two approaches for creating custom rules.

| Custom Rule Type | Description |
|------------------|-------------|
| Custom Lambda Rules | Use AWS Lambda functions to implement custom evaluation logic. |
| Custom Policy Rules | Use AWS CloudFormation Guard policy language to define compliance requirements. |

### Example – Corporate Tagging Policy

Assume an organization requires every production EC2 instance to contain the following tags:

| Tag | Required Value |
|-----|----------------|
| Environment | Production |
| Owner | Application team name |
| CostCenter | Approved corporate cost center |
| Application | Application name |

A custom rule could evaluate whether production EC2 instances contain these tags and whether their values satisfy the organization's approved naming and cost allocation policies.

```mermaid
flowchart TD
    A[EC2 Resource Configuration] --> B[AWS Config Custom Rule]
    B --> C[Custom Evaluation Logic]

    C --> D{Corporate Policy Satisfied?}

    D -->|Yes| E[COMPLIANT]
    D -->|No| F[NON_COMPLIANT]

    F --> G[Notify Resource Owner]
```

### When to Use Custom Rules

- Organization-specific tagging requirements.
- Custom resource naming conventions.
- Approved instance type restrictions.
- Application-specific security requirements.
- Complex compliance conditions.
- Corporate policies not covered by existing managed rules.

Use an AWS managed rule whenever it satisfies the requirement before developing a custom rule.

## 11. AWS Config Rule Evaluation Triggers

AWS Config rules can evaluate resources using different trigger mechanisms.

| Evaluation Trigger | Description |
|--------------------|-------------|
| Configuration Change | Evaluates a resource when a relevant configuration change is recorded. |
| Periodic | Evaluates resources according to a configured schedule. |
| Hybrid | Supports both configuration change and periodic evaluations. |

The supported evaluation triggers depend on the rule.

### Configuration Change Example

An administrator modifies a security group to allow unrestricted SSH access.

AWS Config records the configuration change and evaluates the security group against the applicable rule.

If the configuration violates the rule, the resource is marked as noncompliant.

### Periodic Evaluation Example

An organization configures a supported rule to evaluate resources every 24 hours.

AWS Config performs the evaluation according to the configured schedule.

### Supported Periodic Frequencies

For applicable rules, periodic evaluation frequencies include:

- Every 1 hour.
- Every 3 hours.
- Every 6 hours.
- Every 12 hours.
- Every 24 hours.

Configuration recording frequency and rule evaluation frequency are separate concepts.

## 12. AWS Config Compliance Status

AWS Config provides compliance information for evaluated resources.

| Compliance Status | Description |
|-------------------|-------------|
| COMPLIANT | The resource satisfies the configured rule. |
| NON_COMPLIANT | The resource does not satisfy the configured rule. |
| NOT_APPLICABLE | The rule does not apply to the resource. |
| INSUFFICIENT_DATA | Sufficient evaluation information is not available to determine compliance. |

### Example – S3 Bucket Versioning

Assume an organization requires all applicable S3 buckets to have versioning enabled.

| Resource | Versioning Status | Compliance Status |
|----------|-------------------|-------------------|
| Bucket A | Enabled | COMPLIANT |
| Bucket B | Disabled | NON_COMPLIANT |
| Bucket C | Enabled | COMPLIANT |
| Bucket D | Suspended | NON_COMPLIANT |

The AWS Config console provides visibility into resources that require investigation or remediation.

AWS provides an existing managed rule named `S3_BUCKET_VERSIONING_ENABLED` for this requirement.

## 13. AWS Config Remediation

AWS Config integrates with AWS Systems Manager Automation to remediate noncompliant resource configurations.

Remediation enables organizations to modify resource configurations to satisfy defined compliance requirements.

### Remediation Types

| Remediation Type | Description |
|------------------|-------------|
| Manual Remediation | An authorized administrator initiates the configured remediation action. |
| Automatic Remediation | AWS Config automatically initiates the configured remediation action for eligible noncompliant resources. |

### Systems Manager Automation Runbooks

Remediation actions use AWS Systems Manager Automation runbooks, also known as Automation documents.

These runbooks define the steps required to perform a remediation operation.

Organizations can use:

- AWS-provided Automation runbooks.
- Customer-created Automation runbooks.

Appropriate IAM permissions are required to execute remediation actions.

## 14. Example – Automatically Enabling S3 Bucket Versioning

Consider an organization with a corporate policy requiring S3 bucket versioning.

S3 Versioning helps protect against accidental object deletion and overwriting by retaining multiple versions of objects.

### Configuration Requirements

| Component | Configuration |
|-----------|---------------|
| AWS Resource | Amazon S3 bucket |
| AWS Config Rule | S3_BUCKET_VERSIONING_ENABLED |
| Compliance Requirement | Bucket versioning must be enabled |
| Remediation Service | AWS Systems Manager Automation |
| Automation Runbook | AWS-ConfigureS3BucketVersioning |
| Remediation Type | Automatic |
| Desired Versioning Status | Enabled |

### Remediation Architecture

```mermaid
flowchart TD
    A[S3 Bucket] --> B[AWS Config Recorder]
    B --> C[S3_BUCKET_VERSIONING_ENABLED]

    C --> D{Versioning Enabled?}

    D -->|Yes| E[COMPLIANT]
    D -->|No| F[NON_COMPLIANT]

    F --> G[Automatic Remediation]
    G --> H[SSM Automation Runbook]
    H --> I[Enable S3 Bucket Versioning]

    I --> J[Updated Bucket Configuration]
    J --> B
```

### Remediation Workflow

1. AWS Config records the S3 bucket configuration.
2. The managed rule evaluates whether versioning is enabled.
3. The bucket is marked as noncompliant if versioning is disabled or suspended.
4. AWS Config initiates the configured remediation action.
5. Systems Manager Automation executes the runbook.
6. The runbook enables S3 bucket versioning.
7. AWS Config records the updated configuration.
8. The resource is reevaluated.
9. The bucket is marked as compliant after successful evaluation.

### Remediation Considerations

- Remediation actions require appropriate IAM permissions.
- Automatic remediation must be explicitly configured.
- AWS Config supports remediation retry settings and remediation exceptions.
- Remediation can fail if permissions or resource configurations are incorrect.
- Automatic remediation may operate on previously recorded compliance information.
- Runbooks should validate the current resource state before making changes.
- Approved business exceptions should be considered before enabling automatic remediation.

S3 Versioning also increases potential storage costs because multiple object versions can be retained. Appropriate lifecycle policies should be considered.

## 15. AWS Config Notifications

AWS Config can notify administrators about supported configuration and compliance changes.

Notifications can be integrated with Amazon SNS or Amazon EventBridge.

### Example – Noncompliant S3 Bucket Notification

```mermaid
flowchart LR
    A[AWS Config Rule] --> B[Compliance Change]
    B --> C[Amazon EventBridge]
    C --> D[Amazon SNS]
    D --> E[Security Administrator]
```

### Common Notification Use Cases

- S3 bucket becomes publicly accessible.
- Security group allows unrestricted SSH access.
- Required resource encryption is disabled.
- A resource violates corporate tagging policies.
- A resource becomes noncompliant.
- A previously noncompliant resource becomes compliant.

Notifications help security and operations teams investigate and respond to configuration changes.

## 16. AWS Config Conformance Packs

A conformance pack is a collection of AWS Config rules and optional remediation actions that can be deployed as a single governance entity.

Conformance packs help organizations standardize compliance requirements across AWS environments.

### Conformance Pack Features

- Contains AWS managed rules.
- Supports custom rules.
- Supports remediation actions.
- Defined using YAML templates.
- Can be deployed within an AWS account and Region.
- Supports organization-wide deployment through AWS Organizations.
- Supports reusable governance configurations.

### Example – Enterprise Security Conformance Pack

An organization may define a conformance pack containing the following requirements:

| Resource | Compliance Requirement |
|----------|------------------------|
| Amazon S3 | Public read access prohibited. |
| Amazon S3 | Public write access prohibited. |
| Amazon S3 | Versioning enabled. |
| Amazon EBS | Attached volumes encrypted. |
| Security Groups | Unrestricted SSH access prohibited. |
| Amazon RDS | Public accessibility prohibited. |
| AWS CloudTrail | CloudTrail enabled. |

### Example Conformance Pack Template

The following illustrative YAML template contains three AWS Config managed rules.

```yaml
Resources:

  S3BucketVersioningEnabled:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: s3-bucket-versioning-enabled
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_VERSIONING_ENABLED

  S3BucketPublicReadProhibited:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: s3-bucket-public-read-prohibited
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_PUBLIC_READ_PROHIBITED

  EncryptedVolumes:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: encrypted-volumes
      Source:
        Owner: AWS
        SourceIdentifier: ENCRYPTED_VOLUMES
```

Conformance pack templates can also include remediation configurations using the `AWS::Config::RemediationConfiguration` resource type.

### Organization-Wide Conformance Pack Deployment

```mermaid
flowchart TD
    A[Central Governance Team] --> B[Conformance Pack YAML]

    B --> C[AWS Organizations]

    C --> D[Development Account]
    C --> E[Testing Account]
    C --> F[Production Account]

    D --> G[AWS Config Rules]
    E --> H[AWS Config Rules]
    F --> I[AWS Config Rules]

    G --> J[Compliance Evaluation]
    H --> J
    I --> J
```

This approach helps organizations deploy consistent compliance requirements across multiple AWS accounts.

Conformance packs can also be stored as supported Systems Manager documents and deployed by referencing the document name.

## 17. AWS Config Aggregators

An AWS Config aggregator collects configuration and compliance information from multiple AWS accounts and Regions into a centralized view.

### Aggregator Architecture

```mermaid
flowchart TD
    A[Development Account] --> D[AWS Config Aggregator]
    B[Testing Account] --> D
    C[Production Account] --> D

    D --> E[Central Configuration View]
    D --> F[Central Compliance Dashboard]

    E --> G[Governance Team]
    F --> G
```

### Benefits

- Centralized multi-account compliance visibility.
- Multi-Region resource inventory.
- Simplified compliance reporting.
- Centralized governance investigations.
- Identification of noncompliant resources across environments.

An aggregator provides a read-only aggregated view of configuration and compliance information.

It does not automatically enable AWS Config recording, deploy rules, or remediate resources in source accounts.

### Conformance Packs vs Aggregators

| Feature | Conformance Packs | Aggregators |
|---------|-------------------|-------------|
| Primary Purpose | Standardize compliance requirements | Centralize compliance visibility |
| Deploys Config Rules | Yes | No |
| Supports Remediation Configuration | Yes | No |
| Multi-Account Support | Yes | Yes |
| Multi-Region Visibility | Through deployments across Regions | Yes |
| Typical Use Case | Enforce consistent governance requirements | Review organization-wide compliance information |

## 18. AWS Config vs CloudTrail vs CloudWatch

These services provide complementary governance, auditing, and monitoring capabilities.

| Feature | AWS Config | AWS CloudTrail | Amazon CloudWatch |
|---------|------------|----------------|-------------------|
| Primary Purpose | Configuration and compliance monitoring | Account activity auditing | Operational monitoring |
| Main Question | How is the resource configured? | Who performed the action? | How is the resource performing? |
| Data Collected | Resource configurations and relationships | Supported API calls and account events | Metrics and logs |
| Historical Information | Resource configuration history | Account activity history | Historical metrics and logs |
| Compliance Evaluation | Yes | Not its primary purpose | Not its primary purpose |
| Automated Response | SSM Automation remediation | Through configured integrations | Alarm actions and integrations |

### Example – Security Group Configuration Change

An administrator modifies a security group to allow unrestricted SSH access.

| Service | Information Provided |
|---------|----------------------|
| AWS CloudTrail | Identifies who modified the security group and when the API operation occurred. |
| AWS Config | Records the configuration change and evaluates it against the configured compliance rule. |
| Amazon CloudWatch | Provides relevant operational metrics, logs, and configured alarms. |
| Amazon EventBridge | Routes matching events to configured notification or remediation workflows. |
| Systems Manager Automation | Executes a configured remediation runbook. |

## 19. Detective vs Preventive Governance Controls

AWS Config primarily identifies configuration changes and noncompliant resources.

It does not inherently prevent users from creating noncompliant resources.

| Control Type | Purpose | Example |
|--------------|---------|---------|
| Preventive | Prevent unauthorized or prohibited operations. | IAM policies, Service Control Policies |
| Detective | Identify existing violations or configuration changes. | AWS Config rules |
| Corrective | Remediate identified violations. | Systems Manager Automation |

### Example

An organization wants to prevent unauthorized changes to S3 bucket security settings.

- IAM policies or Service Control Policies can restrict applicable API operations.
- AWS Config can identify noncompliant bucket configurations.
- CloudTrail can identify the requesting identity and API activity.
- Systems Manager Automation can remediate the configuration.

Combining these controls provides a defense-in-depth governance strategy.

## 20. Pricing Considerations

AWS Config pricing depends on the recording and compliance evaluation capabilities configured.

Potential cost factors include:

- Configuration items recorded.
- AWS Config rule evaluations.
- Conformance pack rule evaluations.
- Amazon S3 storage and requests.
- Amazon SNS notifications.
- Systems Manager Automation usage.
- AWS Lambda execution for custom rules.

Continuously recording frequently changing resources can increase the number of configuration items and associated costs.

Organizations should configure recording scope and evaluation frequency according to security, operational, and compliance requirements.

## Key Points for the AWS Certification Exam

- AWS Config provides resource configuration recording, auditing, and compliance evaluation.
- AWS Config records configurations of supported AWS resources.
- Configuration items represent point-in-time resource configurations.
- Configuration history tracks resource configuration changes over time.
- Configuration snapshots provide a point-in-time view of recorded resources.
- AWS Config records relationships between supported resources.
- AWS Config supports AWS managed rules and custom rules.
- Custom rules can use AWS Lambda or CloudFormation Guard.
- Rules can support configuration change, periodic, or hybrid evaluation triggers.
- AWS Config identifies compliant and noncompliant resources.
- AWS Config does not automatically prevent noncompliant resource creation.
- AWS Config integrates with Systems Manager Automation for remediation.
- Remediation can be manual or automatic.
- Conformance packs contain collections of rules and optional remediation actions.
- Conformance packs are defined using YAML.
- Organization conformance packs support centralized governance deployment.
- AWS Config aggregators provide centralized multi-account and multi-Region visibility.
- AWS Config records resource configurations, whereas CloudTrail records account activity.
- AWS Config is a Regional service.

## Best Practices

- Enable AWS Config in applicable AWS accounts and Regions.
- Record resource types according to organizational governance requirements.
- Use AWS managed rules whenever they satisfy compliance requirements.
- Create custom rules for organization-specific policies.
- Use conformance packs to standardize compliance requirements.
- Use aggregators for centralized compliance visibility.
- Protect configuration history and snapshots stored in Amazon S3.
- Apply least-privilege IAM permissions.
- Configure notifications for important compliance violations.
- Test remediation runbooks before enabling automatic remediation.
- Consider approved business exceptions.
- Validate current resource configurations before performing remediation.
- Integrate AWS Config with CloudTrail for comprehensive change investigations.
- Combine preventive, detective, and corrective governance controls.
- Monitor AWS Config recording and evaluation costs.

## References

- [AWS Config](https://aws.amazon.com/config/)
- [AWS Config Developer Guide](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS Config Concepts](https://docs.aws.amazon.com/config/latest/developerguide/config-concepts.html)
- [AWS Config Managed Rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)
- [AWS Config Custom Rules](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_develop-rules.html)
- [AWS Config Remediation](https://docs.aws.amazon.com/config/latest/developerguide/remediation.html)
- [AWS Config Conformance Packs](https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html)
- [AWS Config Multi-Account Multi-Region Data Aggregation](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)
- [AWS Systems Manager Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html)
- [AWS Config Pricing](https://aws.amazon.com/config/pricing/)
