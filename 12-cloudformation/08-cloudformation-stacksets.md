# AWS CloudFormation – StackSets

## What are CloudFormation StackSets?

AWS CloudFormation StackSets extend the functionality of CloudFormation by allowing a single CloudFormation template to be deployed across multiple AWS accounts and Regions through a centralized management interface.

StackSets are particularly useful for organizations that manage multiple AWS accounts and require consistent infrastructure configurations across different environments.

Instead of deploying the same CloudFormation template manually in each account and Region, StackSets allow administrators to centrally create, update, and delete stacks at scale.

**Define once, deploy across multiple accounts and Regions.**

## StackSet Architecture

```mermaid
flowchart TD
    A[CloudFormation Template] --> B[CloudFormation StackSet]

    B --> C[Development Account]
    B --> D[Testing Account]
    B --> E[Production Account]

    C --> F[us-east-1 Stack]
    C --> G[eu-west-2 Stack]

    D --> H[us-east-1 Stack]
    D --> I[eu-west-2 Stack]

    E --> J[us-east-1 Stack]
    E --> K[eu-west-2 Stack]
```

Each target account and Region combination represents a stack instance managed by the StackSet.

## Key Features

| Feature | Description |
|---------|-------------|
| Centralized Management | Manage infrastructure deployments from a central account. |
| Multi-Account Deployment | Deploy the same template across multiple AWS accounts. |
| Multi-Region Deployment | Deploy consistent infrastructure across multiple AWS Regions. |
| Standardization | Maintain consistent resource configurations across environments. |
| AWS Organizations Integration | Deploy resources across organizational units and member accounts. |
| Drift Detection | Identify supported resource configurations that differ from their expected template configurations. |
| Lifecycle Management | Centrally create, update, and delete stack instances. |
| Automatic Deployment | Automatically deploy stacks to newly added accounts in targeted organizational units when enabled. |

## StackSet Components

| Component | Description |
|-----------|-------------|
| StackSet | Defines the CloudFormation template, parameters, permissions, and deployment configuration. |
| Stack Instance | Represents a stack in a specific AWS account and Region. |
| Administration Account | Account from which the StackSet is managed. |
| Target Account | AWS account where infrastructure resources are deployed. |
| Target Region | AWS Region where the stack is deployed. |

## StackSet Permission Models

CloudFormation StackSets support two permission models.

### 1. Self-Managed Permissions

With self-managed permissions, administrators manually create and manage the IAM roles required for cross-account deployments.

- Requires IAM roles in the administration and target accounts.
- Administrators manage cross-account trust relationships.
- Does not require AWS Organizations.
- Provides greater control over deployment permissions.

### 2. Service-Managed Permissions

With service-managed permissions, CloudFormation integrates with AWS Organizations to manage the required deployment roles.

- Requires AWS Organizations with trusted access enabled.
- Automatically manages the required service-linked roles.
- Supports deployments to organizational units (OUs).
- Supports automatic deployment to newly added accounts.
- Simplifies infrastructure management across large organizations.

### Permission Model Comparison

| Feature | Self-Managed | Service-Managed |
|---------|--------------|-----------------|
| IAM Role Management | Manual | AWS-managed |
| AWS Organizations Required | No | Yes |
| Organizational Unit Targeting | No | Yes |
| Automatic Deployment to New Accounts | No | Supported |
| Cross-Account Configuration | Manually configured | Managed through AWS Organizations |
| Typical Use Case | Independently managed AWS accounts | Centralized enterprise environments |

## How StackSets Work

1. Create a CloudFormation template defining the required infrastructure.
2. Navigate to CloudFormation StackSets.
3. Create a StackSet using the template.
4. Select the permission model.
5. Configure template parameters.
6. Specify the target accounts or organizational units.
7. Select the target AWS Regions.
8. Configure deployment preferences.
9. Deploy the StackSet.
10. Monitor the deployment status of individual stack instances.

CloudFormation creates and manages stacks in the selected account and Region combinations.

## Deployment Preferences

StackSets provide deployment controls to manage infrastructure changes safely at scale.

| Configuration | Description |
|---------------|-------------|
| Region Order | Specifies the order in which Regions are processed. |
| Region Concurrency | Determines whether Regions are processed sequentially or in parallel. |
| Maximum Concurrent Accounts | Controls how many accounts can be processed simultaneously within a Region. |
| Failure Tolerance | Controls the number or percentage of account deployment failures tolerated before stopping further deployments in a Region. |

These controls help reduce the operational risk of large-scale infrastructure deployments.

## StackSet Drift Detection

Drift detection identifies differences between the expected resource configuration and the actual deployed configuration.

For example, if a security group provisioned through a StackSet is manually modified in a target account, drift detection can identify the configuration difference for supported properties.

Drift detection helps organizations maintain infrastructure consistency and identify unauthorized or unintended configuration changes.

Drift detection identifies differences but does not automatically remediate them.

## Common Use Cases

| Use Case | Description |
|----------|-------------|
| Standardized VPC Deployment | Deploy consistent networking infrastructure across development, testing, and production accounts. |
| Security Baselines | Deploy standardized IAM roles and security configurations. |
| Compliance | Provision consistent AWS Config rules across organizational accounts. |
| Monitoring | Deploy CloudWatch alarms and monitoring configurations across accounts and Regions. |
| Account Onboarding | Automatically provision foundational infrastructure in newly added organizational accounts. |
| Multi-Region Infrastructure | Deploy standardized resources across multiple geographical Regions. |

## CloudFormation Stacks vs Nested Stacks vs StackSets

| Feature | Standard Stack | Nested Stacks | StackSets |
|---------|----------------|---------------|-----------|
| Primary Purpose | Provision infrastructure | Modularize infrastructure | Deploy infrastructure at scale |
| Deployment Scope | Single account and Region | Single account and Region | Multiple accounts and Regions |
| Architecture | Individual stack | Parent-child relationship | Centrally managed stack instances |
| Template Reusability | Supported | Reusable child templates | Single template across multiple targets |
| Management | Individual stack | Parent stack | Centralized StackSet |
| AWS Organizations Integration | Not required | Not required | Supported through service-managed permissions |
| Typical Use Case | Individual application | Complex modular application | Enterprise-wide infrastructure standardization |

## Best Practices

- Use service-managed permissions when deploying across AWS Organizations.
- Test templates in development accounts before deploying to production.
- Configure appropriate concurrency and failure tolerance settings.
- Use parameters to support account-specific and Region-specific configurations.
- Avoid hardcoding Region-specific resource identifiers.
- Perform drift detection periodically.
- Apply least-privilege permissions.
- Store CloudFormation templates in version control.

## References

- [AWS CloudFormation StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html)
- [StackSets Concepts](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-concepts.html)
- [StackSets Prerequisites](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-prereqs.html)
- [StackSets Drift Detection](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-drift.html)
- [AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
