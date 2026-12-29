# Amazon CloudWatch Agent

## 1. What is Amazon CloudWatch Agent?

Amazon CloudWatch Agent is a software agent that enables the collection of operating system-level metrics, application metrics, and logs from EC2 instances and supported external servers.

Default EC2 metrics provide infrastructure-level monitoring information. However, they do not provide detailed visibility into the guest operating system and applications running inside the instance.

CloudWatch Agent extends monitoring capabilities by collecting information from the operating system layer and above.

### Supported Environments

- Amazon EC2 instances.
- On-premises servers.
- Supported servers running in other cloud environments.
- Linux operating systems.
- Windows operating systems.

## 2. Why Do We Need CloudWatch Agent?

Default AWS service metrics provide visibility into infrastructure health and performance, but additional monitoring is required to understand operating system and application behavior.

| Monitoring Requirement | Default EC2 Metrics | CloudWatch Agent |
|------------------------|---------------------|------------------|
| CPU utilization | Yes | Yes |
| Network traffic | Yes | Yes |
| Instance store disk I/O | Yes | Additional OS-level metrics |
| Memory utilization | No | Yes |
| File system utilization | No | Yes |
| Swap utilization | No | Yes |
| Individual process monitoring | No | Yes |
| Apache access logs | No | Yes |
| Apache error logs | No | Yes |
| Operating system logs | No | Yes |
| Application log files | No | Yes |

CloudWatch Agent complements default AWS metrics to provide more comprehensive infrastructure and application monitoring.

## 3. CloudWatch Agent Architecture

```mermaid
flowchart TD
    subgraph EC2[Amazon EC2 Instance]
        A[Application - Apache Web Server]
        B[Guest Operating System]
        C[CloudWatch Agent]
        D[Agent Configuration JSON]

        A -->|Application Logs| C
        B -->|OS Metrics| C
        D -->|Monitoring Configuration| C
    end

    E[Default EC2 Metrics] --> F[CloudWatch Metrics]
    C -->|Custom Metrics| F
    C -->|Application and OS Logs| G[CloudWatch Logs]

    H[IAM Role] -. Permissions .-> C
    I[SSM Parameter Store] -. Configuration Retrieval .-> D

    F --> J[CloudWatch Dashboards]
    F --> K[CloudWatch Alarms]
    G --> L[CloudWatch Logs Insights]
    G --> M[Metric Filters]
    M --> F
```

### How CloudWatch Agent Works

1. Install CloudWatch Agent on the server.
2. Configure the metrics and logs that need to be collected.
3. Assign appropriate IAM permissions to the server.
4. Start CloudWatch Agent using the configuration file.
5. The agent collects operating system metrics and application logs.
6. Metrics are published to CloudWatch Metrics.
7. Logs are published to CloudWatch Logs.
8. Operations teams use dashboards, alarms, and log queries to monitor the environment.

## 4. CloudWatch Agent Requirements

The following components are required to configure CloudWatch Agent on an EC2 instance.

| Component | Purpose |
|-----------|---------|
| CloudWatch Agent | Collects and publishes metrics and logs. |
| Configuration JSON File | Defines the metrics, logs, and collection settings. |
| IAM Role | Provides permissions to publish monitoring data and retrieve configuration. |
| Network Connectivity | Enables communication with required AWS service endpoints. |
| SSM Parameter Store | Optional centralized storage for agent configuration. |

CloudWatch Agent and Systems Manager Agent (SSM Agent) are separate software agents.

CloudWatch Agent collects monitoring information, whereas SSM Agent enables Systems Manager to perform managed node operations.

## 5. CloudWatch Agent Configuration File

CloudWatch Agent uses a JSON configuration file to define its monitoring behavior.

The configuration file specifies:

- Metrics to collect.
- Metric collection intervals.
- Metric namespace.
- Metric dimensions.
- Application log file paths.
- CloudWatch log group names.
- CloudWatch log stream names.
- Additional monitoring plugins.

### Configuration File Sections

| Section | Purpose |
|---------|---------|
| `agent` | Defines general agent settings and default collection intervals. |
| `metrics` | Defines metrics, namespaces, dimensions, and collection settings. |
| `logs` | Defines log files and their CloudWatch Logs destinations. |
| `traces` | Defines supported trace collection settings, when configured. |

### Example CloudWatch Agent Configuration

The following illustrative configuration collects memory utilization, root file system utilization, and Apache access and error logs from an Amazon Linux EC2 instance.

```json
{
  "agent": {
    "metrics_collection_interval": 60
  },
  "metrics": {
    "namespace": "CWAgent",
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}"
    },
    "metrics_collected": {
      "mem": {
        "measurement": [
          "mem_used_percent"
        ],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": [
          "used_percent",
          "free",
          "total"
        ],
        "resources": [
          "/"
        ],
        "metrics_collection_interval": 60
      }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/httpd/access_log",
            "log_group_name": "/ritual-roast/apache/access",
            "log_stream_name": "{instance_id}"
          },
          {
            "file_path": "/var/log/httpd/error_log",
            "log_group_name": "/ritual-roast/apache/error",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
```

### Configuration Explanation

| Configuration | Description |
|---------------|-------------|
| `metrics_collection_interval` | Collects metrics every 60 seconds. |
| `namespace` | Publishes custom metrics under the CWAgent namespace. |
| `append_dimensions` | Associates collected metrics with the EC2 instance ID. |
| `mem` | Collects memory utilization metrics. |
| `disk` | Collects file system utilization and capacity metrics. |
| `resources` | Specifies the file systems to monitor. |
| `file_path` | Specifies the local application log file. |
| `log_group_name` | Defines the destination CloudWatch log group. |
| `log_stream_name` | Identifies the source of the log events. |

The actual log file paths depend on the operating system and application configuration.

## 6. IAM Permissions for CloudWatch Agent

CloudWatch Agent requires appropriate IAM permissions to publish metrics and logs to Amazon CloudWatch.

For EC2 instances, these permissions are generally provided through an IAM role associated with the instance.

### AWS Managed IAM Policies

| IAM Policy | Purpose |
|------------|---------|
| `CloudWatchAgentServerPolicy` | Allows the agent to publish metrics and logs and retrieve supported Parameter Store configurations. |
| `CloudWatchAgentAdminPolicy` | Provides permissions for agent administration, including storing supported configurations in Parameter Store. |
| `AmazonSSMManagedInstanceCore` | Enables Systems Manager managed node operations when SSM is used for deployment and management. |

The `CloudWatchAgentServerPolicy` is commonly attached to the EC2 instance IAM role.

The administrative policy should be restricted to identities responsible for configuring and managing the agent.

### Common IAM Permissions

| IAM Action | Purpose |
|------------|---------|
| `cloudwatch:PutMetricData` | Publishes custom metrics. |
| `logs:CreateLogGroup` | Creates CloudWatch log groups. |
| `logs:CreateLogStream` | Creates CloudWatch log streams. |
| `logs:PutLogEvents` | Publishes log events. |
| `ssm:GetParameter` | Retrieves agent configuration from Parameter Store. |
| `ssm:PutParameter` | Stores agent configuration in Parameter Store when authorized. |

The AWS managed CloudWatch Agent policies restrict their Parameter Store permissions to parameter names beginning with `AmazonCloudWatch-`.

Additional IAM permissions may be required when using different parameter naming conventions or customer managed KMS keys.

## 7. Integration with Systems Manager Parameter Store

CloudWatch Agent configuration can be stored centrally in AWS Systems Manager Parameter Store.

Instead of manually configuring the agent on every EC2 instance, administrators can create a reusable configuration and distribute it across multiple servers.

### Example Parameter

```text
Parameter Name: AmazonCloudWatch-RitualRoast-WebServer
Parameter Type: String
Parameter Value: CloudWatch Agent configuration JSON
```

### Centralized Configuration Architecture

```mermaid
flowchart TD
    A[Cloud Administrator] --> B[CloudWatch Agent Configuration JSON]
    B --> C[SSM Parameter Store]

    C -->|Retrieve Configuration| D[EC2 Instance 1]
    C -->|Retrieve Configuration| E[EC2 Instance 2]
    C -->|Retrieve Configuration| F[EC2 Instance 3]

    D --> G[CloudWatch Agent]
    E --> H[CloudWatch Agent]
    F --> I[CloudWatch Agent]

    G --> J[Amazon CloudWatch]
    H --> J
    I --> J
```

### Configuration Workflow

1. Create the CloudWatch Agent configuration file.
2. Store the configuration in Systems Manager Parameter Store.
3. Grant EC2 instances permission to retrieve the parameter.
4. Install CloudWatch Agent on the instances.
5. Retrieve and apply the configuration from Parameter Store.
6. Start the agent.
7. Publish metrics and logs to CloudWatch.

### Benefits

- Centralized monitoring configuration.
- Consistent monitoring across EC2 instances.
- Reduced manual configuration.
- Simplified deployment automation.
- Configuration versioning.
- Improved operational scalability.

Updating a configuration in Parameter Store does not automatically reload the configuration on every running agent. A deployment or configuration management process must retrieve and apply the updated configuration.

## 8. CloudWatch Agent with EC2 Auto Scaling

In production environments, applications are commonly deployed across multiple EC2 instances managed by an Auto Scaling group.

As new instances are launched, monitoring should be configured automatically.

```mermaid
flowchart TD
    A[Application Load Balancer] --> B[EC2 Auto Scaling Group]

    B --> C[EC2 Instance 1]
    B --> D[EC2 Instance 2]
    B --> E[New EC2 Instance]

    F[SSM Parameter Store] -. Agent Configuration .-> C
    F -. Agent Configuration .-> D
    F -. Agent Configuration .-> E

    C --> G[Amazon CloudWatch]
    D --> G
    E --> G

    G --> H[Centralized Metrics]
    G --> I[Centralized Logs]
    H --> J[Operational Dashboard]
    H --> K[CloudWatch Alarms]
```

CloudWatch Agent installation and configuration can be automated using:

- EC2 User Data.
- Custom AMIs.
- AWS Systems Manager.
- EC2 launch templates.
- Infrastructure automation tools.

This ensures that newly provisioned instances can participate in centralized monitoring without manual intervention.

## 9. Collecting Custom Application Logs

CloudWatch Agent can collect application log files from EC2 instances and publish them to CloudWatch Logs.

### Example – Apache Web Server

An Apache web server running on Amazon Linux commonly generates the following log files.

| Log Type | Default File Path | Purpose |
|----------|-------------------|---------|
| Access Log | `/var/log/httpd/access_log` | Records incoming HTTP requests. |
| Error Log | `/var/log/httpd/error_log` | Records server errors and diagnostic information. |

### Log Collection Architecture

```mermaid
flowchart LR
    A[Apache Web Server] --> B[Access Log File]
    A --> C[Error Log File]

    B --> D[CloudWatch Agent]
    C --> D

    D --> E[Access Log Group]
    D --> F[Error Log Group]

    E --> G[CloudWatch Logs Insights]
    F --> G

    E --> H[Metric Filters]
    F --> H

    H --> I[CloudWatch Metrics]
    I --> J[CloudWatch Alarms]
```

### Log Groups and Log Streams

A log group contains related log streams that share common configuration settings.

A log stream contains log events from an individual source.

For an application running across multiple EC2 instances, each instance can publish its logs to a separate log stream within a shared log group.

```text
CloudWatch Logs
│
├── /ritual-roast/apache/access
│   ├── i-instance-01
│   ├── i-instance-02
│   └── i-instance-03
│
└── /ritual-roast/apache/error
    ├── i-instance-01
    ├── i-instance-02
    └── i-instance-03
```

### Benefits of Centralized Application Logging

- Investigate application errors across multiple servers.
- Monitor incoming application traffic.
- Identify HTTP error responses.
- Troubleshoot application failures.
- Correlate operational events across instances.
- Retain logs independently of the EC2 instance lifecycle.
- Create metrics and alarms based on matching log events.

## 10. Creating Metrics and Alarms from Application Logs

Application logs can contain valuable operational information that is not directly available through standard AWS metrics.

CloudWatch Logs metric filters can identify specific patterns within log events and publish corresponding numerical metrics to CloudWatch.

### Example – Monitoring Apache HTTP 500 Errors

```mermaid
flowchart LR
    A[Apache Access Logs] --> B[CloudWatch Agent]
    B --> C[CloudWatch Log Group]
    C --> D[Metric Filter - HTTP 500]
    D --> E[Custom Error Count Metric]
    E --> F[CloudWatch Alarm]
    F --> G[Amazon SNS]
    G --> H[Operations Team]
```

### Illustrative Monitoring Configuration

| Configuration | Value |
|---------------|-------|
| Log Source | Apache access log |
| Filter Condition | HTTP status code 500 |
| Custom Namespace | RitualRoast/Application |
| Metric Name | HTTP500ErrorCount |
| Metric Value | 1 per matching log event |
| Alarm Condition | 10 or more matching errors within a five-minute period |
| Alarm Action | Amazon SNS notification |

This enables operations teams to detect application-level errors and receive notifications when configured thresholds are exceeded.

The metric filter must match the actual Apache log format.

## 11. Collectd Integration

### What is Collectd?

Collectd is an open-source performance monitoring daemon that collects system and application performance metrics from supported operating systems, commonly Linux.

CloudWatch Agent supports collecting metrics from collectd on Linux servers.

Collectd provides an extensible plugin architecture that enables monitoring of various operating system components and application technologies.

### Supported Monitoring Categories

- CPU utilization.
- Memory utilization.
- Disk performance.
- Network performance.
- Apache web servers.
- MySQL databases.
- Java applications.
- Other supported technologies through collectd plugins.

### Collectd Architecture

```mermaid
flowchart TD
    A[Linux Operating System] --> D[Collectd Daemon]
    B[Apache Web Server] --> D
    C[MySQL Database] --> D

    D -->|Collectd Network Protocol| E[CloudWatch Agent]

    E --> F[CloudWatch Metrics]

    F --> G[CloudWatch Dashboards]
    F --> H[CloudWatch Alarms]
```

### How Collectd Integration Works

1. Install collectd on a supported Linux server.
2. Configure the required collectd plugins.
3. Configure collectd to send metrics to the CloudWatch Agent listener.
4. Configure CloudWatch Agent to receive collectd metrics.
5. CloudWatch Agent publishes the collected metrics to CloudWatch.
6. The metrics become available for analysis, visualization, and alerting.

### Example CloudWatch Agent Configuration

```json
{
  "metrics": {
    "metrics_collected": {
      "collectd": {
        "service_address": "udp://127.0.0.1:25826",
        "collectd_security_level": "none",
        "metrics_aggregation_interval": 60
      }
    }
  }
}
```

This example uses a local UDP listener on port 25826 without collectd protocol authentication or encryption.

It is intended only to illustrate local integration. Production configurations should use appropriate authentication, encryption, and network restrictions.

Collectd must be installed and configured separately. Enabling the collectd section in CloudWatch Agent does not automatically install collectd or its plugins.

## 12. Procstat Plugin

### What is Procstat?

Procstat is a CloudWatch Agent plugin that collects performance metrics from individual operating system processes.

It enables administrators to monitor specific application processes rather than monitoring only the overall server.

Procstat supports Linux and Windows operating systems, with available metrics depending on the platform.

### Common Use Cases

- Monitor Apache web server processes.
- Monitor Nginx processes.
- Monitor Java application processes.
- Monitor Python application processes.
- Monitor database processes.
- Identify excessive process-level CPU consumption.
- Identify excessive process-level memory consumption.
- Monitor whether required application processes are running.

### Process Selection Methods

Procstat supports three primary methods for identifying processes.

| Method | Configuration | Description |
|--------|---------------|-------------|
| PID File | `pid_file` | Identifies a process using its process ID file. |
| Executable Name | `exe` | Identifies processes based on executable names. |
| Pattern Matching | `pattern` | Identifies processes using matching command-line patterns. |

### Example – Monitoring Apache Processes

```json
{
  "metrics": {
    "metrics_collected": {
      "procstat": [
        {
          "exe": "httpd",
          "measurement": [
            "cpu_usage",
            "memory_rss",
            "memory_vms",
            "num_threads"
          ],
          "metrics_collection_interval": 60
        }
      ]
    }
  }
}
```

This configuration instructs CloudWatch Agent to monitor processes matching the `httpd` executable.

### Example Procstat Metrics

| Metric | Description |
|--------|-------------|
| `procstat_cpu_usage` | CPU utilization of the monitored process. |
| `procstat_memory_rss` | Resident physical memory used by the process. |
| `procstat_memory_vms` | Virtual memory size of the process. |
| `procstat_num_threads` | Number of threads associated with the process. |
| `procstat_lookup_pid_count` | Number of processes matching the configured selection criteria on Linux. |

Metric names and availability can vary depending on the operating system and configuration.

### Procstat Architecture

```mermaid
flowchart TD
    subgraph EC2[EC2 Instance]
        A[Apache Process]
        B[Java Process]
        C[Python Process]

        A --> D[Procstat Plugin]
        B --> D
        C --> D

        D --> E[CloudWatch Agent]
    end

    E --> F[CloudWatch Metrics]
    F --> G[Process Monitoring Dashboard]
    F --> H[CloudWatch Alarms]
```

## 13. Collectd vs Procstat

| Feature | Collectd | Procstat |
|---------|----------|----------|
| Primary Purpose | General system and application performance monitoring | Individual process monitoring |
| Type | Open-source monitoring daemon | CloudWatch Agent monitoring plugin |
| CloudWatch Agent Platform Support | Linux | Linux and Windows |
| Separate Installation | Required | Included with CloudWatch Agent |
| System Metrics | Yes | Primarily process-specific metrics |
| Application Monitoring | Through supported plugins | Through process-level metrics |
| Process Selection | Depends on collectd plugins | PID file, executable name, or pattern |
| Extensibility | Extensive plugin ecosystem | Focused process monitoring |
| Example Use Case | Collect Apache or MySQL performance metrics | Monitor Apache process CPU and memory utilization |

Collectd provides broad system and application metric collection, whereas Procstat focuses on individual process health and resource consumption.

## 14. CloudWatch Agent vs Systems Manager Agent

| Feature | CloudWatch Agent | SSM Agent |
|---------|------------------|-----------|
| Primary Purpose | Monitoring and observability | Infrastructure management and automation |
| Operating System Metrics | Yes | Not its primary purpose |
| Application Log Collection | Yes | Not its primary purpose |
| Remote Command Execution | No | Yes |
| Patch Management | No | Yes |
| Session Manager | No | Yes |
| Agent Deployment | Manual or automated | Can deploy and configure CloudWatch Agent through Systems Manager |
| Associated AWS Service | Amazon CloudWatch | AWS Systems Manager |

Both agents can be installed on the same EC2 instance and provide complementary capabilities.

## 15. Production Monitoring Example – Ritual Roast

Consider a web application deployed across an EC2 Auto Scaling group behind an Application Load Balancer.

A comprehensive monitoring configuration can combine default AWS metrics, CloudWatch Agent metrics, application logs, and process-level monitoring.

### Monitoring Design

| Monitoring Layer | Data Source | Example Metrics or Logs |
|------------------|-------------|-------------------------|
| Load Balancer | Default AWS metrics | RequestCount, TargetResponseTime, HealthyHostCount |
| EC2 Infrastructure | Default EC2 metrics | CPUUtilization, NetworkIn, NetworkOut |
| Operating System | CloudWatch Agent | Memory utilization, file system utilization |
| Storage Infrastructure | EBS metrics | VolumeReadOps, VolumeWriteOps |
| Application Processes | Procstat | Process CPU, memory, thread count |
| Application Components | Collectd plugins | Supported Apache, MySQL, and Java metrics |
| Application Logs | CloudWatch Agent | Apache access and error logs |
| Configuration Management | SSM Parameter Store | Centralized CloudWatch Agent configuration |

This layered monitoring approach provides visibility into infrastructure, operating systems, application processes, and application behavior.

## 16. Pricing Considerations

CloudWatch Agent installation does not have a separate agent license charge.

However, collected monitoring data can incur Amazon CloudWatch charges.

Potential cost factors include:

- Custom metrics.
- High-resolution metrics and API usage.
- CloudWatch Logs ingestion.
- CloudWatch Logs storage.
- Logs Insights queries.
- CloudWatch alarms.
- CloudWatch dashboards.
- Applicable Parameter Store usage.

Collecting unnecessary metrics, using short collection intervals, or generating excessive metric dimension combinations can increase monitoring costs.

## Key Points for the AWS Certification Exam

- CloudWatch Agent collects operating system-level metrics and application logs.
- Default EC2 metrics do not provide guest operating system memory and file system utilization metrics.
- EC2 detailed monitoring does not automatically enable operating system-level metrics.
- CloudWatch Agent uses a JSON configuration file.
- The default CloudWatch Agent metric namespace is `CWAgent`.
- CloudWatch Agent requires appropriate IAM permissions and network connectivity.
- `CloudWatchAgentServerPolicy` is commonly used for agent publishing permissions.
- Agent configurations can be stored centrally in Systems Manager Parameter Store.
- Centralized configuration simplifies monitoring deployment across Auto Scaling groups.
- CloudWatch Logs organizes log data into log groups and log streams.
- Metric filters can convert matching log events into numerical metrics.
- Collectd is an open-source monitoring daemon that integrates with CloudWatch Agent on Linux.
- Procstat monitors individual processes on Linux and Windows.
- Procstat supports process selection using PID files, executable names, and patterns.
- CloudWatch Agent and SSM Agent provide different but complementary capabilities.

## Best Practices

- Automate CloudWatch Agent installation and configuration.
- Store reusable agent configurations in Systems Manager Parameter Store.
- Apply least-privilege IAM permissions.
- Use separate monitoring configurations where application requirements differ.
- Collect meaningful metrics rather than enabling every available metric.
- Configure appropriate metric collection intervals.
- Use consistent namespaces and dimensions.
- Use separate log groups for different application log types.
- Use instance IDs to identify individual log streams.
- Configure appropriate log retention policies.
- Avoid publishing credentials or sensitive information in application logs.
- Use Procstat for critical application process monitoring.
- Secure collectd communication.
- Ensure newly launched Auto Scaling instances are automatically monitored.
- Monitor CloudWatch usage and associated costs.

## References

- [Amazon CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [CloudWatch Agent Configuration File](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
- [Metrics Collected by CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-collected-by-CloudWatch-agent.html)
- [IAM Roles for CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-iam-roles-for-cloudwatch-agent.html)
- [Collectd Integration](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-custom-metrics-collectd.html)
- [Procstat Plugin](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-procstat-process-metrics.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [CloudWatch Logs Metric Filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
