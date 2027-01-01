# AWS Well-Architected Tool

## 1. What is AWS Well-Architected Tool?

AWS Well-Architected Tool is a service that helps organizations document, review, and evaluate their workloads against the architectural best practices defined in the AWS Well-Architected Framework.

It provides a structured questionnaire-based assessment process that helps Solutions Architects and engineering teams identify architectural risks, understand recommended best practices, and continuously improve their workloads.

The tool provides:

- Architectural best practice recommendations.
- Workload assessments across the six pillars.
- Identification of high-risk and medium-risk issues.
- Documentation and architectural references.
- Recommended improvement plans.
- Milestones to track architectural improvements over time.

## 2. Key Benefits

| Benefit | Description |
|---------|-------------|
| Architectural Guidance | Access architectural knowledge, recommendations, and best practices used by AWS Solutions Architects. |
| Consistent Governance | Establish a standardized process for reviewing architectures, identifying risks, and prioritizing improvements. |
| Continuous Improvement | Conduct periodic workload reviews and track architectural improvements throughout the workload lifecycle. |

## 3. Core Components

AWS Well-Architected Tool uses three fundamental concepts.

| Component | Description |
|-----------|-------------|
| Workload | A collection of resources and application code that delivers business value. |
| Lens | A collection of architectural best practices and assessment questions. |
| Milestone | A snapshot of a workload assessment at a particular point in time. |

## 4. Workloads

A workload represents a collection of infrastructure resources, application components, and software that collectively deliver business value.

### Examples

- E-commerce application.
- Online banking platform.
- Serverless web application.
- Containerized microservices platform.
- Data analytics platform.
- Enterprise monitoring platform.

A workload can consist of:

- A small number of resources within a single AWS account.
- Multiple resources distributed across AWS accounts.
- Resources deployed across multiple AWS Regions.
- AWS and non-AWS infrastructure components.

### Workload Sharing

AWS Well-Architected Tool supports sharing workloads with:

- AWS accounts.
- Supported IAM principals.
- AWS Organizations.
- Organizational Units (OUs).

Workload sharing enables architects, developers, security teams, and operations teams to collaborate on architectural assessments.

Sharing is subject to applicable permissions and Regional requirements.

## 5. Well-Architected Lenses

A lens is a collection of architectural questions, best practices, and improvement recommendations used to evaluate a workload.

Lenses allow organizations to assess architectures consistently and identify areas requiring improvement.

### Types of Lenses

| Lens | Purpose |
|------|---------|
| AWS Well-Architected Framework Lens | Evaluates workloads against the six fundamental pillars. |
| Serverless Applications Lens | Evaluates serverless applications, event-driven architectures, microservices, and mobile backends. |
| SaaS Lens | Evaluates Software as a Service architectures, including multi-tenancy and tenant isolation. |
| SAP Lens | Provides architectural best practices for SAP workloads on AWS. |
| Custom Lens | Evaluates workloads against organization-specific architectural requirements. |

### AWS Well-Architected Framework Lens

The AWS Well-Architected Framework Lens is applied by default when defining a workload.

It evaluates the workload against the following six pillars.

| Pillar | Assessment Focus |
|--------|-----------------|
| Operational Excellence | Automation, observability, operational procedures, and continuous improvement. |
| Security | Identity management, data protection, security controls, and incident response. |
| Reliability | Availability, fault tolerance, recovery, and scalability. |
| Performance Efficiency | Resource selection, performance monitoring, and optimization. |
| Cost Optimization | Resource consumption, financial management, and expenditure optimization. |
| Sustainability | Resource efficiency and environmental impact. |

Each pillar contains assessment questions and associated best practices.

The assessment team reviews these questions and identifies which best practices have been implemented within the workload.

### Custom Lenses

Custom lenses allow organizations to define their own architectural assessment criteria.

Organizations can create:

- Custom pillars.
- Custom questions.
- Organization-specific best practices.
- Risk assessment rules.
- Improvement recommendations.

For example, a financial services organization could create a custom lens covering:

- Regulatory compliance.
- Data residency.
- Enterprise security standards.
- Operational readiness.
- Disaster recovery requirements.

Custom lenses can complement the default AWS Well-Architected Framework Lens.

## 6. Risk Assessment

AWS Well-Architected Tool identifies architectural risks based on the answers provided during the workload review.

### Risk Categories

| Risk Category | Description |
|---------------|-------------|
| High Risk Issues (HRIs) | Architectural issues that could have a significant negative impact on the workload or business. |
| Medium Risk Issues (MRIs) | Architectural issues that should be addressed but are generally less critical than high-risk issues. |

### Example Risk Assessment

| Pillar | Identified Issue | Illustrative Risk |
|--------|-----------------|-------------------|
| Operational Excellence | Application deployments are performed manually without a rollback procedure. | Medium |
| Security | Sensitive database credentials are hardcoded in application code. | High |
| Reliability | The application has a single point of failure. | High |
| Performance Efficiency | Resource selection is not validated through performance testing. | Medium |
| Cost Optimization | Unused resources continue generating charges. | Medium |
| Sustainability | Infrastructure remains significantly underutilized. | Medium |

The risk classifications above are illustrative. Actual risk classifications depend on the lens, questions, selected answers, and associated risk assessment rules.

### Important Considerations

- AWS Well-Architected Tool is primarily a questionnaire-based assessment service.
- It does not automatically discover every architectural issue.
- It does not automatically implement recommended improvements.
- Assessment accuracy depends on the information and evidence provided by the review team.
- Zero identified risks does not guarantee that a workload is completely secure, reliable, or free from architectural issues.

## 7. Milestones

A milestone represents a saved snapshot of a workload assessment at a particular point in time.

Milestones allow organizations to track architectural improvements and compare assessment results over time.

### Example – Architectural Improvement Progress

| Milestone | High Risk Issues | Medium Risk Issues |
|-----------|-----------------|--------------------|
| Initial Architecture Review | 8 | 12 |
| Security Improvements | 5 | 10 |
| Reliability Improvements | 2 | 7 |
| Performance and Cost Optimization | 0 | 3 |
| Final Architecture Review | 0 | 0 |

The values above are illustrative and demonstrate how milestones can be used to track improvements.

Milestones capture assessment results rather than creating infrastructure backups or snapshots of AWS resources.

## 8. Well-Architected Review Lifecycle

```mermaid
flowchart TD
    A[Define Workload] --> B[Apply Relevant Lenses]
    B --> C[Answer Assessment Questions]
    C --> D[Identify High and Medium Risk Issues]
    D --> E[Save Initial Milestone]
    E --> F[Create Improvement Plan]
    F --> G[Implement Architectural Improvements]
    G --> H[Update Workload Assessment]
    H --> I[Save New Milestone]
    I --> J[Review Remaining Risks]
    J -->|Further Improvements Required| F
    J -->|Acceptable Risk Level| K[Continue Periodic Reviews]
    K --> C
```

### Review Process

1. Define the workload and its business objectives.
2. Apply the default Well-Architected Framework Lens.
3. Apply additional lenses where appropriate.
4. Answer architectural assessment questions.
5. Identify high-risk and medium-risk issues.
6. Save a milestone representing the initial assessment.
7. Review recommended improvements.
8. Prioritize and implement architectural changes.
9. Update the workload assessment.
10. Save another milestone and compare the results.
11. Repeat the process throughout the workload lifecycle.

The objective is to reduce architectural risks to an acceptable level based on business requirements and documented risk decisions.

## 9. Real-World Example – Ritual Roast Application

Consider a review of the Ritual Roast web application architecture.

The following table illustrates potential assessment questions, findings, and improvement recommendations.

| Pillar | Assessment Question | Potential Finding | Recommended Improvement |
|--------|---------------------|-------------------|-------------------------|
| Operational Excellence | Are deployments automated and reversible? | Manual deployments. | Implement infrastructure as code and CI/CD. |
| Security | How are database credentials protected? | Credentials stored in application configuration. | Use AWS Secrets Manager and IAM roles. |
| Reliability | Can the workload recover from infrastructure failure? | Single-AZ database deployment. | Evaluate RDS Multi-AZ and test recovery procedures. |
| Performance Efficiency | How is application performance validated? | No formal load testing. | Implement JMeter performance tests and monitoring. |
| Cost Optimization | How are infrastructure costs monitored? | No workload-specific budget. | Configure AWS Budgets and cost allocation tags. |
| Sustainability | How is resource utilization optimized? | Unnecessary idle compute capacity. | Rightsize resources and evaluate managed services. |

These are hypothetical assessment findings and do not represent an actual Well-Architected review of the completed Ritual Roast projects.

### Improvement Plan

| Improvement | Responsible Team | Priority |
|-------------|------------------|----------|
| Secure application credentials | Security and Engineering | High |
| Improve database availability | Cloud Engineering | High |
| Automate application deployments | DevOps | Medium |
| Implement performance testing | Performance Engineering | Medium |
| Configure workload budgets | Cloud Operations / FinOps | Medium |
| Optimize idle resources | Cloud Engineering | Medium |

After implementing the improvements, the team updates the assessment answers and saves a new milestone.

## 10. AWS Well-Architected Framework vs AWS Well-Architected Tool

| Feature | AWS Well-Architected Framework | AWS Well-Architected Tool |
|---------|-------------------------------|---------------------------|
| Type | Architectural framework | AWS assessment service |
| Purpose | Provides architectural principles and best practices. | Evaluates workloads against architectural best practices. |
| Structure | Six pillars. | Workloads, lenses, questions, and milestones. |
| Risk Identification | Provides guidance for identifying architectural risks. | Identifies risks based on assessment answers. |
| Improvement Guidance | Architectural recommendations and design principles. | Workload-specific improvement recommendations. |
| Progress Tracking | Provides guidance for continuous improvement. | Saves milestones to track assessment progress. |

The framework defines architectural best practices, while the tool provides a structured mechanism for applying and evaluating those practices.

## 11. AWS Well-Architected Tool vs Other AWS Services

| AWS Service | Primary Purpose |
|-------------|-----------------|
| AWS Well-Architected Tool | Questionnaire-based architectural assessment and continuous improvement. |
| AWS Trusted Advisor | Evaluates supported AWS resources against applicable best practice checks. |
| AWS Config | Records resource configurations and evaluates compliance against configured rules. |
| AWS Compute Optimizer | Provides supported resource rightsizing and optimization recommendations. |
| AWS Security Hub | Provides centralized security posture and findings management. |

These services complement each other but serve different purposes.

## 12. Pricing

AWS Well-Architected Tool is available without an additional service charge.

However, organizations remain responsible for AWS resource charges associated with implementing recommended architectural improvements.

For example, implementing RDS Multi-AZ or additional EC2 capacity may increase infrastructure costs.

## Key Points for the AWS Certification Exam

- AWS Well-Architected Tool evaluates workloads against architectural best practices.
- It supports architectural guidance, consistent governance, and continuous improvement.
- A workload is a collection of resources and application code that delivers business value.
- A lens defines assessment questions, best practices, and improvement recommendations.
- The default Well-Architected Framework Lens evaluates all six pillars.
- Specialized lenses include Serverless Applications, SaaS, and SAP lenses.
- Organizations can create custom lenses for their own architectural requirements.
- High Risk Issues (HRIs) and Medium Risk Issues (MRIs) identify areas requiring improvement.
- Milestones capture workload assessment results at a particular point in time.
- Milestones help track architectural improvements over time.
- AWS Well-Architected Tool does not automatically remediate architectural issues.
- Workload reviews should be conducted throughout the workload lifecycle.

## Best Practices

- Conduct architectural reviews early in the workload lifecycle.
- Include relevant engineering, security, operations, and business stakeholders.
- Apply specialized lenses according to workload requirements.
- Provide accurate assessment answers supported by evidence.
- Prioritize high-risk issues.
- Assign ownership and target completion dates for improvements.
- Document architectural trade-offs and accepted risks.
- Save milestones before and after significant architectural improvements.
- Review workloads periodically and after major architectural changes.

## References

- [AWS Well-Architected Tool](https://aws.amazon.com/well-architected-tool/)
- [AWS Well-Architected Tool User Guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Well-Architected Lenses](https://aws.amazon.com/architecture/well-architected/lenses/)
- [Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)
- [SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/welcome.html)
- [SAP Lens](https://docs.aws.amazon.com/wellarchitected/latest/sap-lens/welcome.html)
