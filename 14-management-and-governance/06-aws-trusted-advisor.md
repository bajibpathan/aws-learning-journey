# AWS Trusted Advisor

## 1. What is AWS Trusted Advisor?

AWS Trusted Advisor is a service that analyzes an AWS environment and provides actionable recommendations to help organizations optimize their resources according to AWS best practices.

Trusted Advisor performs automated checks against AWS resources and identifies potential opportunities to improve security, performance, reliability, operational efficiency, and cost optimization.

### Key Objectives

- Reduce unnecessary AWS expenditure.
- Improve resource performance.
- Strengthen security posture.
- Improve application availability and fault tolerance.
- Identify resources approaching service quotas.
- Improve operational efficiency.

Trusted Advisor provides recommendations rather than automatically modifying resources.

Administrators must review the recommendations and determine whether corrective actions are appropriate for their workloads.

## 2. AWS Trusted Advisor Check Categories

AWS Trusted Advisor organizes its recommendations into the following categories.

| Category | Description |
|----------|-------------|
| Cost Optimization | Identifies opportunities to reduce AWS expenditure. |
| Performance | Identifies opportunities to improve resource performance. |
| Security | Identifies potential security vulnerabilities and configuration risks. |
| Fault Tolerance | Identifies opportunities to improve availability and resilience. |
| Service Limits | Identifies resources approaching applicable AWS service quotas. |
| Operational Excellence | Identifies opportunities to improve operational practices. |

The availability of individual checks depends on the AWS Support plan and applicable service capabilities.

## 3. How AWS Trusted Advisor Works

```mermaid
flowchart TD
    A[AWS Account and Resources] --> B[AWS Trusted Advisor]

    B --> C[Cost Optimization]
    B --> D[Performance]
    B --> E[Security]
    B --> F[Fault Tolerance]
    B --> G[Service Limits]
    B --> H[Operational Excellence]

    C --> I[Recommendations]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J[Administrator Review]
    J --> K[Corrective Actions]
    K --> L[Improved AWS Environment]
```

### Workflow

1. Trusted Advisor analyzes supported AWS resources.
2. Resources are evaluated against predefined check criteria.
3. Potential issues and optimization opportunities are identified.
4. Recommendations are displayed in the Trusted Advisor console.
5. Administrators review affected resources and recommended actions.
6. Appropriate corrective actions are implemented.
7. Checks are refreshed to evaluate the updated environment.

Check refresh frequency and automation capabilities depend on the applicable check and AWS Support plan.

## 4. AWS Trusted Advisor and Support Plans

Access to Trusted Advisor checks depends on the AWS Support plan associated with the account.

| Support Plan Access | Trusted Advisor Capabilities |
|---------------------|------------------------------|
| Basic Support | Limited core checks and applicable service quota checks. |
| Eligible Paid Support Plans | Broader access to Trusted Advisor checks and additional capabilities. |

Historically, AWS Business Support and Enterprise-level Support plans provided access to the full range of Trusted Advisor checks.

AWS Support plan names, entitlements, and available checks can change over time. Refer to the current AWS Support plan comparison for applicable capabilities.

For personal learning environments, Basic Support is generally sufficient to explore the available core Trusted Advisor checks.

## 5. Trusted Advisor Check Status

Trusted Advisor uses a color-coded status system to communicate the results of its checks.

| Status | Color | Description |
|--------|-------|-------------|
| Action Recommended | Red | A potential issue requires attention. |
| Investigation Recommended | Yellow / Amber | A potential risk or optimization opportunity requires investigation. |
| No Problems Detected | Green | No issue was identified against the check criteria. |
| Not Available | Gray | Check results are unavailable or the check is not accessible. |

A green status does not guarantee that a resource is completely secure, optimized, or compliant. It indicates that the resource satisfies the criteria of that particular check.

Similarly, a red recommendation should be evaluated in the context of application requirements and approved business exceptions.

## 6. Security Checks

Trusted Advisor security checks help identify potential security risks and configuration weaknesses within an AWS environment.

### Common Security Recommendations

- Enable MFA for the AWS account root user.
- Restrict unrestricted security group access.
- Review IAM access configurations.
- Review potentially exposed S3 buckets.
- Identify applicable credential security risks.

### Example 1 – Root User MFA

The AWS account root user has extensive privileges within the AWS account.

If MFA is not enabled, the account may be more vulnerable to unauthorized access if its password is compromised.

Trusted Advisor can identify the absence of root user MFA and recommend enabling it.

```mermaid
flowchart LR
    A[AWS Root User] --> B[Trusted Advisor Security Check]

    B --> C{MFA Enabled?}

    C -->|Yes| D[No Problems Detected]
    C -->|No| E[Action Recommended]

    E --> F[Enable MFA]
```

### Recommended Security Practices

- Enable MFA for the root user.
- Avoid using the root user for routine administrative activities.
- Use IAM Identity Center or appropriate IAM roles for administrative access.
- Avoid creating root user access keys.
- Protect root user credentials.

MFA provides an additional authentication factor beyond the account password.

Supported MFA methods include authenticator applications, hardware security keys, and passkeys, depending on the account configuration.

### Example 2 – Unrestricted Security Group Access

Trusted Advisor can identify security groups that allow unrestricted inbound access to potentially sensitive ports.

Unrestricted IPv4 access is commonly represented by:

```text
0.0.0.0/0
```

Unrestricted IPv6 access is represented by:

```text
::/0
```

### Common Network Ports

| Port | Protocol or Service | Security Consideration |
|------|---------------------|------------------------|
| 80 | HTTP | May be appropriate for public-facing web endpoints. |
| 443 | HTTPS | May be appropriate for public-facing web endpoints. |
| 22 | SSH | Restrict administrative access to authorized sources. |
| 3389 | RDP | Restrict remote desktop access to authorized sources. |
| 3306 | MySQL | Avoid unrestricted public database access. |
| 5432 | PostgreSQL | Avoid unrestricted public database access. |
| 25 | SMTP | Expose only when required by the application. |
| 465 | SMTP over TLS | Expose only when required by the application. |

The severity assigned to unrestricted ports depends on the specific Trusted Advisor check and its evaluation criteria.

### Example – Unrestricted RDP Access

```mermaid
flowchart TD
    A[Internet] --> B[Security Group]
    B -->|TCP 3389 from 0.0.0.0/0| C[Windows EC2 Instance]

    B -. Evaluated By .-> D[AWS Trusted Advisor]
    D --> E[Security Recommendation]
    E --> F[Restrict Administrative Access]
```

### Recommended Remediation

- Remove unnecessary inbound security group rules.
- Restrict administrative access to approved IP addresses or networks.
- Use AWS Systems Manager Session Manager where supported.
- Place application and database servers in private subnets where appropriate.
- Restrict backend security groups to authorized application security groups.

Public HTTP or HTTPS access may be appropriate for an internet-facing Application Load Balancer. However, backend application servers should not necessarily allow unrestricted access on the same ports.

## 7. Performance Checks

Trusted Advisor performance checks help identify resource configurations that may negatively affect application or infrastructure performance.

### Common Performance Recommendations

- Identify potentially overutilized resources.
- Identify applicable EBS volume performance limitations.
- Review EC2 resource utilization.
- Identify opportunities to improve application delivery performance.
- Review supported database and caching configurations.

### Example – EBS Volume Performance

Consider an EC2 instance using an EBS volume that is unable to meet the application's storage performance requirements.

Potential symptoms include:

- Increased disk I/O latency.
- Reduced application throughput.
- Increased volume queue length.
- Exhausted burst credits for applicable volume types.

Trusted Advisor may provide recommendations for supported EBS performance checks.

Amazon CloudWatch can then be used to investigate relevant metrics.

| CloudWatch Metric | Purpose |
|-------------------|---------|
| VolumeReadOps | Monitor volume read operations. |
| VolumeWriteOps | Monitor volume write operations. |
| VolumeQueueLength | Monitor pending I/O operations. |
| BurstBalance | Monitor remaining burst credits for applicable volume types. |

### Potential Corrective Actions

- Select an appropriate EBS volume type.
- Increase provisioned IOPS where supported.
- Increase provisioned throughput where supported.
- Review application storage requirements.
- Investigate application-level I/O bottlenecks.

Trusted Advisor identifies potential optimization opportunities, while CloudWatch provides detailed operational metrics for further investigation.

## 8. Fault Tolerance Checks

Trusted Advisor fault tolerance checks help identify opportunities to improve application availability, resilience, and recovery capabilities.

### Common Fault Tolerance Recommendations

- Enable RDS Multi-AZ deployments where required.
- Review EC2 Auto Scaling configurations.
- Review load balancer Availability Zone configurations.
- Review applicable backup and snapshot configurations.
- Identify potential single points of failure.

### Example – Amazon RDS Multi-AZ Deployment

Consider a production application using a Single-AZ RDS database instance.

If the database instance or its Availability Zone experiences a failure, application availability may be affected.

Trusted Advisor can identify supported RDS instances that are not configured for Multi-AZ deployment.

### Single-AZ Deployment

```mermaid
flowchart TD
    A[Application Servers] --> B[RDS Database]

    subgraph AZ1[Availability Zone 1]
        B
    end
```

### Multi-AZ DB Instance Deployment

```mermaid
flowchart TD
    A[Application Servers] --> B[RDS Database Endpoint]

    B --> C[Primary Database Instance]

    subgraph AZ1[Availability Zone 1]
        C
    end

    subgraph AZ2[Availability Zone 2]
        D[Standby Database Instance]
    end

    C -->|Synchronous Replication| D
```

An RDS Multi-AZ DB instance deployment maintains a standby database instance in another Availability Zone and supports automatic failover for applicable failure scenarios.

### Single-AZ vs Multi-AZ

| Feature | Single-AZ | Multi-AZ DB Instance |
|---------|-----------|----------------------|
| Database Deployment | One Availability Zone | Multiple Availability Zones |
| Standby Instance | No | Yes |
| Automatic Failover to Standby | No | Yes |
| Availability | Lower resilience to AZ failures | Improved resilience |
| Cost | Generally lower | Generally higher |
| Typical Use Case | Development and testing | Production workloads requiring high availability |

Multi-AZ deployment should be selected according to application availability requirements, recovery objectives, and budget.

The standby instance in a traditional RDS Multi-AZ DB instance deployment is not used for read scaling.

## 9. Cost Optimization Checks

Trusted Advisor cost optimization checks identify resources that may be unused, underutilized, or unnecessarily expensive.

### Common Cost Optimization Recommendations

- Identify idle load balancers.
- Identify underutilized EC2 instances.
- Identify unused or underutilized EBS volumes.
- Identify unassociated Elastic IP addresses.
- Identify applicable resource rightsizing opportunities.
- Review supported commitment-based savings opportunities.

### Example 1 – Idle Load Balancers

Consider an Application Load Balancer that was provisioned for a three-tier web application but is no longer receiving meaningful application traffic.

The load balancer may continue to incur charges even when it is idle.

```mermaid
flowchart TD
    A[Application Load Balancer] --> B[Little or No Application Traffic]

    B --> C[Trusted Advisor Cost Check]
    C --> D[Idle Resource Recommendation]

    D --> E{Resource Still Required?}

    E -->|Yes| F[Retain Resource]
    E -->|No| G[Delete Load Balancer]
```

### Recommended Actions

- Review CloudWatch request count and connection metrics.
- Verify whether the load balancer is still required.
- Review DNS records and application dependencies.
- Confirm that it is not required for disaster recovery or scheduled workloads.
- Delete the load balancer if it is no longer needed.

Elastic Load Balancing charges depend on the load balancer type, running time, capacity usage, and applicable pricing arrangements.

### Example 2 – Unassociated Elastic IP Addresses

Elastic IP addresses are static public IPv4 addresses that can be associated with supported AWS resources.

Unused Elastic IP addresses can generate unnecessary charges.

| Elastic IP Configuration | General Pricing Consideration |
|--------------------------|-------------------------------|
| Associated with a running EC2 instance | Public IPv4 charges generally apply. |
| Associated with a stopped EC2 instance | Public IPv4 charges generally apply. |
| Allocated but not associated | Public IPv4 charges generally apply. |
| Released from the AWS account | No further allocation charges for that address. |

AWS introduced charges for both in-use and idle AWS-provided public IPv4 addresses on February 1, 2024, subject to applicable credits and exceptions.

Associating an Elastic IP address with a running EC2 instance does not automatically eliminate public IPv4 charges.

### Recommended Actions

- Review allocated Elastic IP addresses.
- Identify addresses that are no longer required.
- Verify DNS records and external IP allowlists.
- Release unused Elastic IP addresses.
- Consider IPv6 adoption where supported and appropriate.

## 10. Service Limits Checks

Trusted Advisor service limits checks help identify AWS resource usage approaching applicable service quotas.

Service quotas define the maximum number or capacity of supported resources that can be used within an AWS account or Region.

### Examples of AWS Service Quotas

| AWS Service | Example Quota |
|-------------|---------------|
| Amazon EC2 | Running On-Demand vCPU capacity. |
| Amazon VPC | Number of VPCs per Region. |
| Elastic Load Balancing | Number of load balancers per Region. |
| Amazon EBS | Applicable storage and provisioned IOPS quotas. |
| Amazon RDS | Number of database instances. |
| AWS Lambda | Concurrent executions. |
| Amazon EC2 Networking | Allocated Elastic IP addresses per Region. |

### Example – EC2 Capacity Quota

An organization plans to increase its EC2 Auto Scaling capacity to support an upcoming marketing campaign.

However, its existing EC2 usage is approaching the applicable vCPU quota.

Trusted Advisor can identify supported quota utilization risks before they affect application scalability.

```mermaid
flowchart LR
    A[AWS Resource Usage] --> B[Trusted Advisor Service Limits Check]
    B --> C[Quota Utilization Recommendation]
    C --> D[Review Service Quotas]
    D --> E[Request Quota Increase]
```

AWS Service Quotas enables administrators to view supported service quotas and request increases for adjustable quotas.

Not all service quotas can be increased.

### Trusted Advisor vs Service Quotas

| Feature | Trusted Advisor | Service Quotas |
|---------|-----------------|----------------|
| Primary Purpose | Identify potential risks and optimization opportunities. | View and manage supported AWS service quotas. |
| Quota Monitoring | Supported quota utilization checks. | Supported quota and utilization information. |
| Quota Increase Requests | Provides recommendations. | Supports requests for adjustable quotas. |
| Scope | Multiple optimization categories. | AWS service quota management. |

## 11. Operational Excellence Checks

Operational excellence checks help organizations identify opportunities to improve operational practices and workload management.

Examples may include recommendations related to:

- Resource management practices.
- Operational readiness.
- Monitoring configurations.
- Supported software and runtime lifecycle considerations.
- Infrastructure maintenance practices.

The availability of individual operational excellence checks depends on the applicable Trusted Advisor capabilities and AWS Support plan.

## 12. AWS Trusted Advisor Console Walkthrough

The AWS Trusted Advisor console provides a centralized view of available checks and recommendations.

### Steps

1. Sign in to the AWS Management Console.
2. Search for **Trusted Advisor**.
3. Open the Trusted Advisor dashboard.
4. Review the available check categories.
5. Select the Security category.
6. Review root user MFA recommendations.
7. Review unrestricted security group access recommendations.
8. Examine available cost optimization checks.
9. Review performance and fault tolerance recommendations where accessible.
10. Review applicable service quota checks.
11. Examine affected resources and recommended actions.
12. Determine whether corrective actions are appropriate.

### Information Available for Individual Checks

| Information | Description |
|-------------|-------------|
| Check Name | Name of the Trusted Advisor check. |
| Description | Purpose of the check. |
| Alert Criteria | Conditions used to determine check status. |
| Affected Resources | Resources associated with the recommendation. |
| Recommended Action | Suggested corrective action. |
| Refresh Information | Information about when check results were updated. |

The lecture demonstrates Trusted Advisor using an AWS account with Basic Support, where only a limited selection of checks is available.

## 13. AWS Trusted Advisor Integrations

Trusted Advisor recommendations can be integrated with supported AWS services to improve operational workflows.

| AWS Service | Purpose |
|-------------|---------|
| Amazon CloudWatch | Monitor supported Trusted Advisor check metrics. |
| Amazon EventBridge | Respond to supported Trusted Advisor check status changes. |
| Amazon SNS | Notify administrators through configured workflows. |
| AWS Lambda | Execute separately configured automation workflows. |
| AWS Organizations | Support centralized recommendation visibility through eligible organizational capabilities. |

### Example – Automated Notification Workflow

```mermaid
flowchart LR
    A[AWS Trusted Advisor] --> B[Supported Check Status Change]
    B --> C[Amazon EventBridge]
    C --> D[Amazon SNS]
    D --> E[Operations Team]
```

Integration availability depends on the AWS Support plan and supported check capabilities.

Trusted Advisor does not automatically implement all recommended actions.

Any automated remediation must be separately configured and tested.

## 14. AWS Trusted Advisor vs Other AWS Management Services

| AWS Service | Primary Responsibility |
|-------------|------------------------|
| AWS Trusted Advisor | Provides best-practice recommendations and optimization opportunities. |
| Amazon CloudWatch | Monitors resource performance, metrics, and logs. |
| AWS CloudTrail | Records supported AWS API activity and account events. |
| AWS Config | Records resource configurations and evaluates compliance. |
| AWS Systems Manager | Manages and automates operational tasks across supported resources. |
| AWS Compute Optimizer | Provides resource rightsizing and optimization recommendations using workload utilization data. |
| AWS Cost Explorer | Analyzes historical AWS costs and usage patterns. |
| AWS Service Quotas | Enables viewing and managing supported AWS service quotas. |

### Trusted Advisor vs AWS Config

| Feature | AWS Trusted Advisor | AWS Config |
|---------|---------------------|------------|
| Primary Purpose | Best-practice and optimization recommendations. | Configuration recording and compliance evaluation. |
| Predefined Checks | Yes | Yes |
| Customer-Defined Evaluation Rules | Not its primary capability. | Supported. |
| Resource Configuration History | Not its primary capability. | Supported. |
| Compliance Remediation | Requires separately configured workflows. | Integrates with SSM Automation remediation. |
| Support Plan Dependency | Check availability depends on Support plan. | Not dependent on purchasing a premium Support plan. |

Trusted Advisor helps identify opportunities to improve the environment, whereas AWS Config helps evaluate resource configurations against defined compliance requirements.

## 15. Production Example – Ritual Roast Application

Consider the Ritual Roast three-tier web application deployed using an Application Load Balancer, EC2 Auto Scaling group, and Amazon RDS.

Trusted Advisor could help identify the following optimization opportunities.

| Component | Potential Recommendation | Category |
|-----------|--------------------------|----------|
| AWS Root User | Enable MFA. | Security |
| EC2 Security Groups | Restrict unrestricted administrative ports. | Security |
| EBS Volumes | Review storage performance limitations. | Performance |
| Amazon RDS | Enable Multi-AZ where availability requirements justify it. | Fault Tolerance |
| Application Load Balancer | Review idle load balancers. | Cost Optimization |
| Elastic IP Addresses | Release unused addresses. | Cost Optimization |
| EC2 Auto Scaling | Review applicable compute capacity quotas. | Service Limits |
| Infrastructure Operations | Review supported operational best practices. | Operational Excellence |

These recommendations are illustrative and do not represent actual findings from the Ritual Roast capstone project.

## 16. Pricing Considerations

Trusted Advisor access is associated with the AWS Support plan.

### Cost Considerations

- Basic Support provides access to a limited selection of checks.
- Broader check coverage requires an eligible paid Support plan.
- Advanced integration and organizational capabilities may depend on Support plan entitlements.
- Integrated AWS services may incur additional usage charges.
- Implementing certain recommendations, such as RDS Multi-AZ, can increase infrastructure costs.

Organizations should evaluate recommendations against business requirements, application reliability objectives, and budget constraints.

For personal AWS learning environments, review the available Basic Support checks before considering a paid Support plan.

## Key Points for the AWS Certification Exam

- AWS Trusted Advisor analyzes AWS environments and provides best-practice recommendations.
- Trusted Advisor helps improve cost optimization, performance, security, fault tolerance, service limits, and operational excellence.
- Available checks depend on the AWS Support plan.
- Basic Support provides limited check coverage.
- Eligible higher-tier Support plans provide broader Trusted Advisor capabilities.
- Trusted Advisor uses color-coded check statuses.
- Security checks can identify missing root user MFA and unrestricted security group access.
- Fault tolerance checks can recommend RDS Multi-AZ deployments.
- Cost optimization checks can identify idle load balancers and unused Elastic IP addresses.
- Service limits checks identify supported resource usage approaching service quotas.
- AWS Service Quotas supports requests to increase adjustable quotas.
- Trusted Advisor provides recommendations rather than automatically enforcing resource configurations.
- AWS Config evaluates compliance against managed and custom rules.
- Amazon CloudWatch provides operational monitoring and performance metrics.
- AWS Compute Optimizer focuses on resource optimization and rightsizing recommendations.

## Best Practices

- Regularly review Trusted Advisor recommendations.
- Prioritize security-related recommendations.
- Enable MFA for the AWS account root user.
- Restrict administrative network access.
- Review unused and underutilized resources.
- Evaluate fault tolerance recommendations against application availability requirements.
- Monitor service quotas before scaling production workloads.
- Review recommendations alongside CloudWatch metrics.
- Validate application dependencies before deleting resources.
- Use AWS Config for continuous configuration compliance monitoring.
- Use AWS Compute Optimizer for detailed rightsizing recommendations.
- Configure supported notifications for important check status changes.
- Test automated remediation workflows before enabling them in production.
- Document approved business exceptions.
- Select an AWS Support plan according to