# AWS Well-Architected Framework

## 1. What is the AWS Well-Architected Framework?

The AWS Well-Architected Framework provides architectural best practices, design principles, and recommendations to help organizations design, build, operate, and continuously improve workloads in the cloud.

It helps Solutions Architects evaluate architectural decisions and understand the trade-offs associated with different design approaches.

### Key Objectives

- Improve operational efficiency.
- Protect applications, infrastructure, and data.
- Build highly available and resilient workloads.
- Optimize application and infrastructure performance.
- Reduce unnecessary cloud expenditure.
- Minimize the environmental impact of cloud workloads.
- Identify architectural risks and improvement opportunities.

The framework consists of six pillars.

## 2. Six Pillars of the AWS Well-Architected Framework

| Pillar | Primary Objective |
|--------|-------------------|
| Operational Excellence | Operate, monitor, and continuously improve workloads. |
| Security | Protect information, systems, and resources. |
| Reliability | Ensure workloads perform their intended functions and recover from failures. |
| Performance Efficiency | Use computing resources efficiently to meet workload requirements. |
| Cost Optimization | Deliver business value while minimizing unnecessary expenditure. |
| Sustainability | Minimize the environmental impact of cloud workloads. |

```mermaid
flowchart TD
    A[AWS Well-Architected Framework]
    A --> B[Operational Excellence]
    A --> C[Security]
    A --> D[Reliability]
    A --> E[Performance Efficiency]
    A --> F[Cost Optimization]
    A --> G[Sustainability]
```

All six pillars should be considered throughout the workload lifecycle.

## 3. General Design Principles

The AWS Well-Architected Framework provides general cloud architecture design principles.

| Design Principle | Description |
|------------------|-------------|
| Stop guessing capacity needs | Scale resources according to actual workload demand. |
| Test systems at production scale | Validate application behavior under realistic workload conditions. |
| Automate architectural experimentation | Use automation to create, modify, and test architectures efficiently. |
| Allow for evolutionary architectures | Design architectures that can adapt to changing business requirements. |
| Drive architectures using data | Make architectural decisions based on measurable evidence. |
| Improve through game days | Simulate operational events and failures to validate recovery procedures. |

## 4. Operational Excellence Pillar

### Definition

The Operational Excellence pillar focuses on running and monitoring workloads effectively, delivering business value, and continuously improving operational processes and procedures.

The objective is to enable teams to spend more time delivering customer value and less time performing repetitive maintenance and resolving recurring operational issues.

### Design Principles

| Design Principle | Description |
|------------------|-------------|
| Perform operations as code | Automate operational procedures using scripts, infrastructure as code, and event-driven workflows. |
| Make frequent, small, reversible changes | Reduce deployment risk and enable recovery when changes fail. |
| Refine operations procedures frequently | Regularly review and improve operational procedures, runbooks, and playbooks. |
| Anticipate failure | Identify potential failures through pre-mortem exercises, simulations, and game days. |
| Learn from all operational failures | Conduct post-incident reviews and share lessons learned across the organization. |
| Use managed services | Reduce administrative overhead by using suitable AWS managed services. |
| Implement observability for actionable insights | Collect and analyze metrics, logs, traces, and business KPIs to support operational decisions. |

### AWS Services and Technologies

| Service or Technology | Purpose |
|-----------------------|---------|
| AWS CloudFormation | Infrastructure as code. |
| Terraform | Declarative infrastructure provisioning. |
| AWS Systems Manager | Infrastructure operations and automation. |
| Amazon CloudWatch | Monitoring, logging, dashboards, and alarms. |
| AWS X-Ray | Distributed application tracing. |
| Amazon EventBridge | Event-driven operational automation. |
| AWS CodePipeline | Continuous delivery orchestration. |
| AWS Lambda | Automated operational tasks. |

### Example – Automated Application Deployment

Instead of manually deploying application updates to EC2 instances, an organization implements an automated CI/CD pipeline.

```mermaid
flowchart LR
    A[Developer Commit] --> B[Build]
    B --> C[Automated Tests]
    C --> D[Deploy]
    D --> E[Monitor]
    E --> F{Deployment Healthy?}
    F -->|Yes| G[Continue Operations]
    F -->|No| H[Rollback]
```

This approach supports frequent, small, reversible changes and reduces manual deployment errors.

### Operational Excellence Best Practices

- Maintain infrastructure and operational procedures in version control.
- Automate repetitive operational activities.
- Define workload health indicators and business KPIs.
- Implement centralized observability.
- Maintain operational runbooks and incident response playbooks.
- Conduct blameless post-incident reviews.
- Regularly test operational readiness.

## 5. Security Pillar

### Definition

The Security pillar focuses on protecting information, systems, infrastructure, and applications while meeting organizational security and regulatory requirements.

Security should be incorporated throughout the architecture and application lifecycle rather than implemented only after deployment.

### Design Principles

| Design Principle | Description |
|------------------|-------------|
| Implement a strong identity foundation | Apply least privilege, centralized identity management, and separation of duties. |
| Maintain traceability | Monitor, alert, and audit activities and configuration changes. |
| Apply security at all layers | Implement security controls across network, compute, application, identity, and data layers. |
| Automate security best practices | Implement repeatable security controls using automation and infrastructure as code. |
| Protect data in transit and at rest | Use encryption, access controls, and appropriate data protection mechanisms. |
| Keep people away from data | Minimize unnecessary direct human access to sensitive information. |
| Prepare for security events | Establish incident response procedures and conduct security simulations. |

### AWS Services

| Service | Purpose |
|---------|---------|
| AWS IAM | Identity and access management. |
| AWS IAM Identity Center | Centralized workforce access management. |
| AWS KMS | Encryption key management. |
| AWS Secrets Manager | Secret storage and supported credential rotation. |
| AWS Certificate Manager | TLS certificate management. |
| AWS CloudTrail | API activity auditing. |
| AWS Config | Configuration tracking and compliance evaluation. |
| Amazon GuardDuty | Threat detection. |
| Amazon Inspector | Vulnerability management. |
| Amazon Macie | Sensitive data discovery in Amazon S3. |
| AWS WAF | Web application protection. |
| AWS Shield | DDoS protection. |
| AWS Security Hub | Centralized security posture and findings management. |

### Example – Secure Three-Tier Architecture

```mermaid
flowchart TD
    A[Internet Users] -->|HTTPS| B[Public Application Load Balancer]
    C[AWS WAF] -. Protection .-> B
    D[AWS Certificate Manager] -. TLS Certificate .-> B

    B --> E[Web Tier - Private Subnets]
    E --> F[Application Tier - Private Subnets]
    F --> G[Amazon RDS - Private DB Subnets]

    H[AWS Secrets Manager] -. Database Credentials .-> F
    I[AWS KMS] -. Encryption at Rest .-> G
    J[AWS CloudTrail] --> K[Audit Logs]
```

### Security Best Practices

- Apply least-privilege IAM permissions.
- Use IAM roles and temporary credentials.
- Enable MFA for privileged access.
- Restrict network access using security groups.
- Encrypt sensitive data at rest and in transit.
- Store credentials in appropriate secret management services.
- Monitor security findings and audit activity.
- Regularly test incident response procedures.

## 6. Reliability Pillar

### Definition

The Reliability pillar focuses on ensuring that a workload performs its intended functions correctly and consistently throughout its lifecycle.

A reliable architecture can recover from infrastructure or application failures, adapt to changing demand, and minimize service disruptions.

### Design Principles

| Design Principle | Description |
|------------------|-------------|
| Automatically recover from failure | Monitor workload health and automate recovery when failures occur. |
| Test recovery procedures | Regularly validate recovery strategies through controlled failure simulations. |
| Scale horizontally to increase aggregate workload availability | Distribute workloads across multiple resources to reduce single points of failure. |
| Stop guessing capacity | Monitor demand and automatically adjust resource capacity. |
| Manage change through automation | Implement repeatable and controlled infrastructure and application changes. |

### AWS Services

| Service | Purpose |
|---------|---------|
| Amazon EC2 Auto Scaling | Automatically adjusts capacity and replaces unhealthy instances. |
| Elastic Load Balancing | Distributes traffic across healthy targets. |
| Amazon RDS Multi-AZ | Improves database availability through supported failover capabilities. |
| Amazon Route 53 | DNS routing and health checks. |
| AWS Backup | Centralized backup management. |
| Amazon CloudWatch | Workload health monitoring and alarms. |
| AWS Fault Injection Service | Controlled fault injection experiments. |
| AWS Elastic Disaster Recovery | Disaster recovery for supported server workloads. |
| Amazon SQS | Decouples application components. |

### Example – Highly Available Web Application

```mermaid
flowchart TD
    A[Users] --> B[Application Load Balancer]

    B --> C[EC2 Instance - AZ 1]
    B --> D[EC2 Instance - AZ 2]

    E[Auto Scaling Group] -. Manages .-> C
    E -. Manages .-> D

    C --> F[RDS Primary - AZ 1]
    D --> F

    F -->|Synchronous Replication| G[RDS Standby - AZ 2]
```

If an EC2 instance fails:

1. The load balancer identifies the unhealthy target.
2. Traffic is routed to remaining healthy targets.
3. The Auto Scaling group replaces the unhealthy instance when the relevant health checks are configured.
4. The replacement instance is registered with the load balancer.
5. Workload capacity is restored.

The architecture must maintain sufficient healthy capacity to handle demand during failures.

### Recovery Objectives

| Metric | Description |
|--------|-------------|
| Recovery Time Objective (RTO) | Maximum acceptable time to restore service after a disruption. |
| Recovery Point Objective (RPO) | Maximum acceptable data loss measured in time. |

For example, an RTO of 30 minutes and an RPO of 5 minutes mean that the organization aims to restore service within 30 minutes while limiting data loss to no more than 5 minutes.

### Reliability Best Practices

- Eliminate single points of failure.
- Deploy workloads across multiple Availability Zones where appropriate.
- Implement automatic scaling and recovery.
- Decouple application components.
- Define recovery objectives.
- Regularly test backup restoration.
- Validate failover and disaster recovery procedures.
- Monitor customer-facing availability and business outcomes.

## 7. Performance Efficiency Pillar

### Definition

The Performance Efficiency pillar focuses on using computing resources efficiently to meet workload performance requirements and maintaining that efficiency as demand and technology evolve.

It involves selecting appropriate technologies, measuring performance, and continuously optimizing the architecture.

### Design Principles

| Design Principle | Description |
|------------------|-------------|
| Democratize advanced technologies | Consume complex technologies as managed services instead of building and operating them independently. |
| Go global in minutes | Use AWS global infrastructure to deliver services closer to users where appropriate. |
| Use serverless architectures | Reduce infrastructure management and use suitable managed compute capabilities. |
| Experiment more often | Evaluate different resource types, configurations, and architectural approaches. |
| Consider mechanical sympathy | Select technologies that align with workload characteristics and data access patterns. |

### What is Mechanical Sympathy?

Mechanical sympathy means understanding how a technology operates and selecting it according to the characteristics of the workload.

| Workload Requirement | Suitable Technology |
|----------------------|---------------------|
| Relational transactions and SQL joins | Amazon RDS or Aurora |
| Predictable key-value access at scale | Amazon DynamoDB |
| Frequently accessed data requiring low latency | Amazon ElastiCache |
| Object storage | Amazon S3 |
| Block storage for EC2 | Amazon EBS |
| Shared file storage | Amazon EFS |
| Global content delivery | Amazon CloudFront |
| Compute-intensive workloads | Compute-optimized EC2 instances |
| Memory-intensive workloads | Memory-optimized EC2 instances |

### AWS Services and Technologies

| Service | Purpose |
|---------|---------|
| Amazon CloudFront | Reduces content delivery latency through edge caching. |
| Amazon ElastiCache | Provides in-memory caching. |
| AWS Lambda | Managed event-driven compute. |
| AWS Fargate | Serverless compute for containers. |
| Amazon EC2 | Provides workload-specific instance families. |
| Amazon DynamoDB | Managed NoSQL database for suitable access patterns. |
| AWS Compute Optimizer | Provides supported resource optimization recommendations. |
| Amazon CloudWatch | Measures workload performance. |
| AWS Global Accelerator | Optimizes supported global application traffic routing. |

### Example – Improving Application Performance

```mermaid
flowchart LR
    A[Users] --> B[Amazon CloudFront]
    B --> C[Application Load Balancer]
    C --> D[Application Servers]
    D --> E[Amazon ElastiCache]
    D --> F[Amazon RDS]
```

Potential performance improvements include:

- Caching static content using CloudFront.
- Caching frequently accessed application data using ElastiCache.
- Selecting appropriate compute instance types.
- Optimizing database queries and indexes.
- Scaling application capacity according to demand.

### Performance Metrics

| Metric | Purpose |
|--------|---------|
| Response Time | Measures how quickly requests are completed. |
| Throughput | Measures the amount of work processed over time. |
| Error Rate | Measures unsuccessful requests. |
| CPU Utilization | Measures processor resource consumption. |
| Memory Utilization | Measures memory resource consumption. |
| IOPS | Measures storage input/output operations per second. |
| p95 and p99 Latency | Measures response times experienced by slower portions of requests. |

### Performance Efficiency Best Practices

- Establish measurable performance requirements.
- Conduct load and performance testing.
- Select resources according to workload characteristics.
- Evaluate caching opportunities.
- Monitor application bottlenecks.
- Experiment with alternative architectures.
- Review new AWS technologies and resource types.
- Optimize performance without compromising security or reliability.

## 8. Cost Optimization Pillar

### Definition

The Cost Optimization pillar focuses on delivering required business outcomes while minimizing unnecessary cloud expenditure.

Cost optimization is a continuous process throughout the workload lifecycle rather than a one-time activity.

### Design Principles

| Design Principle | Description |
|------------------|-------------|
| Implement cloud financial management | Establish organizational capabilities, processes, and responsibilities for cloud financial management. |
| Adopt a consumption model | Adjust resource consumption according to business demand. |
| Measure overall efficiency | Compare business output with the cost of delivering that output. |
| Stop spending money on undifferentiated heavy lifting | Use managed services to reduce infrastructure administration where appropriate. |
| Analyze and attribute expenditure | Allocate cloud costs to workloads, teams, departments, and business owners. |

### Cloud Financial Management (FinOps)

FinOps is an operational and cultural practice that brings engineering, finance, and business teams together to maximize the business value of cloud expenditure.

Common activities include:

- Budget planning.
- Cost allocation.
- Cost forecasting.
- Resource optimization.
- Usage monitoring.
- Financial accountability.
- Continuous cost improvement.

### AWS Services

| Service | Purpose |
|---------|---------|
| AWS Cost Explorer | Analyze and forecast costs and usage. |
| AWS Budgets | Monitor spending against defined thresholds. |
| AWS Cost Anomaly Detection | Identify unusual spending patterns. |
| AWS Compute Optimizer | Identify supported resource optimization opportunities. |
| AWS Trusted Advisor | Provide applicable cost optimization recommendations. |
| AWS Pricing Calculator | Estimate infrastructure costs. |
| AWS Data Exports | Provide detailed billing and usage datasets. |
| AWS Systems Manager | Automate supported operational cost controls. |

### Example – Scheduling Development Environments

An organization operates a development EC2 instance that is only required for eight hours per day, five days per week.

Assume an illustrative compute rate of $0.10 per hour.

| Configuration | Monthly Running Hours | Compute Cost |
|---------------|-----------------------|--------------|
| Continuous operation | 730 | $73.00 |
| Business hours only | 176 | $17.60 |
| Potential savings | 554 | $55.40 |

The estimated compute cost reduction is approximately 75.9%.

This example assumes 22 working days per month and excludes storage, networking, licensing, and other charges that may continue when an instance is stopped.

### Cost Optimization Best Practices

- Rightsize compute and database resources.
- Stop unused development and testing resources.
- Remove unnecessary infrastructure.
- Implement appropriate storage lifecycle policies.
- Use suitable pricing models, including Savings Plans and Reserved Instances.
- Configure cost allocation tags.
- Monitor spending using AWS Budgets and Cost Explorer.
- Measure cost per business transaction.
- Review architectural cost trade-offs regularly.

## 9. Sustainability Pillar

### Definition

The Sustainability pillar focuses on minimizing the environmental impact of running cloud workloads.

It encourages organizations to maximize resource utilization, reduce unnecessary energy consumption, and improve the efficiency of their applications throughout their lifecycle.

### Design Principles

| Design Principle | Description |
|------------------|-------------|
| Understand your impact | Measure resource consumption and environmental impact relative to workload output. |
| Establish sustainability goals | Define measurable objectives for reducing environmental impact. |
| Maximize utilization | Rightsize workloads and minimize idle infrastructure. |
| Anticipate and adopt new, more efficient hardware and software offerings | Evaluate technologies that improve resource and energy efficiency. |
| Use managed services | Benefit from shared infrastructure and improved resource utilization where appropriate. |
| Reduce the downstream impact of cloud workloads | Reduce the resources and energy required by customers to consume the application. |

### Shared Responsibility for Sustainability

| AWS Responsibility | Customer Responsibility |
|--------------------|-------------------------|
| Data center energy efficiency | Efficient workload architecture |
| Physical infrastructure efficiency | Resource rightsizing |
| Cooling and power infrastructure | Eliminating unnecessary resources |
| Renewable energy procurement | Efficient application code |
| Infrastructure hardware improvements | Efficient data processing and storage |

AWS manages the sustainability of its underlying cloud infrastructure, while customers are responsible for optimizing how their workloads consume cloud resources.

### Example – Maximizing Resource Utilization

| Configuration | Resource Utilization |
|---------------|----------------------|
| Server 1 | 30% |
| Server 2 | 30% |
| Consolidated Server | 60% |

Consolidating suitable workloads onto fewer resources can reduce idle infrastructure and baseline energy consumption.

However, consolidation must not compromise availability, fault tolerance, performance, or security requirements.

CPU utilization alone is not a direct measurement of energy consumption or carbon emissions.

### AWS Services and Technologies

| Service or Technology | Sustainability Benefit |
|-----------------------|------------------------|
| AWS Graviton | Potentially improved energy efficiency for compatible workloads. |
| AWS Lambda | Reduces the need for customer-managed idle compute infrastructure. |
| AWS Fargate | Managed container compute with reduced infrastructure administration. |
| Amazon EC2 Auto Scaling | Adjusts resource capacity according to demand. |
| Amazon S3 Lifecycle | Transitions or removes data according to retention requirements. |
| AWS Compute Optimizer | Helps identify supported resource rightsizing opportunities. |
| AWS Customer Carbon Footprint Tool | Provides estimated carbon emissions information for applicable AWS usage. |
| Amazon CloudFront | Can reduce repeated origin processing and data transfer through caching. |

### Sustainability Metrics

| Metric | Purpose |
|--------|---------|
| Resource Utilization | Measures how effectively provisioned resources are used. |
| Compute Hours per Transaction | Measures compute efficiency relative to business output. |
| Storage per Customer | Measures data storage efficiency. |
| Data Transfer per Request | Measures network resource efficiency. |
| Estimated Carbon Emissions | Measures estimated environmental impact. |
| Emissions per Transaction | Measures environmental impact relative to business output. |

### Sustainability Best Practices

- Eliminate unnecessary idle resources.
- Rightsize infrastructure.
- Evaluate energy-efficient instance families.
- Optimize application code and data processing.
- Remove unnecessary data according to retention requirements.
- Use appropriate managed services.
- Optimize content delivery and network transfers.
- Reduce unnecessary client-side processing.
- Measure environmental impact alongside business output.

## 10. AWS Well-Architected Tool

AWS Well-Architected Tool is a service that helps organizations review workloads against AWS architectural best practices.

The framework provides the architectural guidance, while the tool provides a structured mechanism for evaluating workloads against that guidance.

### Key Capabilities

- Define workloads for architectural review.
- Answer questions based on the six pillars.
- Identify high-risk and medium-risk issues.
- Generate improvement recommendations.
- Create improvement plans.
- Save milestones to track architectural progress.
- Apply specialized architectural guidance through lenses.

### Review Workflow

```mermaid
flowchart TD
    A[Define Workload] --> B[Select Applicable Lens]
    B --> C[Review Architectural Questions]
    C --> D[Identify Architectural Risks]
    D --> E[Create Improvement Plan]
    E --> F[Implement Improvements]
    F --> G[Save Milestone]
    G --> H[Repeat Review]
```

### Well-Architected Lenses

Lenses provide architectural guidance for specific technologies, industries, and workload types.

Examples include:

- Serverless Applications Lens.
- SaaS Lens.
- Financial Services Industry Lens.
- Machine Learning Lens.
- Data Analytics Lens.

The AWS Well-Architected Tool does not automatically remediate architectural issues. Organizations must evaluate and implement appropriate improvements.

## 11. AWS Cloud Adoption Framework vs AWS Well-Architected Framework

| Feature | AWS Cloud Adoption Framework | AWS Well-Architected Framework |
|---------|------------------------------|--------------------------------|
| Abbreviation | AWS CAF | AWS WAF / Well-Architected |
| Primary Focus | Organizational cloud adoption and transformation | Workload architecture and operational best practices |
| Scope | Organization-wide | Individual workloads and architectures |
| Structure | Six perspectives | Six pillars |
| Business Objective | Accelerate cloud-enabled transformation | Improve workload quality and reduce architectural risks |
| Typical Users | Business leaders, transformation teams, cloud leadership | Solutions Architects, developers, engineers, operations teams |
| Assessment Focus | Organizational capabilities and cloud readiness | Architectural decisions and workload risks |

### AWS CAF Perspectives

- Business.
- People.
- Governance.
- Platform.
- Security.
- Operations.

### AWS Well-Architected Pillars

- Operational Excellence.
- Security.
- Reliability.
- Performance Efficiency.
- Cost Optimization.
- Sustainability.

AWS CAF helps organizations transform and adopt cloud computing effectively, while the AWS Well-Architected Framework helps them design and operate quality cloud workloads.

Note: AWS WAF is also the official name of AWS Web Application Firewall. Use the full name AWS Well-Architected Framework to avoid confusion.

## 12. Real-World Example – Ritual Roast Application

Consider the Ritual Roast application implemented using EC2-based, containerized, and serverless architectures.

The following table illustrates how the six pillars can be applied to evaluate and improve these architectures.

| Pillar | Potential Architectural Implementation |
|--------|----------------------------------------|
| Operational Excellence | Infrastructure as code, CI/CD pipelines, CloudWatch dashboards, automated operational procedures. |
| Security | Private subnets, IAM roles, Secrets Manager, encryption, CloudFront OAC, least-privilege access. |
| Reliability | Multi-AZ deployments, Auto Scaling, load balancing, database failover, backup and recovery testing. |
| Performance Efficiency | CloudFront caching, workload-specific compute sizing, database optimization, performance testing. |
| Cost Optimization | Resource rightsizing, serverless components where suitable, cost allocation tags, budgets, and cleanup automation. |
| Sustainability | Efficient compute resources, reduced idle capacity, managed services, and appropriate data retention. |

These are potential architectural improvements and evaluation criteria rather than confirmation that every control has been implemented.

## 13. Architectural Trade-Offs

Architectural decisions often involve trade-offs between the six pillars.

| Architectural Decision | Benefit | Potential Trade-Off |
|------------------------|---------|---------------------|
| Deploy across multiple Availability Zones | Improved reliability | Increased infrastructure costs |
| Deploy across multiple Regions | Improved geographic resilience or latency | Increased complexity and cost |
| Increase compute capacity | Improved performance | Increased cost and resource consumption |
| Consolidate workloads | Improved resource utilization | Potentially reduced fault isolation |
| Enable extensive logging | Improved observability and security | Increased storage and processing costs |
| Implement caching | Reduced latency and backend processing | Cache consistency and invalidation complexity |
| Adopt managed services | Reduced operational overhead | Service-specific limitations and pricing considerations |

A Well-Architected workload balances these trade-offs according to business requirements, risk tolerance, and measurable objectives.

## Key Points for the AWS Certification Exam

- The AWS Well-Architected Framework consists of six pillars.
- Operational Excellence focuses on automation, observability, and continuous operational improvement.
- Security focuses on identity, data protection, traceability, and incident response.
- Reliability focuses on automatic recovery, horizontal scaling, and recovery testing.
- Performance Efficiency focuses on appropriate technology selection and efficient resource usage.
- Cost Optimization focuses on consumption-based pricing, financial management, and expenditure analysis.
- Sustainability focuses on environmental impact and resource efficiency.
- Mechanical sympathy means selecting technologies that align with workload characteristics.
- Game days help validate operational, security, and recovery procedures.
- AWS Well-Architected Tool identifies architectural risks and improvement opportunities.
- AWS CAF focuses on organizational cloud transformation.
- AWS Well-Architected Framework focuses on workload architecture.
- Architectural decisions should consider trade-offs across all six pillars.

## References

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Well-Architected Framework Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Operational Excellence Pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)
- [Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Performance Efficiency Pillar](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/welcome.html)
- [Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [Sustainability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/welcome.html)
- [AWS Well-Architected Tool](https://aws.amazon.com/well-architected-tool/)
- [AWS Well-Architected Lenses](https://aws.amazon.com/architecture/well-architected/lenses/)
- [AWS Cloud Adoption Framework](https://aws.amazon.com/cloud-adoption-framework/)
