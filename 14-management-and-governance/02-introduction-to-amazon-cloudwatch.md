# Introduction to Amazon CloudWatch

## 1. What is Amazon CloudWatch?

Amazon CloudWatch is a managed monitoring and observability service that collects, monitors, and analyzes metrics and logs from AWS resources, applications, and supported external environments.

CloudWatch provides operational visibility into application performance, infrastructure health, resource utilization, and availability.

It helps Solutions Architects, Cloud Engineers, SysOps Administrators, and Site Reliability Engineers (SREs) monitor and maintain reliable infrastructure.

### Monitoring Objectives

- Monitor application performance and availability.
- Identify performance bottlenecks.
- Monitor infrastructure health.
- Detect abnormal resource utilization.
- Reduce application downtime.
- Support automated scaling and recovery.
- Troubleshoot operational issues.
- Optimize infrastructure capacity and costs.

CloudWatch can also collect monitoring data from on-premises servers and workloads running in other cloud environments.

## 2. Key Features of Amazon CloudWatch

| Feature | Description |
|---------|-------------|
| CloudWatch Metrics | Collect and monitor numerical time-series data. |
| CloudWatch Logs | Collect, store, and analyze application and infrastructure logs. |
| CloudWatch Alarms | Evaluate metrics and trigger actions based on configured conditions. |
| CloudWatch Dashboards | Visualize metrics and operational information. |
| CloudWatch Agent | Collect operating system metrics and application logs. |
| Automated Actions | Integrate with SNS, EC2 actions, and Auto Scaling. |
| Custom Metrics | Publish application-specific and operating system-level metrics. |

## 3. Amazon CloudWatch Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> D[CloudWatch Metrics]
    B[EC2 and On-Premises Servers] --> C[CloudWatch Agent]

    C --> D
    C --> E[CloudWatch Logs]
    A --> E

    D --> F[CloudWatch Dashboards]
    E --> F

    D --> G[CloudWatch Alarms]

    G --> H[Amazon SNS]
    G --> I[EC2 Actions]
    G --> J[EC2 Auto Scaling]

    H --> K[Operations Team]
```

CloudWatch collects monitoring data from supported resources, organizes the data, and enables visualization, alerting, and automated operational responses.

## 4. CloudWatch Metrics

A CloudWatch metric is a time-ordered collection of numerical data points.

Each data point represents a measured value associated with a timestamp.

Examples of metrics include:

- CPU utilization.
- Memory utilization.
- Disk utilization.
- Network traffic.
- Request count.
- Application response time.
- Database connections.
- Error count.

CloudWatch metrics can be broadly categorized into:

- AWS service metrics (standard metrics).
- Custom metrics.

### Standard Metrics

Standard metrics are published by supported AWS services to CloudWatch.

For EC2 instances, default metrics primarily provide infrastructure-level visibility rather than detailed guest operating system information.

### Examples of EC2 Metrics

Namespace: `AWS/EC2`

| Metric | Description |
|--------|-------------|
| CPUUtilization | Percentage of allocated compute capacity being utilized. |
| NetworkIn | Number of bytes received through network interfaces. |
| NetworkOut | Number of bytes transmitted through network interfaces. |
| DiskReadBytes | Bytes read from instance store volumes. |
| DiskWriteBytes | Bytes written to instance store volumes. |
| DiskReadOps | Read operations performed on instance store volumes. |
| DiskWriteOps | Write operations performed on instance store volumes. |
| StatusCheckFailed | Indicates whether an instance or system status check has failed. |
| StatusCheckFailed_Instance | Indicates instance-level status check failures. |
| StatusCheckFailed_System | Indicates underlying system-level status check failures. |

### Examples of EBS Metrics

Namespace: `AWS/EBS`

| Metric | Description |
|--------|-------------|
| VolumeReadBytes | Number of bytes read from an EBS volume. |
| VolumeWriteBytes | Number of bytes written to an EBS volume. |
| VolumeReadOps | Number of read operations. |
| VolumeWriteOps | Number of write operations. |
| VolumeIdleTime | Time during which no read or write operations were submitted. |
| VolumeQueueLength | Number of pending read and write operations. |
| BurstBalance | Remaining burst credits for applicable EBS volume types. |

Metric availability depends on the volume type and underlying infrastructure.

EBS metrics provide storage performance information but do not directly report guest operating system file system utilization.

### Other AWS Service Metrics

| AWS Service | Namespace | Example Metrics |
|-------------|-----------|-----------------|
| Amazon EC2 | AWS/EC2 | CPUUtilization, NetworkIn |
| Amazon EBS | AWS/EBS | VolumeReadOps, VolumeWriteOps |
| Application Load Balancer | AWS/ApplicationELB | RequestCount, TargetResponseTime |
| Amazon RDS | AWS/RDS | CPUUtilization, FreeStorageSpace |
| Amazon ECS | AWS/ECS | CPUUtilization, MemoryUtilization |
| AWS Lambda | AWS/Lambda | Invocations, Errors, Duration |
| Amazon S3 | AWS/S3 | BucketSizeBytes, NumberOfObjects |
| Amazon DynamoDB | AWS/DynamoDB | ConsumedReadCapacityUnits, ThrottledRequests |

Metric availability and publishing frequency vary by AWS service.

## 5. CloudWatch Custom Metrics

Custom metrics are metrics published by customers to CloudWatch to monitor information that is not available through default AWS service metrics.

Custom metrics provide deeper visibility into operating systems, applications, and business processes.

### Operating System Metrics

| Category | Example Metrics |
|----------|-----------------|
| Memory | Memory utilization, used memory, available memory |
| Disk | Disk utilization, free disk space, total disk space |
| Swap | Swap utilization, available swap |
| Processes | Process count, process CPU utilization |
| Application | Request latency, transaction count, application errors |

### CloudWatch Agent Metrics

The CloudWatch Agent can collect operating system-level metrics from supported servers.

The default namespace for metrics published by the unified CloudWatch Agent is `CWAgent`.

Example Linux metrics:

| Metric | Description |
|--------|-------------|
| mem_used_percent | Percentage of memory being used. |
| mem_used | Amount of memory being used. |
| mem_available | Amount of available memory. |
| mem_total | Total system memory. |
| disk_used_percent | Percentage of file system space being used. |
| disk_free | Available file system space. |
| disk_total | Total file system capacity. |
| swap_used_percent | Percentage of swap space being used. |

### Custom Metric Publishing Methods

Custom metrics can be published using:

- CloudWatch Agent.
- AWS CLI.
- AWS SDKs.
- `PutMetricData` API.
- CloudWatch Embedded Metric Format (EMF).
- Supported third-party monitoring integrations.

The CloudWatch Agent is commonly used for operating system monitoring, but it is not mandatory for publishing all custom metrics.

### Example – Monitoring EC2 Infrastructure

```mermaid
flowchart TD
    A[EC2 Instance] --> B[Default EC2 Metrics]
    A --> C[Guest Operating System]

    B --> D[AWS/EC2 Namespace]

    C --> E[CloudWatch Agent]
    E --> F[Memory Metrics]
    E --> G[Disk Usage Metrics]
    E --> H[Process Metrics]

    F --> I[CWAgent Namespace]
    G --> I
    H --> I

    D --> J[Amazon CloudWatch]
    I --> J
```

Combining default AWS metrics with operating system-level metrics provides more comprehensive monitoring coverage.

## 6. Standard Metrics vs Custom Metrics

| Feature | Standard Metrics | Custom Metrics |
|---------|------------------|----------------|
| Published By | Supported AWS services | Customer applications, agents, or integrations |
| Primary Purpose | AWS resource monitoring | Operating system and application monitoring |
| Configuration | Automatically available for many services | Requires additional configuration |
| CloudWatch Agent Required | No | Required for agent-based collection, but not all publishing methods |
| Namespace | AWS service namespace | Customer-defined namespace or CWAgent |
| EC2 CPU Utilization | Available | Can also be collected |
| EC2 Memory Utilization | Not available by default | Available |
| EC2 File System Utilization | Not available by default | Available |
| High-Resolution Metrics | Service-dependent | Supported |
| Pricing | Service-dependent | Custom metric charges may apply |

**Important:** EC2 detailed monitoring does not automatically enable memory or file system utilization metrics.

## 7. CloudWatch Logs

Amazon CloudWatch Logs enables organizations to collect, store, monitor, and analyze log data from AWS services, applications, and infrastructure resources.

### AWS Service Logs

Supported AWS services can publish logs directly to CloudWatch Logs when configured.

Examples include:

- VPC Flow Logs.
- AWS Lambda function logs.
- Amazon RDS database logs.
- Amazon ECS container logs.
- Amazon API Gateway execution and access logs.

### Application and Operating System Logs

Logs generated within EC2 instances and external servers can be collected using the CloudWatch Agent or other supported log delivery mechanisms.

Examples include:

- Apache access logs.
- Apache error logs.
- Nginx access logs.
- Application logs.
- Linux system logs.
- Windows event logs.
- On-premises server logs.

### CloudWatch Logs Components

| Component | Description |
|-----------|-------------|
| Log Event | An individual log record containing a timestamp and message. |
| Log Stream | A sequence of log events from a particular source. |
| Log Group | A collection of related log streams sharing common configuration settings. |
| Retention Policy | Determines how long log events are retained. |
| Metric Filter | Converts matching log events into numerical CloudWatch metrics. |
| Logs Insights | Enables interactive querying and analysis of log data. |

### Example – Apache Web Server Logs

```mermaid
flowchart LR
    A[Apache Web Server] --> B[Access Logs]
    A --> C[Error Logs]

    B --> D[CloudWatch Agent]
    C --> D

    D --> E[CloudWatch Logs]
    E --> F[Logs Insights]
    E --> G[Metric Filters]
    G --> H[CloudWatch Metrics]
    H --> I[CloudWatch Alarms]
```

### Example Log Group Structure

```text
/ritual-roast/prod/apache/access
├── instance-01
└── instance-02

/ritual-roast/prod/apache/error
├── instance-01
└── instance-02
```

This structure helps operations teams centrally investigate logs across multiple application instances.

## 8. CloudWatch Alarms

CloudWatch Alarms monitor metrics and perform configured actions when specified conditions are met.

Alarms help operations teams identify abnormal resource utilization, application failures, and infrastructure performance issues.

### Alarm Types

CloudWatch supports two primary alarm types.

| Alarm Type | Description |
|------------|-------------|
| Metric Alarm | Evaluates a single metric or the result of a supported metric math expression. |
| Composite Alarm | Evaluates a logical expression based on the states of other alarms. |

### Metric Alarm

A metric alarm evaluates a metric against a configured threshold or supported anomaly detection condition.

Example:

```text
Metric: CPUUtilization
Threshold: Greater than or equal to 80%
Evaluation Duration: 15 minutes
Action: Send SNS notification
```

### Composite Alarm

A composite alarm combines the states of multiple alarms using logical expressions.

Example:

```text
ALARM(HighCPUAlarm) AND ALARM(HighMemoryAlarm)
```

In this example, the composite alarm enters the ALARM state when both underlying alarms are in the ALARM state.

Composite alarms help reduce unnecessary notifications and correlate related operational conditions.

```mermaid
flowchart TD
    A[High CPU Alarm] --> C[Composite Alarm]
    B[High Memory Alarm] --> C

    C --> D{Both Alarms Active?}
    D -->|Yes| E[Notify Operations Team]
    D -->|No| F[Continue Monitoring]
```

Composite alarms do not directly perform EC2 or Auto Scaling actions.

## 9. CloudWatch Alarm States

CloudWatch alarms can exist in one of three states.

| State | Description |
|-------|-------------|
| OK | The evaluated metric is within the configured acceptable conditions. |
| ALARM | The evaluated metric satisfies the configured alarm condition. |
| INSUFFICIENT_DATA | There is insufficient information to determine the alarm state. |

The INSUFFICIENT_DATA state can occur when:

- An alarm has recently been created.
- A monitored resource has stopped publishing metrics.
- Required metric data points are missing.
- Insufficient data is available for evaluation.

### Alarm State Transitions

```mermaid
stateDiagram-v2
    [*] --> INSUFFICIENT_DATA

    INSUFFICIENT_DATA --> OK: Acceptable metric values
    INSUFFICIENT_DATA --> ALARM: Breaching metric values

    OK --> ALARM: Alarm condition satisfied
    ALARM --> OK: Metric returns to acceptable conditions

    OK --> INSUFFICIENT_DATA: Insufficient metric data
    ALARM --> INSUFFICIENT_DATA: Insufficient metric data
```

The handling of missing data depends on the alarm configuration.

## 10. CloudWatch Alarm Evaluation

CloudWatch evaluates alarms using configurable thresholds, statistics, periods, and evaluation criteria.

| Component | Description |
|-----------|-------------|
| Metric | The metric being monitored. |
| Statistic | The aggregation applied to metric data points. |
| Threshold | The value used to evaluate the alarm condition. |
| Comparison Operator | Defines how the metric is compared against the threshold. |
| Period | The time interval used to aggregate metric data. |
| Evaluation Periods | Number of periods considered during evaluation. |
| Datapoints to Alarm | Number of breaching data points required to trigger an alarm. |
| Missing Data Treatment | Determines how missing data affects alarm evaluation. |

### Example – High CPU Utilization Alarm

Consider an EC2 instance that experiences sustained high CPU utilization.

| Configuration | Value |
|---------------|-------|
| Namespace | AWS/EC2 |
| Metric | CPUUtilization |
| Dimension | InstanceId |
| Statistic | Average |
| Threshold | 80% |
| Comparison Operator | GreaterThanOrEqualToThreshold |
| Period | 5 minutes |
| Evaluation Periods | 3 |
| Datapoints to Alarm | 3 |
| Evaluation Window | 15 minutes |
| Action | Amazon SNS notification |

### Example Metric Data

| Time | Average CPU Utilization | Condition |
|------|-------------------------|-----------|
| 08:00 | 45% | Normal |
| 08:05 | 65% | Normal |
| 08:10 | 85% | Breaching |
| 08:15 | 90% | Breaching |
| 08:20 | 92% | Breaching |
| 08:25 | 60% | Normal |

At 08:20, three consecutive five-minute data points have breached the threshold, satisfying the configured alarm condition.

Using multiple evaluation periods helps avoid triggering alarms for temporary CPU spikes.

### M out of N Evaluation

CloudWatch also supports evaluating a specified number of breaching data points within a larger evaluation window.

For example:

```text
Evaluation Periods: 5
Datapoints to Alarm: 3
```

The alarm condition is satisfied when three out of the five evaluated data points are breaching.

The breaching data points do not necessarily need to be consecutive.

## 11. CloudWatch Alarm Actions

CloudWatch metric alarms can trigger supported actions when alarm conditions are met.

| Action | Purpose |
|--------|---------|
| Amazon SNS | Send notifications to administrators or integrated systems. |
| EC2 Stop | Stop a supported EC2 instance. |
| EC2 Reboot | Reboot a supported EC2 instance. |
| EC2 Recover | Recover an eligible EC2 instance following an underlying infrastructure issue. |
| EC2 Terminate | Terminate a supported EC2 instance. |
| EC2 Auto Scaling | Trigger a configured scaling policy. |
| AWS Lambda | Invoke a configured automated response function. |

Available actions depend on the alarm type and monitored resource.

### Example – Automated EC2 Scaling

Consider a web application running on EC2 instances within an Auto Scaling group.

The average CPU utilization across the fleet remains at or above 80% for 15 minutes.

A CloudWatch alarm can trigger a configured scaling policy to increase application capacity.

```mermaid
flowchart TD
    A[EC2 Auto Scaling Group] --> B[Average CPU Utilization]
    B --> C[CloudWatch Alarm]

    C --> D{CPU Threshold Breached?}

    D -->|No| E[Maintain Current Capacity]
    D -->|Yes| F[Auto Scaling Policy]

    F --> G[Increase Desired Capacity]
    G --> H[Launch Additional EC2 Instances]
    H --> I[Register Healthy Targets with ALB]
    I --> J[Distribute Application Traffic]
    J --> A
```

The additional instances help distribute application workload and reduce average resource utilization when the application can scale horizontally.

The Auto Scaling group must have sufficient maximum capacity and a correctly configured scaling policy.

## 12. CloudWatch Dashboards

CloudWatch Dashboards provide customizable visual representations of operational metrics and monitoring information.

Dashboards help operations teams monitor multiple resources from a centralized view.

### Dashboard Capabilities

- Display metrics using graphs and numerical widgets.
- Visualize resource utilization.
- Display alarm states.
- Compare metrics across multiple resources.
- Display metrics from multiple AWS Regions.
- Visualize CloudWatch Logs Insights query results.
- Apply metric math and statistical aggregations.

### Example – Ritual Roast Application Dashboard

| Component | Metrics |
|-----------|---------|
| Application Load Balancer | RequestCount, TargetResponseTime, HTTPCode_Target_5XX_Count |
| EC2 Instances | CPUUtilization, NetworkIn, NetworkOut |
| Operating System | Memory utilization, disk utilization |
| Auto Scaling Group | GroupDesiredCapacity, GroupInServiceInstances |
| Amazon RDS | CPUUtilization, DatabaseConnections, FreeStorageSpace |
| Application Logs | Error count and relevant log query results |
| CloudWatch Alarms | Critical infrastructure and application alarm states |

Some metrics require additional monitoring configuration before they become available.

This dashboard design provides a consolidated view of application performance, infrastructure health, and operational risks.

## 13. CloudWatch Namespaces, Metrics, and Dimensions

CloudWatch organizes metric data using three fundamental concepts:

- Namespaces.
- Metrics.
- Dimensions.

```mermaid
flowchart TD
    A[Amazon CloudWatch] --> B[AWS/EC2]
    A --> C[AWS/EBS]
    A --> D[AWS/RDS]
    A --> E[CWAgent]

    B --> F[CPUUtilization]
    B --> G[NetworkIn]

    F --> H[InstanceId = instance-01]
    F --> I[InstanceId = instance-02]

    H --> J[Time-Series Data Points]
    I --> K[Time-Series Data Points]

    E --> L[mem_used_percent]
    E --> M[disk_used_percent]
```

### Namespace

A namespace is a container for CloudWatch metrics.

Namespaces logically separate metrics from different services and applications.

AWS service namespaces generally follow the format:

```text
AWS/<ServiceName>
```

Examples:

| AWS Service | Namespace |
|-------------|-----------|
| Amazon EC2 | AWS/EC2 |
| Amazon EBS | AWS/EBS |
| Amazon RDS | AWS/RDS |
| Amazon DynamoDB | AWS/DynamoDB |
| AWS Lambda | AWS/Lambda |
| Amazon S3 | AWS/S3 |
| AWS Billing | AWS/Billing |
| Application Load Balancer | AWS/ApplicationELB |

Customers can also define their own namespaces.

Example:

```text
RitualRoast/Application
RitualRoast/BusinessMetrics
CWAgent
```

Namespace names support up to 255 characters and must follow CloudWatch naming requirements.

Avoid using the reserved `AWS/` prefix for custom namespaces.

### Metric

A metric is a time-ordered collection of data points representing a measurable value.

Example:

```text
Namespace: AWS/EC2
Metric Name: CPUUtilization
Unit: Percent
```

### Example Time-Series Data

| Timestamp (UTC) | CPUUtilization |
|-----------------|----------------|
| 08:00 | 72% |
| 08:05 | 77% |
| 08:10 | 45% |
| 08:15 | 58% |
| 08:20 | 81% |

Each data point contains a timestamp and an associated metric value.

CloudWatch metrics are regional and exist in the Region where they are published.

### Dimension

A dimension is a name-value pair that forms part of a metric's identity.

Dimensions help identify the resource or category associated with metric data.

Example:

```text
Namespace: AWS/EC2
Metric: CPUUtilization
Dimension Name: InstanceId
Dimension Value: i-0123456789abcdef0
```

### Example – Monitoring Multiple EC2 Instances

| Namespace | Metric | Dimension | Value |
|-----------|--------|-----------|-------|
| AWS/EC2 | CPUUtilization | InstanceId=instance-01 | 45% |
| AWS/EC2 | CPUUtilization | InstanceId=instance-02 | 95% |
| AWS/EC2 | CPUUtilization | InstanceId=instance-03 | 35% |

Although all three instances publish CPUUtilization metrics, their dimensions distinguish the individual time series.

The operations team can identify that `instance-02` has significantly higher CPU utilization than the other instances.

### Common Dimensions

| AWS Service | Example Dimensions |
|-------------|--------------------|
| Amazon EC2 | InstanceId, InstanceType, AutoScalingGroupName |
| Amazon EBS | VolumeId |
| Amazon RDS | DBInstanceIdentifier |
| AWS Lambda | FunctionName |
| Application Load Balancer | LoadBalancer, TargetGroup, AvailabilityZone |
| Amazon DynamoDB | TableName |

Available dimension combinations depend on the service and metric.

CloudWatch supports up to 30 dimensions per metric.

Each unique combination of namespace, metric name, and dimensions identifies a distinct metric within an account and Region.

CloudWatch does not automatically aggregate custom metrics across different dimension combinations. Aggregation can be performed using supported queries or metric math.

## 14. CloudWatch Metric Statistics

CloudWatch supports statistical aggregation of metric data points over a specified period.

| Statistic | Description |
|-----------|-------------|
| Average | Arithmetic mean of the data values. |
| Minimum | Lowest recorded value. |
| Maximum | Highest recorded value. |
| Sum | Total of the recorded values. |
| SampleCount | Number of data samples. |
| p50 | Median or 50th percentile. |
| p95 | 95th percentile. |
| p99 | 99th percentile. |

Percentile statistics are particularly useful for monitoring application latency because average response times can hide slow requests.

### Example

Consider the following response time measurements:

```text
100 ms, 150 ms, 200 ms, 250 ms, 300 ms
```

| Statistic | Value |
|-----------|-------|
| Minimum | 100 ms |
| Maximum | 300 ms |
| Average | 200 ms |
| Sum | 1,000 ms |
| SampleCount | 5 |
| Median | 200 ms |

## 15. Basic Monitoring vs Detailed Monitoring

Amazon EC2 supports two primary monitoring types.

### Basic Monitoring

Basic monitoring is enabled by default for EC2 instances.

Most standard EC2 metrics are published at five-minute intervals.

Some metrics, such as status check metrics, are available at one-minute intervals even with basic monitoring.

### Detailed Monitoring

Detailed monitoring provides more frequent publication of supported EC2 metrics.

Most supported EC2 metrics are published at one-minute intervals when detailed monitoring is enabled.

Additional charges apply.

### Monitoring Comparison

| Feature | Basic Monitoring | Detailed Monitoring |
|---------|------------------|---------------------|
| Default Configuration | Enabled | Must be enabled |
| Typical EC2 Metric Frequency | 5 minutes | 1 minute |
| Additional Monitoring Charges | No additional charge for basic EC2 monitoring | Yes |
| CPU Utilization | Supported | Supported |
| Network Metrics | Supported | Supported |
| Memory Utilization | Not available by default | Not available by default |
| File System Utilization | Not available by default | Not available by default |
| Primary Use Case | General infrastructure monitoring | More responsive infrastructure monitoring |

Detailed monitoring improves the publishing frequency of supported metrics but does not introduce guest operating system metrics.

## 16. CloudWatch Metric Resolution

Metric resolution defines the granularity at which metric data can be stored and retrieved.

CloudWatch supports two metric resolutions.

### Standard-Resolution Metrics

Standard-resolution metrics have a granularity of one minute.

When publishing custom metrics using `PutMetricData`, standard resolution is represented by:

```text
StorageResolution = 60
```

### High-Resolution Metrics

High-resolution metrics support data points with one-second granularity.

When publishing high-resolution custom metrics using `PutMetricData`:

```text
StorageResolution = 1
```

High-resolution metrics are useful for:

- Monitoring latency-sensitive applications.
- Detecting short-lived performance spikes.
- Monitoring high-frequency transactions.
- Supporting faster operational responses.
- Monitoring critical application components.

High-resolution custom metrics can be retrieved using supported sub-minute periods such as 1, 5, 10, 20, and 30 seconds.

Additional charges may apply depending on publishing frequency, API usage, and alarm configuration.

## 17. Monitoring Frequency vs Metric Resolution

Monitoring frequency and metric resolution are related but different concepts.

| Concept | Description |
|---------|-------------|
| Publishing Frequency | How frequently metric data is sent to CloudWatch. |
| Metric Resolution | The granularity of the stored metric data points. |
| Period | The time interval over which CloudWatch aggregates metric data for retrieval or evaluation. |

### Monitoring Capture Matrix

| Monitoring Configuration | Typical Publishing Frequency | Available Data Granularity |
|--------------------------|------------------------------|----------------------------|
| EC2 Basic Monitoring | 5 minutes | 5-minute observations for most EC2 metrics |
| EC2 Detailed Monitoring | 1 minute | 1-minute observations |
| Standard-Resolution Custom Metrics | Customer-configured | 1 minute |
| High-Resolution Custom Metrics | Customer-configured | As low as 1 second |

### Example – EC2 Basic Monitoring

```text
08:00 → CPUUtilization: 72%
08:05 → CPUUtilization: 77%
08:10 → CPUUtilization: 45%
08:15 → CPUUtilization: 58%
```

### Example – EC2 Detailed Monitoring

```text
08:00 → CPUUtilization: 72%
08:01 → CPUUtilization: 75%
08:02 → CPUUtilization: 81%
08:03 → CPUUtilization: 79%
08:04 → CPUUtilization: 76%
```

### Example – High-Resolution Custom Metric

```text
08:00:00 → ApplicationLatency: 120 ms
08:00:01 → ApplicationLatency: 135 ms
08:00:02 → ApplicationLatency: 180 ms
08:00:03 → ApplicationLatency: 250 ms
08:00:04 → ApplicationLatency: 145 ms
```

High-resolution custom metrics can be published individually or in batches with appropriate timestamps.

Selecting a shorter graph period does not create additional data points that were never collected or published.

## 18. CloudWatch Metric Retention

CloudWatch retains metric data at different resolutions depending on the age of the data.

| Metric Period | Retention |
|---------------|-----------|
| Less than 60 seconds | 3 hours |
| 60 seconds | 15 days |
| 300 seconds (5 minutes) | 63 days |
| 3,600 seconds (1 hour) | 455 days |

CloudWatch aggregates older metric data into longer periods for historical analysis.

This enables organizations to perform both short-term troubleshooting and long-term capacity analysis.

## 19. Production Monitoring Example – Ritual Roast

Consider the three-tier web application architecture implemented as part of the Ritual Roast capstone project.

```mermaid
flowchart TD
    A[Internet Users] --> B[Application Load Balancer]
    B --> C[EC2 Web Servers]
    C --> D[Application Servers]
    D --> E[Amazon RDS]

    B -. Service Metrics .-> F[Amazon CloudWatch]
    C -. Service Metrics .-> F
    D -. Service Metrics .-> F
    E -. Service Metrics .-> F

    C --> G[CloudWatch Agent]
    D --> H[CloudWatch Agent]

    G -. OS Metrics and Logs .-> F
    H -. OS Metrics and Logs .-> F

    F --> I[Operational Dashboard]
    F --> J[CloudWatch Alarms]

    J --> K[Amazon SNS]
    J --> L[EC2 Auto Scaling]

    K --> M[Operations Team]
```

### Illustrative Monitoring Requirements

| Monitoring Requirement | Metric or Data Source | Purpose |
|------------------------|-----------------------|---------|
| Incoming web traffic | RequestCount | Monitor application demand. |
| Application latency | TargetResponseTime | Identify performance degradation. |
| Backend errors | HTTPCode_Target_5XX_Count | Identify server-side errors. |
| Target availability | HealthyHostCount | Monitor healthy backend targets. |
| Server CPU | CPUUtilization | Identify compute bottlenecks. |
| Server memory | mem_used_percent | Identify memory pressure. |
| File system capacity | disk_used_percent | Prevent disk exhaustion. |
| Database storage | FreeStorageSpace | Monitor available database storage. |
| Database connections | DatabaseConnections | Identify connection pressure. |
| Database CPU | CPUUtilization | Identify database resource constraints. |
| Application errors | CloudWatch Logs | Troubleshoot application failures. |
| Scaling capacity | GroupInServiceInstances | Monitor available application capacity. |

### Illustrative Alarm Configuration

| Alarm | Condition | Action |
|-------|-----------|--------|
| High EC2 CPU | CPU >= 80% for 15 minutes | Auto Scaling or SNS |
| High Memory Usage | Memory >= 85% for 10 minutes | SNS |
| High Disk Usage | Disk utilization >= 80% | SNS |
| High Application Latency | Average target response time >= 1 second for 5 minutes | SNS |
| Low Healthy Target Count | Healthy targets below the required minimum | SNS |
| Low Database Storage | Free storage below 10 GiB | SNS |

These thresholds are examples rather than universal production standards. Actual thresholds should be based on application baselines, workload characteristics, and service-level objectives.

## 20. CloudWatch Pricing Considerations

CloudWatch pricing depends on the monitoring features and volume of data processed.

Potential cost factors include:

- Custom metrics.
- EC2 detailed monitoring.
- CloudWatch Logs ingestion.
- CloudWatch Logs storage.
- Logs Insights query usage.
- CloudWatch alarms.
- High-resolution alarms.
- CloudWatch dashboards.
- Metric API requests.

Publishing custom metrics with many unique dimension combinations can significantly increase monitoring costs.

Log retention policies should be configured according to operational, compliance, and business requirements.

## Key Points for the AWS Certification Exam

- Amazon CloudWatch is a monitoring and observability service.
- CloudWatch collects metrics and logs from AWS resources and supported external environments.
- Standard AWS metrics are published by supported AWS services.
- EC2 memory and file system utilization are not available through default EC2 metrics.
- CloudWatch Agent can collect operating system metrics and application logs.
- Custom metrics can also be published using the PutMetricData API.
- Namespaces are containers for metrics.
- Metrics are time-ordered collections of data points.
- Dimensions are name-value pairs that identify metric time series.
- CloudWatch metrics are regional.
- EC2 basic monitoring publishes most metrics every five minutes.
- EC2 detailed monitoring publishes most supported metrics every minute.
- Detailed monitoring does not automatically enable memory or disk utilization metrics.
- Standard-resolution metrics support one-minute granularity.
- High-resolution custom metrics support one-second granularity.
- CloudWatch supports metric alarms and composite alarms.
- Alarm states are OK, ALARM, and INSUFFICIENT_DATA.
- Alarms can trigger SNS notifications, supported EC2 actions, and Auto Scaling policies.
- Composite alarms combine the states of other alarms.
- CloudWatch Dashboards provide centralized operational visualization.
- CloudWatch Logs collects and stores log data for analysis and troubleshooting.

## Best Practices

- Combine AWS service metrics with operating system and application metrics.
- Use CloudWatch Agent when guest operating system visibility is required.
- Configure meaningful alarms based on application performance baselines.
- Use multiple evaluation periods to reduce unnecessary alerts.
- Configure appropriate missing data treatment for alarms.
- Use composite alarms to correlate related operational conditions.
- Monitor application latency using percentile statistics where supported.
- Configure centralized dashboards for operational visibility.
- Establish appropriate log retention policies.
- Use consistent namespaces and dimensions.
- Avoid unnecessary high-cardinality custom metrics.
- Enable detailed or high-resolution monitoring only where required.
- Integrate alarms with operational notification and incident response workflows.
- Monitor CloudWatch usage and associated costs.

## References

- [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/)
- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch Concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [Amazon EC2 CloudWatch Metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)
- [Amazon EBS CloudWatch Metrics](https://docs.aws.amazon.com/ebs/latest/userguide/using_cloudwatch_ebs.html)
- [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [Publishing Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html)
- [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [CloudWatch Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
