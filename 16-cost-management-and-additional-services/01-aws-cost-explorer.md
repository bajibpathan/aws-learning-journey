# AWS Cost Explorer

## 1. What is AWS Cost Explorer?

AWS Cost Explorer is a cost management and visualization tool available within AWS Billing and Cost Management that enables organizations to view, analyze, understand, and forecast their AWS costs and usage.

It provides interactive graphs, reports, filters, and grouping options to help organizations understand how their AWS budget is being consumed.

Cost management is a shared responsibility across Solutions Architects, Developers, Cloud Engineers, DevOps Engineers, and Cloud Operations teams.

### Key Benefits

- Visualize historical AWS costs and usage.
- Identify services consuming the most budget.
- Analyze costs across multiple AWS accounts.
- Identify spending across AWS Regions.
- Analyze historical spending patterns.
- Forecast future AWS costs.
- Analyze Reserved Instance utilization and coverage.
- Access cost-saving recommendations.
- Export cost and usage reports.
- Investigate unexpected increases in spending.

## 2. AWS Cost Explorer Capabilities

| Capability | Description |
|------------|-------------|
| Cost Visualization | Displays AWS costs through interactive graphs and tables. |
| Historical Analysis | Provides access to up to 13 months of historical cost and usage data by default. |
| Cost Forecasting | Forecasts future costs for up to 12 months based on historical spending patterns. |
| Filtering | Restricts cost analysis to selected services, accounts, Regions, or other attributes. |
| Grouping | Breaks down costs into different categories. |
| Reserved Instance Reports | Analyzes Reserved Instance utilization and coverage. |
| Savings Plans Reports | Analyzes Savings Plans utilization and coverage. |
| Recommendations | Provides applicable commitment-based cost-saving recommendations. |
| Report Export | Downloads the displayed cost and usage breakdown in CSV format. |
| Custom Reports | Saves frequently used cost analysis configurations. |

Additional historical data and granular reporting options may be available through Cost Management preferences.

## 3. Cost Visualization

AWS Cost Explorer provides graphical representations of AWS spending over a selected period.

Organizations can use these visualizations to identify:

- Monthly spending trends.
- Services contributing the most to overall costs.
- Unexpected increases in spending.
- Differences between development and production costs.
- Cost distribution across AWS Regions.
- Changes in infrastructure consumption.

### Illustrative Monthly Cost Breakdown

| Month | EC2 | ECS | RDS | S3 | Other | Total |
|-------|-----|-----|-----|----|-------|-------|
| April | $35 | $20 | $15 | $5 | $10 | $85 |
| May | $45 | $30 | $20 | $5 | $10 | $110 |
| June | $50 | $40 | $25 | $10 | $15 | $140 |
| July | $55 | $60 | $30 | $10 | $15 | $170 |
| August | $65 | $220 | $45 | $10 | $20 | $360 |
| September | $40 | $35 | $20 | $5 | $10 | $110 |

In this illustrative example, Amazon ECS accounts for the largest portion of AWS spending during August.

A Cloud Engineer can investigate the increase by examining the underlying container workloads, compute resources, networking components, and associated services.

The individual service amounts are illustrative rather than actual billing data from the course demonstration.

## 4. Cost Explorer Reporting Parameters

AWS Cost Explorer provides reporting parameters that enable users to customize their cost analysis.

### Time Range

Defines the period for which costs and usage should be analyzed.

Examples:

- Current month.
- Previous month.
- Last three months.
- Last six months.
- Last twelve months.
- Custom date range.

### Granularity

Defines how cost and usage data is aggregated over time.

| Granularity | Description |
|-------------|-------------|
| Monthly | Displays aggregated monthly costs. |
| Daily | Displays daily costs and usage. |
| Hourly | Provides more granular analysis for supported data and configurations. |

Hourly and resource-level data may require additional configuration and incur additional charges.

### Dimensions

Dimensions represent attributes used to categorize AWS costs and usage.

| Dimension | Purpose |
|-----------|---------|
| Service | Analyze spending by AWS service. |
| Linked Account | Analyze spending by AWS account. |
| Region | Analyze spending by AWS Region. |
| Availability Zone | Analyze costs associated with Availability Zones where applicable. |
| Instance Type | Analyze spending by compute instance type. |
| Usage Type | Identify specific resource consumption categories. |
| Operation | Analyze costs associated with supported operations. |
| Purchase Option | Analyze costs by purchasing model. |
| Charge Type | Identify usage charges, credits, refunds, and other charges. |

Cost allocation tags and AWS Cost Categories can also be used to organize and analyze costs.

## 5. Filtering vs Grouping

Filtering and grouping are two important Cost Explorer capabilities.

### Filtering

Filtering restricts the displayed cost and usage data to selected attributes.

For example:

- Service: Amazon EC2.
- Region: Europe (London).
- Linked Account: Development.

The resulting report displays costs matching the selected criteria.

### Grouping

Grouping divides the selected cost and usage data into categories.

For example, grouping by Service displays the contribution of each AWS service to the total cost.

Grouping by Linked Account displays the cost contribution of each AWS account.

### Filtering vs Grouping Comparison

| Feature | Filtering | Grouping |
|---------|-----------|----------|
| Purpose | Restricts the displayed data. | Categorizes the displayed data. |
| Example | Display only EC2 costs. | Break down costs by Region. |
| Result | Selected subset of costs. | Categorized cost breakdown. |

### Combined Example

A Cloud Engineer wants to identify which AWS Region generates the highest EC2 costs within the development account.

The following configuration can be used:

| Parameter | Configuration |
|-----------|---------------|
| Time Range | Last six months |
| Granularity | Monthly |
| Service Filter | EC2 - Instances |
| Linked Account Filter | Development |
| Group By | Region |

This provides a regional breakdown of EC2 instance costs within the development account.

Other EC2-related charges, such as EBS and certain networking charges, may appear under separate billing categories.

## 6. Cost Management Across Multiple AWS Accounts

AWS Cost Explorer integrates with AWS Organizations to provide centralized cost visibility across member accounts.

The AWS Organizations management account can analyze consolidated costs and usage across the organization, subject to appropriate permissions and billing configurations.

### Example – Multi-Account AWS Organization

```mermaid
flowchart TD
    A[AWS Organizations Management Account] --> B[Development Account]
    A --> C[Testing Account]
    A --> D[Production Account]
    A --> E[Security Account]
    A --> F[Log Archive Account]

    B --> G[Consolidated Billing]
    C --> G
    D --> G
    E --> G
    F --> G

    G --> H[AWS Cost Explorer]
    H --> I[Centralized Cost Analysis]
```

### Illustrative Account-Level Cost Breakdown

| AWS Account | Monthly Cost |
|-------------|-------------|
| Development | $220 |
| Testing | $45 |
| Production | $75 |
| Security | $10 |
| Log Archive | $5 |
| Management | $5 |
| Total | $360 |

In this example, the development account consumes the largest portion of the organization's AWS budget.

The Cloud Operations team can investigate whether the spending is associated with:

- Development and testing activities.
- Unused infrastructure.
- Oversized compute resources.
- Persistent development environments.
- Unnecessary NAT Gateways or load balancers.
- Resources that were not deleted after testing.

### Benefits of Centralized Cost Management

- Provides organization-wide cost visibility.
- Identifies high-spending AWS accounts.
- Supports departmental cost allocation.
- Improves financial governance.
- Helps identify cost optimization opportunities.
- Supports centralized infrastructure cost reporting.

## 7. Cost Allocation Tags

Cost allocation tags enable organizations to categorize AWS spending according to business requirements.

### Example Resource Tags

| Tag Key | Example Value |
|---------|---------------|
| Environment | Development |
| Application | RitualRoast |
| Project | CloudMigration |
| Owner | CloudOperations |
| CostCenter | IT-1001 |
| Department | Engineering |

For example, an organization can group costs using the `Environment` tag to compare development, testing, and production spending.

### Important Considerations

- Resources must support tagging.
- Relevant cost allocation tags must be activated in AWS Billing and Cost Management.
- Tagging standards should be consistently applied across accounts.
- Tag activation and billing data availability may take time.
- Not every AWS charge can be attributed to an individual resource tag.

AWS Cost Categories can additionally group costs according to business-defined rules.

## 8. Cost Forecasting

AWS Cost Explorer uses historical cost and usage patterns to forecast future AWS spending.

Forecasting helps organizations estimate future infrastructure expenses and plan their budgets.

### Illustrative Cost Forecast

| Month | Cost | Cost Type |
|-------|------|-----------|
| April | $85 | Actual |
| May | $110 | Actual |
| June | $140 | Actual |
| July | $170 | Actual |
| August | $360 | Actual |
| September | $110 | Actual |
| October | $145 | Forecast |
| November | $155 | Forecast |
| December | $165 | Forecast |

### Benefits of Cost Forecasting

- Estimate future AWS expenses.
- Support infrastructure budget planning.
- Identify potential budget overruns.
- Evaluate historical spending trends.
- Support financial decision-making.

Cost forecasts are estimates rather than guaranteed future charges.

Forecast accuracy depends on historical data availability, spending consistency, and future changes in resource consumption.

## 9. AWS Cost Metrics

Cost Explorer supports different cost metrics to help organizations understand AWS spending from different financial perspectives.

| Cost Metric | Description |
|-------------|-------------|
| Unblended Cost | Costs based on individual usage charges and applicable rates before organization-wide averaging. |
| Blended Cost | Costs calculated using averaged rates across applicable consolidated billing usage. |
| Amortized Cost | Distributes applicable upfront and recurring commitment costs across the commitment period. |
| Net Unblended Cost | Unblended costs after applicable discounts. |
| Net Amortized Cost | Amortized costs after applicable discounts. |

### Example – Amortized Cost

Assume an organization purchases a one-year commitment with an upfront payment of $1,200.

For a simplified illustration:

- Upfront payment: $1,200.
- Commitment period: 12 months.
- Monthly amortized upfront cost: $100.

Amortized cost reporting helps organizations understand the effective cost of commitment-based resources over time instead of concentrating the entire upfront payment in the purchase month.

## 10. Reserved Instance Reports

AWS Cost Explorer provides reports to help organizations understand their Reserved Instance usage.

Reserved Instances provide discounted pricing for eligible workloads in exchange for a specified commitment.

### Reserved Instance Utilization

Reserved Instance utilization measures how much of the purchased reservation benefit is being used.

For example:

| Parameter | Value |
|-----------|-------|
| Purchased Reserved Instance Hours | 100 hours |
| Utilized Reserved Instance Hours | 80 hours |
| Unused Reserved Instance Hours | 20 hours |
| Utilization | 80% |

Low utilization may indicate that the organization has purchased more reservation capacity than its workloads require.

### Reserved Instance Coverage

Reserved Instance coverage measures how much eligible usage is covered by Reserved Instance benefits.

For example:

| Parameter | Value |
|-----------|-------|
| Total Eligible Instance Usage | 200 hours |
| Usage Covered by Reserved Instances | 150 hours |
| Usage Not Covered | 50 hours |
| Coverage | 75% |

Low coverage may indicate an opportunity to evaluate additional commitments for predictable workloads.

### Utilization vs Coverage

| Feature | Utilization | Coverage |
|---------|-------------|----------|
| Primary Question | Are purchased reservations being used? | How much eligible usage is covered? |
| Focus | Existing commitments | Eligible workload consumption |
| Low Percentage Indicates | Potential unused commitments | Potential uncovered usage |
| Optimization Objective | Reduce unused commitments | Optimize eligible On-Demand spending |

## 11. Reserved Instance and Savings Plans Recommendations

AWS Cost Explorer analyzes historical usage patterns to provide applicable Reserved Instance and Savings Plans purchase recommendations.

Recommendations can help organizations identify opportunities to reduce costs compared with eligible On-Demand usage.

### Factors to Consider

- Historical resource usage.
- Workload stability.
- Expected future infrastructure requirements.
- Commitment duration.
- Payment options.
- Potential cost savings.
- Application migration or modernization plans.

### Reserved Instances vs Savings Plans

| Feature | Reserved Instances | Savings Plans |
|---------|-------------------|---------------|
| Commitment | Eligible reservation configuration | Consistent spending commitment per hour |
| Typical Duration | One or three years | One or three years |
| Flexibility | Depends on service and reservation type | Depends on Savings Plan type |
| Suitable Workload | Predictable eligible resource usage | Predictable eligible compute or service spending |

Recommendations should be evaluated against future workload requirements before purchasing commitments.

A recommendation based on historical usage does not guarantee future savings.

## 12. AWS Cost Anomaly Detection

AWS Cost Anomaly Detection is a cost management capability that uses machine learning to identify unusual AWS spending patterns.

It analyzes historical spending behavior to establish expected spending patterns and detects deviations that may indicate unexpected resource consumption.

### How Cost Anomaly Detection Works

```mermaid
flowchart TD
    A[AWS Cost and Usage Data] --> B[Machine Learning Analysis]
    B --> C[Expected Spending Pattern]
    A --> D[Actual Spending]

    C --> E[Compare Expected and Actual Costs]
    D --> E

    E --> F{Unusual Spending Detected?}
    F -->|No| G[Continue Monitoring]
    F -->|Yes| H[Identify Cost Impact and Potential Root Cause]
    H --> I[Alert Subscription]
    I --> J[Email or Amazon SNS]
    J --> K[Cloud Operations Investigation]
```

### Key Components

| Component | Description |
|-----------|-------------|
| Cost Monitor | Defines the scope of spending to monitor. |
| Anomaly Detection | Identifies unusual spending using machine learning. |
| Anomaly Details | Provides estimated cost impact and potential root cause information. |
| Alert Subscription | Defines notification preferences and thresholds. |

### Cost Monitor Types

- AWS services.
- Linked AWS accounts.
- Cost allocation tags.
- AWS Cost Categories.

### Example – Unexpected ECS Spending

Assume the expected daily ECS cost is $20.

| Parameter | Value |
|-----------|-------|
| Expected Cost | $20 |
| Actual Cost | $140 |
| Estimated Cost Impact | $120 |
| Percentage Increase | 600% |

AWS Cost Anomaly Detection may identify this deviation as an anomaly.

If the anomaly satisfies the configured alert subscription conditions, AWS sends a notification.

The Cloud Operations team can investigate the affected account, service, Region, and usage type to identify the potential cause.

### Important Considerations

- Cost Anomaly Detection uses machine learning rather than relying solely on fixed spending thresholds.
- Alert thresholds determine when detected anomalies generate notifications.
- Default monitor and subscription configurations may depend on account eligibility and setup.
- Cost Anomaly Detection is not an instantaneous monitoring service because it depends on available billing data.
- It does not automatically stop or delete AWS resources.
- Detected anomalies require investigation to determine whether spending is legitimate or unexpected.

## 13. Cost Explorer vs AWS Cost Anomaly Detection vs AWS Budgets

| Feature | AWS Cost Explorer | AWS Cost Anomaly Detection | AWS Budgets |
|---------|-------------------|----------------------------|-------------|
| Primary Purpose | Analyze and forecast costs | Detect unusual spending | Track spending against defined budgets |
| Approach | Historical reporting and analysis | Machine learning-based anomaly detection | User-defined budget thresholds |
| Historical Cost Analysis | Yes | Used for anomaly detection | Supports budget tracking |
| Cost Forecasting | Yes | Estimates expected spending | Supports forecasted budget alerts |
| Notifications | Not its primary purpose | Configured anomaly alerts | Configured budget alerts |
| Typical Use Case | Identify the most expensive AWS service | Detect an unexpected increase in ECS spending | Receive an alert when spending reaches a budget threshold |

These services complement each other and can be used together for effective AWS cost management.

## 14. Exporting Cost and Usage Data

AWS Cost Explorer allows users to download the displayed cost and usage report in CSV format.

Exported reports can be used for:

- Financial analysis.
- Microsoft Excel reporting.
- Power BI dashboards.
- Departmental cost allocation.
- Monthly cost reviews.
- Custom cost analysis using Python.

### Cost Explorer CSV vs AWS Cost and Usage Reports

| Feature | Cost Explorer CSV Export | AWS Data Exports / CUR 2.0 |
|---------|--------------------------|-----------------------------|
| Purpose | Export the selected Cost Explorer report | Provide detailed billing and usage datasets |
| Granularity | Based on selected reporting parameters | Detailed billing line items |
| Delivery | Manual CSV download | Configured delivery to Amazon S3 |
| Automation | Limited through manual export; APIs available separately | Supports recurring automated exports |
| Typical Use Case | Quick cost analysis | Enterprise financial reporting and detailed cost analytics |

A Cost Explorer CSV export does not necessarily contain every individual resource or billing line item.

AWS Data Exports and Cost and Usage Reports are more appropriate when detailed billing records are required.

## 15. AWS Management Console Demonstration

The following steps summarize the Cost Explorer demonstration covered in the course.

### Step 1 – Access AWS Cost Explorer

1. Sign in to the AWS Management Console.
2. Navigate to Billing and Cost Management.
3. Select Cost Explorer.
4. Enable Cost Explorer if required.
5. Select the desired reporting period.

### Step 2 – Analyze Costs by Service

1. Select a six-month reporting period.
2. Set granularity to Monthly.
3. Select Service under Group By.
4. Review the stacked cost graph.
5. Identify the service consuming the largest portion of the budget.

In the course demonstration, Amazon ECS accounted for the largest portion of spending during August 2025.

### Step 3 – Analyze Costs by Linked Account

1. Change the grouping dimension to Linked Account.
2. Select the applicable AWS accounts.
3. Apply the reporting configuration.
4. Compare spending across accounts.

The instructor identified the development account as the highest-spending account during the demonstrated period.

### Step 4 – Analyze Costs by Region

1. Change the grouping dimension to Region.
2. Review the regional cost distribution.
3. Identify the Region contributing the highest cost.

The Europe (London) Region accounted for the largest portion of regional spending in the course demonstration.

### Step 5 – Analyze a Specific AWS Service

1. Select Service under Filters.
2. Select EC2 - Instances.
3. Apply the filter.
4. Group the results by Region.
5. Review EC2 instance spending across Regions.

### Step 6 – Export the Report

1. Review the selected reporting parameters.
2. Select the CSV download option.
3. Download the cost and usage report.
4. Analyze the exported data using an appropriate reporting tool.

## 16. Real-World Example – Ritual Roast AWS Cost Analysis

Consider the Ritual Roast application deployed using multiple AWS architectural approaches.

### Infrastructure Components

| Architecture | Potential Cost Components |
|--------------|---------------------------|
| Three-Tier Architecture | EC2, ALB, NAT Gateway, EBS, RDS |
| Containerized Architecture | ECS Fargate, ALB, NAT Gateway, ECR, RDS |
| Serverless Architecture | Lambda, API Gateway, DynamoDB, S3, CloudFront |

AWS Cost Explorer can help the Cloud Operations team compare spending across these architectures.

### Example Investigation

The monthly cost of the containerized application has increased unexpectedly.

The Cloud Engineer performs the following analysis:

1. Open AWS Cost Explorer.
2. Filter by the RitualRoast application cost allocation tag.
3. Select the previous three months.
4. Group costs by Service.
5. Identify the services contributing to the increase.
6. Filter by the affected service.
7. Group by Usage Type or Region.
8. Investigate the associated infrastructure resources.
9. Identify potential cost optimization opportunities.
10. Monitor spending after implementing approved changes.

### Potential Cost Optimization Opportunities

| Resource | Potential Optimization |
|----------|------------------------|
| EC2 | Rightsize underutilized instances. |
| ECS Fargate | Optimize task CPU, memory, and desired task count. |
| RDS | Review instance sizing and database utilization. |
| NAT Gateway | Review architecture and data processing charges. |
| Load Balancer | Identify unused load balancers. |
| EBS | Identify unattached volumes and unnecessary snapshots. |
| S3 | Implement appropriate lifecycle policies. |
| CloudWatch | Configure appropriate log retention periods. |
| Public IPv4 Addresses | Identify unnecessary allocated addresses. |

Serverless architectures can reduce idle infrastructure costs for suitable workloads. However, they are not automatically cheaper for every workload.

Architecture decisions should consider cost, performance, availability, security, and operational requirements.

## 17. Common Cost Explorer APIs

AWS Cost Explorer provides APIs for programmatic cost and usage analysis.

| API Operation | Purpose |
|---------------|---------|
| `GetCostAndUsage` | Retrieves historical cost and usage data. |
| `GetCostForecast` | Retrieves forecasted AWS costs. |
| `GetUsageForecast` | Retrieves forecasted usage. |
| `GetDimensionValues` | Retrieves available dimension values. |
| `GetTags` | Retrieves available cost allocation tag values. |
| `GetReservationUtilization` | Retrieves Reserved Instance utilization data. |
| `GetReservationCoverage` | Retrieves Reserved Instance coverage data. |
| `GetReservationPurchaseRecommendation` | Retrieves Reserved Instance recommendations. |
| `GetSavingsPlansUtilization` | Retrieves Savings Plans utilization data. |
| `GetSavingsPlansCoverage` | Retrieves Savings Plans coverage data. |
| `GetAnomalies` | Retrieves detected cost anomalies. |

### Example – Retrieve Monthly AWS Costs by Service

```bash
aws ce get-cost-and-usage \
    --time-period Start=2025-08-01,End=2025-09-01 \
    --granularity MONTHLY \
    --metrics UnblendedCost \
    --group-by Type=DIMENSION,Key=SERVICE \
    --region us-east-1
```

The command retrieves AWS costs grouped by service for August 2025.

The start date is inclusive, and the end date is exclusive.

The command requires appropriate IAM permissions, including `ce:GetCostAndUsage`.

Cost Explorer APIs can be integrated with Python automation, custom dashboards, and financial reporting workflows.

## 18. Security and Access Management

AWS billing and cost information may contain sensitive organizational financial data.

### Recommended Security Controls

- Apply least-privilege IAM permissions.
- Enable appropriate IAM access to Billing and Cost Management.
- Restrict access to organization-wide financial information.
- Provide read-only cost access to engineering teams where appropriate.
- Restrict permissions to purchase Reserved Instances and Savings Plans.
- Protect exported billing reports.
- Apply appropriate access controls to billing data stored in Amazon S3.

The AWS Organizations management account can provide centralized cost visibility, while member account access depends on applicable billing preferences and permissions.

## 19. Pricing Considerations

The AWS Cost Explorer console provides standard cost analysis capabilities without an additional console usage charge.

Additional charges may apply to:

- Cost Explorer API requests.
- Optional granular cost and usage data.
- Associated storage and analytics services.
- Custom financial reporting infrastructure.

AWS Cost Anomaly Detection itself is available without an additional service charge, although integrated notification or other services may incur applicable charges.

Review current AWS pricing before implementing automated cost reporting workflows.

## Key Points for the AWS Certification Exam

- AWS Cost Explorer visualizes and analyzes AWS costs and usage.
- It provides up to 13 months of historical data by default.
- It supports cost forecasting for up to 12 months.
- Costs can be filtered and grouped by service, account, Region, and other supported attributes.
- AWS Organizations management accounts can analyze consolidated organizational costs.
- Cost allocation tags support business-specific cost analysis.
- Reserved Instance utilization measures how much purchased reservation benefit is being used.
- Reserved Instance coverage measures how much eligible usage is covered by reservations.
- Cost Explorer provides applicable Reserved Instance and Savings Plans recommendations.
- AWS Cost Anomaly Detection uses machine learning to detect unusual spending.
- AWS Budgets tracks spending against defined budget thresholds.
- Cost Explorer reports can be exported in CSV format.
- AWS Data Exports and Cost and Usage Reports provide more detailed billing data.
- Cost Explorer identifies cost optimization opportunities but does not automatically modify infrastructure.
- Cost management is a shared responsibility across engineering, operations, and financial teams.

## Best Practices

- Review AWS costs regularly rather than waiting for the monthly invoice.
- Establish consistent resource tagging standards.
- Activate relevant cost allocation tags.
- Analyze development and production costs separately.
- Configure AWS Budgets and Cost Anomaly Detection.
- Investigate unexpected spending increases promptly.
- Review Reserved Instance and Savings Plans utilization.
- Evaluate future workload requirements before purchasing commitments.
- Remove unused resources after completing development and testing activities.
- Monitor costs before and after infrastructure changes.
- Automate recurring cost reports where appropriate.
- Balance cost optimization with performance, reliability, and security requirements.

## References

- [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
- [AWS Cost Explorer Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [AWS Cost Explorer API Reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/Welcome.html)
- [AWS Cost Anomaly Detection](https://aws.amazon.com/aws-cost-management/aws-cost-anomaly-detection/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
- [AWS Data Exports](https://aws.amazon.com/aws-cost-management/aws-data-exports/)
- [AWS Cost Management Pricing](https://aws.amazon.com/aws-cost-management/pricing/)
- [AWS Well-Architected Framework – Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
