# AWS CloudFormation – Change Sets

## What are CloudFormation Change Sets?

AWS CloudFormation Change Sets allow you to preview proposed changes to an existing stack before applying them.

A change set provides information about which resources will be added, modified, removed, or replaced as a result of changes to the CloudFormation template.

Creating a change set does not modify the existing infrastructure. The changes are applied only when the change set is executed.

## Why Use Change Sets?

- Preview infrastructure changes before deployment.
- Identify resources that will be modified, removed, or replaced.
- Reduce the risk of accidental resource deletion.
- Understand the potential impact on running applications.
- Support infrastructure change review and approval processes.

## How Change Sets Work

```mermaid
flowchart TD
    A[Existing CloudFormation Stack] --> B[Modify CloudFormation Template]
    B --> C[Create Change Set]
    C --> D[Review Proposed Changes]
    D --> E{Changes Acceptable?}
    E -->|Yes| F[Execute Change Set]
    E -->|No| G[Discard or Revise Change Set]
    F --> H[CloudFormation Updates Stack]
    H --> I[Validate Updated Resources]
```

## Change Set Actions

| Action | Description |
|--------|-------------|
| Add | Creates a new resource. |
| Modify | Updates an existing resource, potentially requiring replacement. |
| Remove | Removes a resource from the stack, subject to its deletion policy. |

A `Modify` action does not necessarily mean that the resource will be updated in place. Review the replacement information before executing the change set.

## Resource Update Behavior

CloudFormation resource updates can have different impacts depending on the resource type and property being modified.

| Update Behavior | Description |
|-----------------|-------------|
| No Interruption | Updates the resource without interrupting its operation. |
| Some Interruption | Updates the existing resource but may temporarily interrupt its operation. |
| Replacement | Creates a replacement resource and removes the original resource, subject to applicable retention policies. |

### EC2 Resource Update Examples

| Property | Update Behavior |
|----------|-----------------|
| Instance Type | Some interruption – typically requires stopping and restarting the instance. |
| Security Group IDs | No interruption. |
| Tags | No interruption. |
| AMI ID | Replacement. |
| Subnet ID | Replacement. |

Resource replacement may result in changes to resource identifiers, IP addresses, and potential data loss.

Always review the update behavior of individual resource properties in the AWS CloudFormation resource reference.

---

## Lab – Update an EC2 Instance Using a Change Set

### Objective

Deploy an EC2 instance using CloudFormation and upgrade its instance type from `t2.micro` to `t2.large` using a change set.

### Lab Configuration

| Configuration | Value |
|---------------|-------|
| AWS Region | US East (N. Virginia) – us-east-1 |
| Stack Name | MyEC2CFInstance |
| Change Set Name | MyEC2InstanceTypeUpgrade |
| AMI | Amazon Linux 2023 |
| Original Instance Type | t2.micro |
| Updated Instance Type | t2.large |
| Expected Change Action | Modify |
| Expected Replacement | No |
| Expected Interruption | Instance stop and restart |

### 1. Deploy the Initial CloudFormation Stack

Use the CloudFormation template from the previous lab.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Deploy an EC2 instance using AWS CloudFormation

Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-xxxxxxxxxxxxxxxxx
      InstanceType: t2.micro
      Tags:
        - Key: Name
          Value: MyFirstCFNInstance
```

Replace the placeholder AMI ID with a valid Amazon Linux 2023 AMI ID for the selected Region.

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select **Create stack → With new resources (standard)**.
3. Upload the CloudFormation template.
4. Enter the stack name: `MyEC2CFInstance`.
5. Retain the default stack configuration.
6. Review and submit the stack.
7. Wait until the stack reaches `CREATE_COMPLETE`.

Navigate to the EC2 console and verify that the instance is running with the `t2.micro` instance type.

### 2. Modify the CloudFormation Template

Update the `InstanceType` property from `t2.micro` to `t2.large`.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Deploy an EC2 instance using AWS CloudFormation

Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-xxxxxxxxxxxxxxxxx
      InstanceType: t2.large
      Tags:
        - Key: Name
          Value: MyFirstCFNInstance
```

Save the updated template.

Ensure that the remaining resource properties and logical ID remain unchanged.

### 3. Create a Change Set

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select the existing `MyEC2CFInstance` stack.
3. Select **Stack actions → Create change set for current stack**.
4. Select **Replace existing template**.
5. Upload the updated YAML template.
6. Enter the change set name: `MyEC2InstanceTypeUpgrade`.
7. Retain the remaining default settings.
8. Review and submit the change set.

CloudFormation analyzes the differences between the existing stack and the updated template.

### 4. Review the Proposed Changes

Wait until the change set reaches `CREATE_COMPLETE`.

Review the proposed resource changes.

| Property | Expected Value |
|----------|----------------|
| Logical Resource ID | MyEC2Instance |
| Resource Type | AWS::EC2::Instance |
| Action | Modify |
| Replacement | False |
| Modified Property | InstanceType |
| Previous Value | t2.micro |
| New Value | t2.large |

Select **View details** to review the property-level changes.

At this stage, the existing EC2 instance continues to run as a `t2.micro` instance because the change set has not yet been executed.

### 5. Execute the Change Set

1. Select **Execute change set**.
2. Select **Roll back all stack resources** as the failure behavior.
3. Retain the default deletion behavior for newly created resources during rollback.
4. Confirm execution.
5. Navigate to the stack's **Events** tab.

Monitor the stack update process.

| Stack Status | Description |
|--------------|-------------|
| `UPDATE_IN_PROGRESS` | CloudFormation is updating stack resources. |
| `UPDATE_COMPLETE` | Stack update completed successfully. |
| `UPDATE_ROLLBACK_IN_PROGRESS` | CloudFormation is rolling back a failed update. |
| `UPDATE_ROLLBACK_COMPLETE` | Stack returned to its previous working configuration. |

### 6. Monitor the EC2 Instance Update

Navigate to the Amazon EC2 console and monitor the instance state.

The expected instance lifecycle during the update is:

```mermaid
flowchart LR
    A[Running t2.micro] --> B[Stopping]
    B --> C[Stopped]
    C --> D[Instance Type Updated]
    D --> E[Pending]
    E --> F[Running t2.large]
```

CloudFormation performs the following operations:

1. Stops the existing EC2 instance.
2. Modifies the instance type to `t2.large`.
3. Restarts the EC2 instance.
4. Completes the stack update.

The existing EC2 instance is modified rather than replaced.

Data stored on persistent EBS volumes is retained during the stop and restart operation. However, an automatically assigned public IPv4 address may change.

### 7. Validate the Updated Infrastructure

Verify the following:

| Validation | Expected Result |
|------------|-----------------|
| CloudFormation Stack Status | UPDATE_COMPLETE |
| EC2 Instance State | Running |
| Instance Type | t2.large |
| Instance ID | Unchanged |
| EC2 Status Checks | Passed |
| Resource Replacement | No |

The EC2 instance now has increased CPU and memory capacity.

### 8. Cleanup

The `t2.large` instance incurs additional charges compared with the original `t2.micro` instance.

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select `MyEC2CFInstance`.
3. Click **Delete**.
4. Confirm stack deletion.
5. Monitor the stack deletion process.
6. Verify that the stack reaches `DELETE_COMPLETE`.
7. Navigate to the EC2 console and verify that the instance has been terminated.

### Validation and Cleanup Checklist

- [ ] Initial CloudFormation stack created successfully.
- [ ] EC2 instance deployed as `t2.micro`.
- [ ] CloudFormation template updated.
- [ ] Change set created successfully.
- [ ] Proposed changes reviewed before execution.
- [ ] Resource replacement behavior verified.
- [ ] Change set executed successfully.
- [ ] Stack reached `UPDATE_COMPLETE`.
- [ ] EC2 instance upgraded to `t2.large`.
- [ ] Original instance ID remained unchanged.
- [ ] EC2 status checks passed.
- [ ] CloudFormation stack deleted.
- [ ] EC2 instance termination verified.

## Best Practices

- Always review change sets before updating critical infrastructure.
- Review resource replacement and deletion behavior carefully.
- Understand the potential impact on application availability.
- Schedule disruptive infrastructure changes during maintenance windows.
- Back up critical data before executing changes that require resource replacement.
- Store CloudFormation templates in version control.
- Validate infrastructure and application functionality after stack updates.
- Do not assume that a successfully created change set guarantees a successful stack update.

## References

- [AWS CloudFormation Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [Creating CloudFormation Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets-create.html)
- [CloudFormation Resource Update Behaviors](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html)
- [AWS::EC2::Instance Resource Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html)
- [CloudFormation UpdateReplacePolicy Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatereplacepolicy.html)
