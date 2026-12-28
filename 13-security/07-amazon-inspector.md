# Amazon Inspector

## What is Amazon Inspector?

Amazon Inspector is an automated vulnerability management service that continuously discovers and scans supported AWS workloads for software vulnerabilities and unintended network exposure.

Amazon Inspector helps organizations identify security vulnerabilities in their compute resources and prioritize remediation based on the associated security risks.

## 1. Key Features

| Feature | Description |
|---------|-------------|
| Automated Resource Discovery | Automatically discovers eligible AWS resources for vulnerability scanning. |
| Continuous Scanning | Continuously evaluates supported workloads for security vulnerabilities. |
| Software Vulnerability Assessment | Identifies vulnerabilities in operating system and application packages. |
| Network Reachability Assessment | Identifies unintended network exposure in EC2 instances. |
| Agent-Based Scanning | Uses the AWS Systems Manager Agent for supported EC2 instances. |
| Agentless Scanning | Uses EBS snapshots to assess eligible EC2 instances without an agent. |
| Risk-Based Prioritization | Helps prioritize vulnerabilities based on severity and environmental context. |
| Security Hub Integration | Publishes supported security findings to AWS Security Hub. |
| Multi-Account Management | Supports centralized vulnerability management through AWS Organizations. |

## 2. Supported AWS Resources

Amazon Inspector supports vulnerability scanning for three primary AWS workload types.

| AWS Resource | Scanning Capability |
|--------------|---------------------|
| Amazon EC2 | Operating system vulnerabilities, application package vulnerabilities, and network reachability. |
| Amazon ECR | Container image operating system and programming language package vulnerabilities. |
| AWS Lambda | Function dependency vulnerabilities and supported application code vulnerabilities. |

```mermaid
flowchart TD
    A[Amazon EC2 Instances] --> D[Amazon Inspector]
    B[Amazon ECR Container Images] --> D
    C[AWS Lambda Functions] --> D

    E[Vulnerability Intelligence and Security Advisories] --> D

    D --> F[Security Findings]
    F --> G[AWS Security Hub]
    F --> H[Amazon EventBridge]
    H --> I[Notifications and Remediation Workflows]
```

## 3. Amazon Inspector Scan Types

### EC2 Instance Scanning

Amazon Inspector automatically discovers eligible EC2 instances and evaluates them for security vulnerabilities.

It analyzes software inventory and instance metadata against known vulnerability information.

### Scanning Capabilities

- Operating system package vulnerabilities.
- Application software vulnerabilities.
- Programming language package vulnerabilities.
- Unintended network exposure.
- Missing security patches associated with known vulnerabilities.

Amazon Inspector also analyzes network configurations to identify potential network reachability issues.

### Lambda Function Scanning

Amazon Inspector scans eligible AWS Lambda functions for vulnerabilities.

Lambda function scanning provides two capabilities.

| Scan Type | Description |
|-----------|-------------|
| Lambda Standard Scanning | Identifies vulnerabilities in application dependencies and supported software packages. |
| Lambda Code Scanning | Identifies supported security vulnerabilities within custom application code. |

Eligible Lambda functions generally include functions that have been invoked or updated within the last 90 days and meet other scanning requirements.

Lambda Code Scanning is an additional capability that requires Lambda Standard Scanning to be enabled.

### Amazon ECR Image Scanning

Amazon Inspector scans container images stored in Amazon Elastic Container Registry (ECR) repositories through ECR enhanced scanning.

It identifies vulnerabilities in:

- Container operating system packages.
- Application dependencies.
- Supported programming language packages.
- Software libraries included in container images.

### ECR Basic vs Enhanced Scanning

| Feature | Basic Scanning | Enhanced Scanning |
|---------|----------------|-------------------|
| Scanning Service | Amazon ECR | Amazon Inspector |
| Operating System Vulnerabilities | Yes | Yes |
| Programming Language Package Vulnerabilities | No | Yes |
| Scan on Push | Yes | Yes |
| Continuous Scanning | No | Supported |
| Automatic Vulnerability Updates | No continuous reassessment | Supported with continuous scanning |

Enhanced scanning is particularly useful for organizations operating containerized workloads using Amazon ECS or Amazon EKS.

## 4. Vulnerability Intelligence and Security Standards

Amazon Inspector uses vulnerability intelligence and security advisories to identify known software vulnerabilities.

### Common Vulnerabilities and Exposures (CVE)

Common Vulnerabilities and Exposures (CVE) is a standardized system for identifying publicly disclosed cybersecurity vulnerabilities.

Each publicly identified vulnerability is assigned a unique CVE identifier.

Amazon Inspector compares discovered software packages against known vulnerability information to determine whether resources contain affected software versions.

### Common Vulnerability Scoring System (CVSS)

CVSS is a standardized framework used to assess the severity of security vulnerabilities.

| Severity | CVSS Score |
|----------|------------|
| None | 0.0 |
| Low | 0.1–3.9 |
| Medium | 4.0–6.9 |
| High | 7.0–8.9 |
| Critical | 9.0–10.0 |

Amazon Inspector can also provide an Inspector score that considers vulnerability information and relevant environmental factors.

### Center for Internet Security (CIS)

The Center for Internet Security (CIS) provides security benchmarks and best practice recommendations for securing operating systems and infrastructure.

Amazon Inspector supports CIS scans for eligible EC2 instances to evaluate operating system configurations against supported CIS Benchmarks.

### CVE vs CVSS vs CIS

| Standard | Purpose |
|----------|---------|
| CVE | Identifies publicly disclosed security vulnerabilities. |
| CVSS | Measures vulnerability severity. |
| CIS Benchmarks | Provides secure system configuration recommendations. |

CIS scans are configuration assessments and are distinct from continuous software package vulnerability scanning.

## 5. EC2 Scanning Methods

Amazon Inspector supports two EC2 scanning modes.

- Agent-based scanning.
- Hybrid scanning.

Hybrid scanning combines agent-based and agentless scanning to improve coverage across eligible EC2 instances.

### Agent-Based Scanning

Agent-based scanning uses the AWS Systems Manager (SSM) Agent to collect software inventory from eligible EC2 instances.

```mermaid
flowchart LR
    A[EC2 Instance] --> B[SSM Agent]
    B --> C[Software Inventory]
    C --> D[Amazon Inspector]
    E[Vulnerability Intelligence] --> D
    D --> F[Vulnerability Findings]
```

### Requirements

- Supported operating system.
- AWS Systems Manager Agent installed and running.
- EC2 instance registered as a Systems Manager managed node.
- Appropriate IAM permissions.
- Connectivity to required Systems Manager endpoints.

Many AWS-provided Amazon Machine Images (AMIs) include the SSM Agent by default.

### Scanning Capabilities

- Operating system package vulnerability scanning for supported Windows, Linux, and macOS instances.
- Application programming language package scanning through deep inspection on supported Linux instances.
- Continuous assessment against known vulnerability information.

### Scan Triggers

Agent-based vulnerability assessments can occur when:

- A new eligible EC2 instance is discovered.
- New software is installed or existing software is updated.
- New vulnerability information becomes available.
- Software inventory is periodically refreshed.

The standard software inventory collection interval is generally 30 minutes. Actual assessment timing depends on the operating system, scan type, and inventory availability.

### Agentless Scanning

Agentless scanning allows Amazon Inspector to assess eligible EC2 instances without relying on an installed SSM Agent.

Amazon Inspector creates temporary snapshots of supported EBS volumes and analyzes their contents for software vulnerabilities.

```mermaid
flowchart TD
    A[EC2 Instance] --> B[EBS Volume]
    B --> C[Temporary EBS Snapshot]
    C --> D[Amazon Inspector Analysis]
    E[Vulnerability Intelligence] --> D
    D --> F[Vulnerability Findings]
    D --> G[Temporary Snapshot Cleanup]
```

### Scanning Capabilities

- Operating system package vulnerability scanning.
- Supported application programming language package vulnerability scanning.
- File system analysis across supported paths.
- Vulnerability assessment of eligible instances that are not managed by Systems Manager.

### Scanning Frequency

- Eligible instances are discovered approximately every hour.
- Agentless vulnerability scans are generally performed every 24 hours.

Agentless scanning has specific operating system, EBS volume, file system, and instance eligibility requirements.

### Hybrid Scanning

Hybrid scanning combines agent-based and agentless scanning.

Amazon Inspector uses agent-based scanning for eligible SSM-managed instances and agentless scanning for eligible instances that cannot be scanned using the agent-based method.

```mermaid
flowchart TD
    A[Amazon Inspector Hybrid Scanning] --> B[Discover EC2 Instances]
    B --> C{Eligible for Agent-Based Scanning?}

    C -->|Yes| D[SSM Agent-Based Scanning]
    C -->|No| E{Eligible for Agentless Scanning?}

    E -->|Yes| F[EBS Snapshot-Based Scanning]
    E -->|No| G[Report Coverage Limitation]

    D --> H[Vulnerability Findings]
    F --> H
```

Hybrid scanning is the default scanning mode when activating Amazon Inspector EC2 scanning in supported configurations.

## 6. Agent-Based vs Agentless Scanning

| Feature | Agent-Based Scanning | Agentless Scanning |
|---------|----------------------|--------------------|
| SSM Agent Required | Yes | No |
| Scanning Mechanism | Software inventory collection | EBS snapshot analysis |
| Systems Manager Registration | Required | Not required |
| Operating System Coverage | Supported Linux, Windows, and macOS | Supported Linux distributions |
| Application Package Scanning | Supported through deep inspection | Supported |
| Assessment Frequency | Continuous and event-driven assessments | Generally every 24 hours |
| File System Coverage | Supported inventory and configured inspection paths | Supported file system paths |
| Primary Use Case | SSM-managed EC2 instances | Eligible instances without agent-based coverage |
| Hybrid Mode | Supported | Supported |

## 7. Amazon Inspector Findings

Amazon Inspector generates findings when it identifies vulnerabilities or unintended network exposure.

### Finding Types

| Finding Type | Description |
|--------------|-------------|
| Package Vulnerability | Identifies vulnerable operating system or application software packages. |
| Network Reachability | Identifies potential unintended network access to EC2 instances. |
| Code Vulnerability | Identifies supported security vulnerabilities within Lambda application code. |

CIS scan results provide separate configuration assessment information.

### Finding Information

A vulnerability finding can include:

- Affected AWS resource.
- Vulnerability identifier.
- Severity.
- Affected software package.
- Installed package version.
- Available fixed version.
- Exploit availability information.
- Inspector risk score, where applicable.
- Recommended remediation.

Security teams can use this information to prioritize patching and remediation activities.

## 8. Security Hub and EventBridge Integration

Amazon Inspector integrates with AWS Security Hub to provide centralized visibility into supported vulnerability findings.

Amazon Inspector also publishes finding events to Amazon EventBridge, enabling automated security response workflows.

```mermaid
flowchart LR
    A[Amazon Inspector] --> B[Security Findings]
    B --> C[AWS Security Hub]
    B --> D[Amazon EventBridge]
    D --> E[Amazon SNS]
    D --> F[AWS Lambda]
    E --> G[Security Team]
    F --> H[Remediation Workflow]
```

### Example – EC2 Vulnerability Detection

1. Amazon Inspector identifies a vulnerable software package on an EC2 instance.
2. Inspector generates a vulnerability finding.
3. The finding becomes available in AWS Security Hub when integration is enabled.
4. EventBridge matches the finding based on configured criteria.
5. Amazon SNS notifies the security team.
6. The security team reviews the vulnerability and applies the appropriate security patch.
7. Inspector reassesses the resource and updates the finding status when the vulnerability is resolved.

Amazon Inspector identifies vulnerabilities but does not automatically patch affected resources by default.

AWS Systems Manager Patch Manager can be used to manage supported operating system patching activities.

## 9. Multi-Account Vulnerability Management

Amazon Inspector integrates with AWS Organizations to centrally manage vulnerability scanning across multiple AWS accounts.

Organizations can designate a delegated administrator account to manage Inspector configurations and findings.

### Benefits

- Centralized vulnerability visibility.
- Consistent scanning configurations.
- Simplified security administration.
- Automatic scanning enablement for organization accounts when configured.
- Improved vulnerability remediation governance.

Amazon Inspector is a regional service and should be configured in applicable AWS Regions.

## 10. Amazon Inspector vs Amazon GuardDuty

| Feature | Amazon Inspector | Amazon GuardDuty |
|---------|------------------|------------------|
| Primary Purpose | Vulnerability management | Threat detection |
| Focus | Software vulnerabilities and network exposure | Suspicious and potentially malicious activity |
| Data Sources | Software inventory, EBS snapshots, container images, and Lambda code | CloudTrail events, VPC Flow Logs, DNS logs, and additional protection data |
| Detection Mechanism | Vulnerability intelligence and security advisories | Machine learning, anomaly detection, and threat intelligence |
| Example Finding | Vulnerable software package | Potentially compromised AWS credentials |
| Malware Detection | Not its primary purpose | Supported through malware protection capabilities |
| Security Hub Integration | Yes | Yes |
| EventBridge Integration | Yes | Yes |

### Example Scenarios

| Security Requirement | AWS Service |
|----------------------|-------------|
| Identify vulnerable software packages on EC2 | Amazon Inspector |
| Detect vulnerabilities in ECR container images | Amazon Inspector |
| Identify vulnerable Lambda dependencies | Amazon Inspector |
| Identify unintended EC2 network exposure | Amazon Inspector |
| Detect unauthorized cryptocurrency mining | Amazon GuardDuty |
| Detect compromised AWS credentials | Amazon GuardDuty |
| Discover sensitive information in S3 | Amazon Macie |
| Centralize security findings | AWS Security Hub |
| Apply operating system security patches | AWS Systems Manager Patch Manager |

## Key Points for the AWS Certification Exam

- Amazon Inspector is an automated vulnerability management service.
- It continuously discovers and scans eligible AWS workloads.
- The three primary workload types are EC2 instances, ECR container images, and Lambda functions.
- Inspector identifies software vulnerabilities and unintended EC2 network exposure.
- CVE identifies known vulnerabilities, while CVSS measures vulnerability severity.
- CIS Benchmarks provide secure system configuration recommendations.
- Agent-based scanning uses the AWS Systems Manager Agent.
- Agentless scanning uses temporary EBS snapshots.
- Hybrid scanning combines agent-based and agentless scanning.
- Agentless scanning generally performs assessments every 24 hours.
- ECR enhanced scanning integrates with Amazon Inspector.
- Lambda Standard Scanning identifies vulnerable dependencies.
- Lambda Code Scanning identifies supported vulnerabilities in application code.
- Inspector integrates with AWS Security Hub and Amazon EventBridge.
- Inspector identifies vulnerabilities but does not automatically patch resources by default.
- Amazon Inspector detects vulnerabilities, whereas Amazon GuardDuty detects threats.

## Best Practices

- Enable Amazon Inspector across applicable AWS accounts and Regions.
- Use hybrid scanning to improve eligible EC2 vulnerability assessment coverage.
- Ensure the SSM Agent is installed and functioning on managed EC2 instances.
- Enable ECR enhanced scanning for containerized workloads.
- Scan Lambda functions and application dependencies.
- Prioritize critical and high-severity vulnerabilities based on business impact.
- Integrate Inspector findings with AWS Security Hub.
- Configure EventBridge notifications for significant vulnerabilities.
- Establish regular patch management and vulnerability remediation processes.
- Use updated and hardened AMIs and container base images.
- Monitor scanning coverage and investigate unsupported resources.
- Monitor Inspector usage and associated costs.

## References

- [Amazon Inspector](https://aws.amazon.com/inspector/)
- [Amazon Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
- [Amazon Inspector EC2 Scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-ec2.html)
- [Amazon Inspector ECR Scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-ecr.html)
- [Amazon Inspector Lambda Scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-lambda.html)
- [Amazon Inspector CIS Scans](https://docs.aws.amazon.com/inspector/latest/user/cis-scans.html)
- [Amazon Inspector Pricing](https://aws.amazon.com/inspector/pricing/)
- [Common Vulnerabilities and Exposures](https://www.cve.org/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
