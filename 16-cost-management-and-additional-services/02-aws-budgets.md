# AWS Budgets

## 1. What is AWS Budgets?

AWS Budgets is a cost management service that enables organizations to plan, track, and control their AWS costs and usage by defining custom budgets and receiving notifications when actual or forecasted values cross configured thresholds.

AWS Budgets helps organizations proactively manage their cloud expenditure instead of waiting until the end of the billing cycle.

### Key Benefits

- Define custom cost and usage budgets.
- Monitor actual spending against planned budgets.
- Receive alerts based on actual or forecasted spending.
- Monitor Reserved Instance utilization and coverage.
- Monitor Savings Plans utilization and coverage.
- Create budgets for specific services, accounts, projects, and departments.
- Configure budget actions to help control resource consumption.
- Improve financial governance across AWS environments.

## 2. Types of AWS Budgets

AWS Budgets supports four primary budget types.

| Budget Type | Description | Example |
|-------------|-------------|---------|
| Cost Budget | Tracks AWS spending against a defined monetary limit. | Monthly EC2 budget of $200. |
| Usage Budget | Tracks resource consumption against a defined usage limit. | 500 EC2 instance hours per month. |
| Reservation Budget | Tracks Reserved Instance utilization or coverage. | Maintain at least 90% RI utilization. |
| Savings Plans Budget | Tracks Savings Plans utilization or coverage. | Maintain at least 80% Savings Plans coverage. |

### Cost Budget

A cost budget monitors AWS spending across an entire account or selected resources, services, accounts, or cost allocation categories.

Examples:

- Monthly AWS account budget of $500.
- Monthly EC2 budget of $200.
- Monthly development environment budget of $100.
- Annual project budget of $12,000.

### Usage Budget

A usage budget monitors resource consumption rather than monetary expenditure.

Examples:

- EC2 instance running hours.
- Applicable data transfer usage.
- S3 storage consumption.

Usage budgets are useful when organizations need to control resource consumption independently of pricing changes.

### Reservation Budget

A reservation budget monitors Reserved Instance utilization or coverage.

| Metric | Purpose |
|--------|---------|
| RI Utilization | Measures how much of the purchased reservation benefit is being used. |
| RI Coverage | Measures how much eligible resource usage is covered by reservations. |

For example, an organization can configure an alert when Reserved Instance utilization falls below 90%.

### Savings Plans Budget

A Savings Plans budget monitors Savings Plans utilization or coverage.

| Metric | Purpose |
|--------|---------|
| Savings Plans Utilization | Measures how much of the purchased spending commitment is being used. |
| Savings Plans Coverage | Measures how much eligible spending is covered by Savings Plans. |

Low utilization may indicate that an organization has committed to more usage than its workloads require.

## 3. How AWS Budgets Works

```mermaid
flowchart TD
    A[Define Budget Amount] --> B[Configure Budget Scope]
    B --> C[Configure Alert Thresholds]
    C --> D[Monitor AWS Costs and Usage]
    D --> E{Threshold Crossed?}
    E -->|No| D
    E -->|Yes| F[Send Email or SNS Notification]
    F --> G[Investigate Spending]
    G --> H[Implement Cost Optimization]
    E -->|If Configured| I[Execute Budget Action]
```

### Budget Configuration Components

| Component | Description |
|-----------|-------------|
| Budget Name | Identifies the budget. |
| Budget Type | Cost, Usage, Reservation, or Savings Plans. |
| Budget Period | Defines the applicable monitoring period. |
| Budget Amount | Defines the spending or usage target. |
| Budget Scope | Determines which costs or usage are included. |
| Alert Threshold | Defines when a notification should be generated. |
| Notification Recipient | Email address or supported SNS topic. |
| Budget Action | Optional action executed when a configured threshold is reached. |

## 4. Budget Thresholds and Notifications

AWS Budgets allows organizations to configure multiple alert thresholds for a single budget.

Thresholds can be defined using percentages or absolute values, where supported.

### Example – Monthly EC2 Budget

Assume an organization creates a monthly EC2 cost budget of $200.

| Threshold | Spending Amount | Purpose |
|-----------|-----------------|---------|
| 50% | $100 | Early spending notification. |
| 80% | $160 | Warning notification. |
| 100% | $200 | Budget limit reached. |
| 120% | $240 | Budget exceeded notification. |

When spending reaches $160, the configured 80% notification is triggered after the relevant billing data becomes available.

The Cloud Operations team can investigate the spending and implement appropriate cost optimization measures.

### Notification Methods

AWS Budgets supports notifications through:

- Email.
- Amazon Simple Notification Service (SNS).

Amazon SNS can be integrated with additional notification and automation workflows.

## 5. Actual vs Forecasted Budget Alerts

AWS Budgets supports alerts based on actual and forecasted spending.

### Actual Alerts

Actual alerts are triggered when recorded spending or usage crosses a configured threshold.

Example:

- Monthly budget: $200.
- Alert threshold: 80%.
- Actual spending: $160.
- Result: Actual spending alert.

### Forecasted Alerts

Forecasted alerts are triggered when AWS predicts that spending will cross a configured threshold by the end of the budget period.

Example:

- Monthly budget: $200.
- Current spending: $120.
- Forecasted month-end spending: $230.
- Alert threshold: 100%.
- Result: Forecasted spending alert.

Although actual spending has not reached $200, AWS Budgets can notify the organization about the potential budget overrun.

### Actual vs Forecasted Alerts

| Feature | Actual Alert | Forecasted Alert |
|---------|--------------|------------------|
| Based On | Recorded spending | Predicted spending |
| Purpose | Identify an existing threshold breach | Identify a potential future breach |
| Approach | Reactive | Proactive |
| Example | Actual spending reaches $200 | Spending is forecasted to exceed $200 |

Forecasts are estimates based on available historical data and are not guaranteed future charges.

## 6. AWS Budget Templates

AWS Budgets provides predefined templates with recommended configurations to simplify budget creation.

| Template | Purpose |
|----------|---------|
| Zero Spend Budget | Notifies users when spending exceeds $0.01. |
| Monthly Cost Budget | Monitors monthly spending and provides configured actual or forecasted alerts. |
| Daily Savings Plans Coverage Budget | Notifies users when Savings Plans coverage falls below a defined target. |
| Daily Reservation Utilization Budget | Notifies users when reservation utilization falls below a defined target. |

### Zero Spend Budget

A Zero Spend Budget is particularly useful for:

- New AWS accounts.
- AWS learning environments.
- Free Tier experimentation.
- Accounts intended to have minimal or no expenditure.

A Zero Spend Budget does not prevent charges. It only provides notifications based on available billing data.

### Customized Budgets

Customized budgets provide greater control over:

- Budget type.
- Budget amount.
- Monitoring period.
- Cost and usage filters.
- Notification thresholds.
- Notification recipients.
- Supported budget actions.

## 7. Budget Periods and Scope

AWS Budgets supports different monitoring periods depending on the selected budget type.

Common budget periods include:

- Daily.
- Monthly.
- Quarterly.
- Annually.

### Budget Scope

Organizations can create budgets for an entire AWS account or restrict them using supported filters.

| Filter | Example |
|--------|---------|
| Service | Amazon EC2 |
| Linked Account | Development account |
| Region | Europe (London) |
| Cost Allocation Tag | Application: RitualRoast |
| Cost Category | Engineering Department |
| Usage Type | Selected compute usage |

Cost allocation tags must be activated and available in billing data before they can be used for applicable cost tracking.

AWS Organizations management accounts can create budgets to monitor consolidated spending or selected member accounts.

## 8. AWS Budgets Actions

By default, AWS Budgets monitors costs and sends notifications. It does not automatically stop resources when a budget is exceeded.

AWS Budgets Actions provides additional capabilities to execute supported actions when configured thresholds are reached.

### Supported Budget Actions

| Action | Purpose |
|--------|---------|
| Apply IAM Policy | Restrict selected AWS operations for specified IAM identities. |
| Apply Service Control Policy (SCP) | Restrict supported operations within selected AWS Organizations accounts or organizational units. |
| Stop EC2 Instances | Stop selected supported EC2 instances. |
| Stop RDS Instances | Stop selected supported RDS instances. |

Budget actions can be configured to execute automatically or require manual approval.

### Example – Restrict Development Resource Creation

```mermaid
flowchart TD
    A[Development Account Budget] --> B[Budget Threshold Reached]
    B --> C[Notify Cloud Operations]
    B --> D[Configured Budget Action]
    D --> E[Apply Restrictive IAM Policy]
    E --> F[Prevent Selected New Resource Creation]
    C --> G[Investigate Existing Resources]
```

An organization could configure a budget action that restricts developers from launching additional EC2 instances after a specified budget threshold is reached.

### Important Considerations

- Budget actions require appropriate IAM permissions.
- SCP-based actions require applicable AWS Organizations configurations.
- Actions must be explicitly configured.
- Existing resources may continue generating charges.
- Stopped resources may still incur storage and other associated charges.
- Automatic actions should be carefully evaluated before use in production environments.

AWS Budgets is not a guaranteed hard spending limit.

## 9. AWS Management Console Demonstration

The following steps summarize the AWS Budgets demonstration covered in the course.

### Step 1 – Access AWS Budgets

1. Sign in to the AWS Management Console.
2. Navigate to Billing and Cost Management.
3. Locate Budgets and Planning.
4. Select Budgets.

### Step 2 – Create a Budget

1. Select Create budget.
2. Choose a template or customized budget.
3. Select Monthly cost budget.
4. Enter the budget name.
5. Enter the budget amount.
6. Define the notification recipients.
7. Configure the applicable budget scope.
8. Review the configuration.
9. Create the budget.

### Example Configuration

| Parameter | Value |
|-----------|-------|
| Budget Name | Monthly-AWS-Cost-Budget |
| Budget Type | Cost Budget |
| Budget Period | Monthly |
| Budget Amount | $100 |
| Budget Scope | All AWS Services |
| Actual Alert | 80% |
| Forecasted Alert | 100% |
| Notification Method | Email |

The configuration above is an illustrative example based on the course demonstration.

### Step 3 – Monitor the Budget

The AWS Budgets dashboard displays information such as:

- Budgeted amount.
- Actual spending.
- Forecasted spending.
- Alert threshold status.
- Historical spending.

### Course Demonstration Results

| Metric | Value |
|--------|-------|
| Monthly Budget | $100.00 |
| Actual Spending | $10.47 |
| Forecasted Spending | $68.02 |
| Actual Budget Consumption | 10.47% |
| Forecasted Budget Consumption | 68.02% |
| Remaining Budget Based on Actual Spending | $89.53 |
| Forecasted Remaining Budget | $31.98 |

Both actual and forecasted spending are below the configured monthly budget.

These values are from the instructor's demonstration and do not represent the current learner's AWS account.

## 10. Real-World Example – Ritual Roast Cost Management

Consider Ritual Roast operating development, testing, and production environments across multiple AWS accounts.

The organization wants to monitor cloud expenditure independently for each environment.

### Illustrative Budget Configuration

| Budget Name | Scope | Monthly Budget |
|-------------|-------|----------------|
| Organization-Monthly-Budget | All AWS Accounts | $1,000 |
| Development-Budget | Development Account | $200 |
| Testing-Budget | Testing Account | $150 |
| Production-Budget | Production Account | $500 |
| ECS-Budget | ECS Service | $250 |
| RDS-Budget | RDS Service | $150 |

These budgets may overlap. Service-specific budgets are not necessarily additional allocations beyond the organization-wide budget.

### Cost Management Architecture

```mermaid
flowchart TD
    A[AWS Organizations Management Account] --> B[Development Account]
    A --> C[Testing Account]
    A --> D[Production Account]

    B --> E[AWS Budgets]
    C --> E
    D --> E

    E --> F[Actual Spending Alerts]
    E --> G[Forecasted Spending Alerts]

    F --> H[Email or Amazon SNS]
    G --> H

    H --> I[Cloud Operations Team]
    I --> J[AWS Cost Explorer]
    J --> K[Investigate and Optimize Resources]
```

### Operational Workflow

1. AWS Budgets monitors spending across the configured environments.
2. The development account reaches its 80% spending threshold.
3. AWS Budgets sends a notification.
4. The Cloud Operations team investigates using AWS Cost Explorer.
5. The team identifies unnecessary or oversized resources.
6. Approved cost optimization changes are implemented.
7. AWS Budgets continues monitoring expenditure.

AWS Budgets identifies budget threshold breaches, while Cost Explorer helps investigate the underlying spending.

## 11. AWS Budgets vs Other Cost Management Tools

| AWS Service | Primary Purpose | Example |
|-------------|-----------------|---------|
| AWS Budgets | Monitor spending and usage against defined targets. | Alert when monthly spending reaches $200. |
| AWS Cost Explorer | Analyze and forecast costs and usage. | Identify the most expensive AWS service. |
| AWS Cost Anomaly Detection | Detect unusual spending using machine learning. | Detect an unexpected increase in ECS costs. |
| AWS Data Exports / CUR | Provide detailed billing and usage records. | Generate enterprise financial reports. |
| AWS Pricing Calculator | Estimate infrastructure costs before deployment. | Estimate the monthly cost of a proposed architecture. |
| AWS Compute Optimizer | Provide supported resource optimization recommendations. | Identify oversized EC2 instances. |

These services complement each other and support different aspects of cloud financial management.

## 12. Pricing and Operational Considerations

Standard AWS Budgets monitoring and notifications are available without an additional AWS Budgets charge.

Additional charges may apply to certain budget action configurations, scheduled budget reports, and integrated services.

### Important Limitations

- Billing and usage information is not updated in real time.
- Notifications may be delayed.
- Spending may continue increasing before a notification is received.
- Forecasts depend on available historical data.
- Budgets do not automatically prevent all additional spending.
- Budget actions only affect explicitly configured and supported resources or permissions.

Review current AWS pricing and service limitations before implementing automated budget controls.

## Key Points for the AWS Certification Exam

- AWS Budgets helps organizations plan, track, and control AWS spending and usage.
- It supports Cost, Usage, Reservation, and Savings Plans budgets.
- Cost budgets monitor monetary expenditure.
- Usage budgets monitor resource consumption.
- Reservation budgets monitor Reserved Instance utilization and coverage.
- Savings Plans budgets monitor Savings Plans utilization and coverage.
- Actual alerts are based on recorded spending or usage.
- Forecasted alerts identify potential future threshold breaches.
- Notifications can be delivered through email or Amazon SNS.
- Zero Spend Budgets help monitor unexpected charges in low-cost environments.
- AWS Budgets supports predefined templates and customized budgets.
- Budget actions can apply IAM policies, SCPs, or stop selected supported resources.
- AWS Budgets does not provide a guaranteed hard spending limit.
- AWS Cost Explorer analyzes spending, while AWS Budgets monitors spending against defined targets.
- AWS Cost Anomaly Detection identifies unusual spending patterns using machine learning.

## Best Practices

- Configure budgets immediately after creating an AWS account.
- Create separate budgets for development, testing, and production.
- Configure multiple alert thresholds.
- Use both actual and forecasted spending alerts.
- Activate relevant cost allocation tags.
- Monitor Reserved Instance and Savings Plans utilization.
- Investigate budget alerts using AWS Cost Explorer.
- Configure budget actions carefully.
- Avoid automatically stopping critical production resources.
- Remove unused resources after completing AWS labs.
- Review budget amounts periodically as business requirements change.
- Combine AWS Budgets with Cost Anomaly Detection for proactive cost management.

## References

- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
- [Managing Costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Creating an AWS Budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)
- [AWS Budgets Actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)
- [AWS Cost Management Pricing](https://aws.amazon.com/aws-cost-management/pricing/)
- [AWS Well-Architected Framework – Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
