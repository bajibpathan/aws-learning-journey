# AWS License Manager

## 1. What is AWS License Manager?

AWS License Manager is a service that enables organizations to centrally manage, track, and control software licenses across AWS accounts and on-premises environments.

It helps organizations comply with software licensing agreements, prevent unauthorized license consumption, and optimize software licensing costs.

AWS License Manager supports managing licenses for enterprise software products such as:

- Microsoft Windows Server.
- Microsoft SQL Server.
- SAP.
- Oracle.
- Other supported third-party enterprise software.

Organizations must ensure that their software licensing agreements permit the intended deployment on AWS.

## 2. Key Benefits

- Centrally manage software licenses.
- Track license consumption across AWS accounts and on-premises environments.
- Automate license counting and tracking.
- Support Bring Your Own License (BYOL) deployments.
- Define and enforce software licensing rules.
- Prevent new resource launches that violate configured hard license limits.
- Identify potential licensing compliance issues.
- Optimize software licensing costs.
- Reduce manual license management overhead.
- Integrate with AWS Organizations, EC2, Systems Manager, and AWS Marketplace.

## 3. License Included vs Bring Your Own License (BYOL)

Organizations can use different software licensing models when deploying workloads on AWS.

### License Included

The software licensing cost is included in the AWS resource pricing.

For example, when launching an EC2 instance using a license-included Windows Server AMI, the applicable Windows Server licensing cost is included in the instance pricing.

### Bring Your Own License (BYOL)

Organizations can use their existing eligible software licenses when deploying workloads on AWS.

For example, an enterprise with an existing Microsoft licensing agreement may be able to deploy eligible SQL Server licenses on AWS instead of purchasing additional license-included instances.

BYOL eligibility depends on the software vendor's licensing terms, product, agreement, and infrastructure requirements.

### Comparison

| Feature | License Included | Bring Your Own License |
|---------|------------------|------------------------|
| License Provider | Provided through the applicable AWS offering | Existing customer-owned license |
| License Cost | Included in applicable AWS pricing | Managed through the customer's licensing agreement |
| License Management | Simplified licensing model | Customer manages licensing compliance |
| Existing License Required | No | Yes |
| Potential Cost Savings | Depends on workload and pricing | Can leverage existing eligible licenses |
| Infrastructure Requirements | Depends on the offering | May require specific tenancy or infrastructure |
| Suitable For | Organizations without existing licenses | Enterprises with eligible licensing agreements |

AWS License Manager helps organizations manage and track BYOL deployments but does not grant software licensing rights.

## 4. Key Features of AWS License Manager

| Feature | Description |
|---------|-------------|
| Self-Managed Licenses | Define software licensing rules and consumption limits. Previously referred to as license configurations. |
| License Tracking | Monitor software license consumption across supported resources. |
| License Enforcement | Prevent supported resource launches that violate configured hard limits. |
| Centralized Dashboard | Provides visibility into license usage and compliance status. |
| Automated Discovery | Discovers supported installed software using AWS Systems Manager inventory capabilities. |
| Cross-Account Management | Centrally manages licenses across AWS Organizations accounts. |
| Managed Entitlements | Manages supported software license entitlements and grants. |
| Host Resource Groups | Simplifies Dedicated Host allocation and management for applicable licensing requirements. |
| AWS Marketplace Integration | Manages and tracks supported software license entitlements purchased through AWS Marketplace. |

## 5. Self-Managed Licenses

Self-managed licenses allow organizations to define licensing rules based on their software vendor agreements.

### Supported License Counting Types

| License Counting Type | Description |
|-----------------------|-------------|
| vCPU | Counts licenses based on virtual CPUs. |
| Core | Counts licenses based on physical CPU cores. |
| Socket | Counts licenses based on physical CPU sockets. |
| Instance | Counts licenses based on the number of instances. |

The appropriate counting type depends on the software vendor's licensing agreement.

### Example License Configuration

| Parameter | Configuration |
|-----------|---------------|
| License Name | SQL-Server-Enterprise-License |
| Software Product | Microsoft SQL Server |
| License Counting Type | Instance |
| Maximum License Count | 10 |
| License Limit | Hard Limit |
| Environment | Production |

This is a simplified example. Actual SQL Server licensing requirements may involve core-based licensing, minimum core requirements, or other vendor-specific conditions.

## 6. License Enforcement

AWS License Manager supports soft and hard license limits for self-managed licenses.

| Limit Type | Behavior |
|------------|----------|
| Soft Limit | Allows supported resource launches beyond the configured license count but reports the violation. |
| Hard Limit | Prevents supported new resource launches that would exceed the configured license count. |

### Example – Microsoft SQL Server License Enforcement

Assume an organization has configured a self-managed license with a hard limit of 10 instance-based license units.

| Parameter | Value |
|-----------|-------|
| Configured License Limit | 10 |
| Consumed License Units | 10 |
| Available License Units | 0 |
| Requested Additional Instance | 1 |
| Result | Launch blocked |

When a user attempts to launch an additional EC2 instance associated with the self-managed license, AWS License Manager prevents the supported launch operation from exceeding the configured hard limit.

```mermaid
flowchart TD
    A[Request EC2 Instance Launch] --> B[AWS License Manager]
    B --> C{Sufficient License Units?}
    C -->|Yes| D[Allow Instance Launch]
    D --> E[Track License Consumption]
    C -->|No - Hard Limit| F[Block Instance Launch]
    C -->|No - Soft Limit| G[Allow Launch and Report Violation]
    F --> H[Licensing Team Investigation]
    G --> H
```

Organizations can configure supported notification mechanisms to inform their licensing or Cloud Operations teams about licensing issues.

License enforcement requires the relevant resources to be associated with the licensing rules. It does not automatically prevent every possible software licensing violation.

## 7. Integration with Amazon EC2 Dedicated Hosts

Amazon EC2 Dedicated Hosts are physical servers with EC2 instance capacity dedicated to a customer's use.

Dedicated Hosts provide visibility into the underlying physical server characteristics, including CPU sockets and cores.

This is particularly useful for eligible software licenses that are based on physical hardware.

### Benefits

- Supports eligible socket-based and core-based software licensing.
- Provides visibility into physical host characteristics.
- Helps organizations track applicable license consumption.
- Supports existing eligible enterprise licensing agreements.
- Simplifies Dedicated Host management through host resource groups.

AWS License Manager can manage host resource groups and automate supported Dedicated Host allocation and release operations.

Not all BYOL deployments require Dedicated Hosts. Infrastructure requirements depend on the software licensing agreement.

## 8. Integration with Other AWS Services

| AWS Service | Integration Purpose |
|-------------|---------------------|
| Amazon EC2 | Track and enforce applicable software licensing rules for EC2 resources. |
| AWS Systems Manager | Discover supported installed software and collect inventory information from managed nodes. |
| AWS Organizations | Centralize license management across multiple AWS accounts. |
| AWS Marketplace | Manage supported software license entitlements and grants. |
| Amazon SNS | Deliver supported licensing notifications when configured. |
| AWS IAM | Control access to license management operations. |
| AWS CloudTrail | Audit supported License Manager API activity. |

### Centralized License Management Architecture

```mermaid
flowchart TD
    A[AWS Organizations Management Account] --> B[AWS License Manager]
    C[Development Account] --> B
    D[Testing Account] --> B
    E[Production Account] --> B
    F[On-Premises Managed Servers] --> G[AWS Systems Manager Inventory]
    G --> B
    H[AWS Marketplace Entitlements] --> B
    B --> I[Centralized License Dashboard]
    B --> J[Configured License Notifications]
    J --> K[Licensing and Cloud Operations Teams]
```

Cross-account management and on-premises discovery require appropriate service configurations and permissions.

## 9. Real-World Example – Enterprise License Management

An enterprise operates Microsoft SQL Server workloads across development, testing, production, and on-premises environments.

The organization wants to centrally monitor software license consumption and prevent new deployments from exceeding its configured licensing limits.

### Proposed Solution

1. Review existing software licensing agreements.
2. Identify eligible BYOL workloads.
3. Create self-managed licenses in AWS License Manager.
4. Define the appropriate license counting types.
5. Configure license limits and enforcement rules.
6. Associate applicable EC2 resources or AMIs with licensing rules.
7. Configure Systems Manager inventory for supported software discovery.
8. Enable cross-account license management through AWS Organizations.
9. Configure licensing notifications.
10. Regularly review license consumption and compliance.

This approach helps reduce manual license tracking and provides centralized visibility into enterprise software consumption.

## 10. AWS License Manager vs Other AWS Management Services

| AWS Service | Primary Purpose |
|-------------|-----------------|
| AWS License Manager | Manage, track, and enforce software licensing rules. |
| AWS Systems Manager | Manage infrastructure, software inventory, patching, and operational activities. |
| AWS Organizations | Centrally manage multiple AWS accounts and organizational policies. |
| AWS Config | Track resource configurations and evaluate configuration compliance. |
| AWS Cost Explorer | Analyze AWS costs and usage. |
| AWS Budgets | Monitor spending against predefined budget thresholds. |
| AWS Trusted Advisor | Provide applicable AWS best practice recommendations. |

## 11. Pricing Considerations

AWS License Manager is available without an additional service charge.

Organizations remain responsible for applicable charges associated with:

- Software licenses and vendor agreements.
- EC2 instances.
- EC2 Dedicated Hosts.
- AWS Marketplace software subscriptions.
- Integrated AWS services.

Using BYOL does not eliminate the underlying AWS infrastructure costs.

## Key Points for the AWS Certification Exam

- AWS License Manager centrally manages software licenses across AWS and on-premises environments.
- It supports Bring Your Own License (BYOL) deployments.
- Self-managed licenses define software licensing rules and consumption limits.
- Licenses can be counted by vCPU, physical core, socket, or instance.
- Hard limits prevent supported new launches that exceed configured license limits.
- Soft limits allow launches but report licensing violations.
- AWS License Manager integrates with EC2 Dedicated Hosts for applicable hardware-based licensing requirements.
- AWS Systems Manager supports software inventory and automated discovery.
- AWS Organizations enables centralized cross-account license management.
- AWS Marketplace integration supports managing applicable software license entitlements.
- AWS License Manager helps enforce configured licensing rules but does not replace the customer's responsibility for software licensing compliance.

## Best Practices

- Review vendor licensing agreements before implementing BYOL.
- Configure license counting rules according to contractual requirements.
- Use hard limits where strict license enforcement is required.
- Associate applicable resources with self-managed licenses.
- Enable centralized license management across AWS accounts.
- Configure appropriate licensing notifications.
- Regularly review license utilization and compliance.
- Evaluate Dedicated Host requirements before deploying BYOL workloads.
- Apply least-privilege IAM permissions.

## References

- [AWS License Manager](https://aws.amazon.com/license-manager/)
- [AWS License Manager User Guide](https://docs.aws.amazon.com/license-manager/latest/userguide/license-manager.html)
- [Amazon EC2 Dedicated Hosts](https://aws.amazon.com/ec2/dedicated-hosts/)
- [AWS Systems Manager](https://aws.amazon.com/systems-manager/)
- [AWS Organizations](https://aws.amazon.com/organizations/)
- [AWS Marketplace](https://aws.amazon.com/marketplace/)

