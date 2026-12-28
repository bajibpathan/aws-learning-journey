# AWS CloudFormation – Resource Policies and Dependencies

## Overview

AWS CloudFormation provides resource attributes and coordination mechanisms to control how infrastructure resources are created, updated, replaced, and deleted.

These mechanisms help manage resource dependencies, application readiness, infrastructure availability, and data protection.

| Attribute / Resource | Purpose |
|----------------------|---------|
| CreationPolicy | Waits for successful resource initialization. |
| DeletionPolicy | Controls resource behavior during stack deletion or removal from a template. |
| DependsOn | Defines explicit resource dependencies. |
| WaitCondition | Coordinates resource creation with external configuration activities. |
| UpdatePolicy | Controls how supported resources are updated. |
| UpdateReplacePolicy | Controls what happens to an existing resource when it is replaced during an update. |

## 1. CreationPolicy

The `CreationPolicy` attribute prevents a resource from reaching the `CREATE_COMPLETE` status until CloudFormation receives the required number of success signals.

If CloudFormation receives a failure signal or the timeout expires before the required success signals are received, resource creation fails.

### Common Use Cases

- Ensure application installation completes successfully.
- Verify EC2 instance initialization.
- Confirm that Auto Scaling Group instances are ready.
- Prevent dependent resources from being created before initialization completes.

### Example

```yaml
Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance

    CreationPolicy:
      ResourceSignal:
        Count: 1
        Timeout: PT10M

    Properties:
      ImageId: ami-xxxxxxxxxxxxxxxxx
      InstanceType: t3.micro
```

### Configuration

| Property | Description |
|----------|-------------|
| Count | Number of successful signals required. |
| Timeout | Maximum time CloudFormation waits for the required signals. |
| PT10M | ISO 8601 duration representing 10 minutes. |

### Integration with cfn-init and cfn-signal

The `cfn-init` helper script performs resource initialization, while `cfn-signal` reports the initialization status to CloudFormation.

```yaml
UserData:
  Fn::Base64: !Sub |
    #!/bin/bash

    /opt/aws/bin/cfn-init -v \
      --stack ${AWS::StackName} \
      --resource MyEC2Instance \
      --region ${AWS::Region}

    /opt/aws/bin/cfn-signal -e $? \
      --stack ${AWS::StackName} \
      --resource MyEC2Instance \
      --region ${AWS::Region}
```

The `cfn-signal` command communicates the exit status of the preceding `cfn-init` command.

CloudFormation also supports sending signals through the `SignalResource` API.

### CreationPolicy Workflow

```mermaid
flowchart TD
    A[Create EC2 Instance] --> B[Execute User Data]
    B --> C[Execute cfn-init]
    C --> D[Send cfn-signal]
    D --> E{Initialization Successful?}
    E -->|Yes| F[CREATE_COMPLETE]
    E -->|No| G[Resource Creation Failed]
    G --> H[Rollback if Enabled]
```

### Supported Resource Types

- `AWS::EC2::Instance`
- `AWS::AutoScaling::AutoScalingGroup`
- `AWS::AppStream::Fleet`
- `AWS::CloudFormation::WaitCondition`

The available CreationPolicy properties depend on the resource type.

CreationPolicy applies when CloudFormation creates the associated resource.

## 2. DeletionPolicy

The `DeletionPolicy` attribute controls what happens to a resource when its stack is deleted or when the resource is removed from the template during a stack update.

### DeletionPolicy Options

| Option | Description |
|--------|-------------|
| Delete | Deletes the resource. |
| Retain | Preserves the resource after it is removed from CloudFormation management. |
| Snapshot | Creates a snapshot before deleting a supported resource. |
| RetainExceptOnCreate | Retains the resource except when the operation that initially created it is rolled back. |

### Delete

Deletes the resource when the stack is deleted.

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Delete
```

`Delete` is the default behavior for most resources.

Certain resources, including standalone RDS DB instances and RDS DB clusters, have a default deletion policy of `Snapshot`.

Some resources may require additional cleanup before deletion. For example, an S3 bucket must be empty before CloudFormation can delete it.

### Retain

Preserves the resource even after the CloudFormation stack is deleted.

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
```

Common use cases include:

- Retaining business-critical databases.
- Preserving application data.
- Retaining resources for future use.
- Preventing accidental deletion of persistent storage.

Retained resources are no longer managed by the original CloudFormation stack and may continue to incur charges.

### Snapshot

Creates a snapshot before deleting the resource.

```yaml
Resources:
  MyVolume:
    Type: AWS::EC2::Volume
    DeletionPolicy: Snapshot

    Properties:
      AvailabilityZone: !Select [0, !GetAZs '']
      Size: 20
      VolumeType: gp3
```

Common supported resources include:

- Amazon EBS volumes.
- Amazon RDS DB instances.
- Amazon RDS DB clusters.
- Amazon Redshift clusters.
- Supported Amazon ElastiCache resources.

Snapshot support depends on the resource type.

## 3. DependsOn

The `DependsOn` attribute explicitly defines the order in which CloudFormation creates resources.

CloudFormation automatically determines implicit dependencies when resources reference other resources using intrinsic functions such as `Ref`, `Fn::GetAtt`, and `Fn::Sub`.

However, explicit dependencies are sometimes required when resource references alone do not establish the complete dependency relationship.

### Example – Internet Gateway and Public Route

A public route requires an internet gateway that has already been attached to the VPC.

```yaml
Resources:
  InternetGateway:
    Type: AWS::EC2::InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  DefaultPublicRoute:
    Type: AWS::EC2::Route
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway
```

The VPC and public route table must be defined elsewhere in the template.

### Resource Creation Order

```mermaid
flowchart TD
    A[Create VPC] --> C[Attach Internet Gateway]
    B[Create Internet Gateway] --> C
    C --> E[Create Default Public Route]
    D[Create Public Route Table] --> E
```

The reference to `InternetGateway` creates an implicit dependency on the gateway itself.

However, `DependsOn: AttachGateway` ensures that the internet gateway is attached to the VPC before the public route is created.

This is the same dependency mechanism used in our CloudFormation cross-stack VPC lab.

### Implicit vs Explicit Dependencies

| Dependency | Description |
|------------|-------------|
| Implicit | Automatically determined through resource references. |
| Explicit | Manually defined using the `DependsOn` attribute. |

CloudFormation also uses dependency relationships to determine resource update and deletion order.

## 4. WaitCondition

The `AWS::CloudFormation::WaitCondition` resource coordinates stack creation with configuration activities that may occur outside the normal CloudFormation resource provisioning process.

It allows CloudFormation to wait for success or failure signals before proceeding with dependent resources.

### Components

| Component | Description |
|-----------|-------------|
| AWS::CloudFormation::WaitCondition | Defines the required signal count and timeout. |
| AWS::CloudFormation::WaitConditionHandle | Provides a presigned URL for sending signals. |
| Count | Number of success signals required. |
| Timeout | Maximum waiting period in seconds. |
| Handle | Reference to the WaitConditionHandle resource. |

### Example

```yaml
Resources:
  MyWaitHandle:
    Type: AWS::CloudFormation::WaitConditionHandle

  MyWaitCondition:
    Type: AWS::CloudFormation::WaitCondition
    DependsOn: MyEC2Instance
    Properties:
      Handle: !Ref MyWaitHandle
      Timeout: '600'
      Count: 1
```

The EC2 instance must be defined elsewhere in the template, and its initialization script must send the required signal to the wait condition handle.

### WaitCondition Workflow

```mermaid
flowchart TD
    A[Create WaitConditionHandle] --> B[Launch EC2 Instance]
    B --> C[Execute Configuration Script]
    C --> D[Send Signal to Presigned URL]
    D --> E{Success Signal Received?}
    E -->|Yes| F[WaitCondition Complete]
    E -->|Failure or Timeout| G[Stack Operation Failed]
    F --> H[Create Dependent Resources]
```

For EC2 instance and Auto Scaling Group initialization, AWS recommends using `CreationPolicy` with resource signaling instead of a separate WaitCondition where appropriate.

### CreationPolicy vs WaitCondition

| Feature | CreationPolicy | WaitCondition |
|---------|----------------|---------------|
| Configuration | Resource attribute | CloudFormation resource |
| Primary Purpose | Confirm resource initialization | Coordinate external configuration activities |
| Signaling | cfn-signal or SignalResource API | Presigned URL |
| Timeout Format | ISO 8601 duration | Seconds |
| Typical Use Case | EC2 and ASG initialization | External or custom configuration workflows |

## 5. UpdatePolicy

The `UpdatePolicy` attribute controls how CloudFormation performs updates to supported resources.

It is commonly used with Auto Scaling Groups to manage instance updates while minimizing application disruption.

### Auto Scaling Update Policies

| Policy | Description |
|--------|-------------|
| AutoScalingRollingUpdate | Updates instances in batches. |
| AutoScalingReplacingUpdate | Controls whether the entire Auto Scaling Group is replaced. |
| AutoScalingScheduledAction | Controls how scheduled scaling actions interact with stack updates. |

### AutoScalingRollingUpdate

Performs rolling updates by replacing instances in batches rather than updating the entire group simultaneously.

```yaml
UpdatePolicy:
  AutoScalingRollingUpdate:
    MinInstancesInService: 2
    MaxBatchSize: 1
    PauseTime: PT5M
    WaitOnResourceSignals: true
```

### Configuration

| Property | Description |
|----------|-------------|
| MinInstancesInService | Minimum number of instances that must remain in service during the update. |
| MaxBatchSize | Maximum number of instances updated in each batch. |
| PauseTime | Waiting period for each batch. |
| WaitOnResourceSignals | Requires successful resource signals before continuing the update. |

When `WaitOnResourceSignals` is enabled, the instances must send the required signals using a mechanism such as `cfn-signal`.

The Auto Scaling Group must have sufficient capacity and appropriate configuration to support the rolling update.

Rolling updates help minimize downtime but do not guarantee zero downtime.

### AutoScalingReplacingUpdate

Controls whether CloudFormation replaces the entire Auto Scaling Group during an applicable update.

```yaml
UpdatePolicy:
  AutoScalingReplacingUpdate:
    WillReplace: true
```

CloudFormation creates a replacement Auto Scaling Group before removing the original group after a successful update.

### AutoScalingScheduledAction

Controls how CloudFormation handles Auto Scaling Group capacity properties when scheduled scaling actions are configured.

```yaml
UpdatePolicy:
  AutoScalingScheduledAction:
    IgnoreUnmodifiedGroupSizeProperties: true
```

This prevents CloudFormation from resetting unchanged group size properties that may have been modified by scheduled scaling actions.

## 6. UpdateReplacePolicy

The `UpdateReplacePolicy` attribute controls what happens to an existing physical resource when a stack update requires resource replacement.

For example, changing the AMI ID of an EC2 instance requires CloudFormation to replace the instance.

### UpdateReplacePolicy Options

| Option | Description |
|--------|-------------|
| Delete | Deletes the original resource after replacement. This is the default behavior. |
| Retain | Preserves the original resource after replacement. |
| Snapshot | Creates a snapshot of a supported resource before deleting it. |

### Example – EBS Volume

```yaml
Resources:
  MyVolume:
    Type: AWS::EC2::Volume
    DeletionPolicy: Snapshot
    UpdateReplacePolicy: Snapshot

    Properties:
      AvailabilityZone: !Select [0, !GetAZs '']
      Size: 20
      VolumeType: gp3
```

In this example:

- `DeletionPolicy: Snapshot` creates a snapshot when the volume is deleted as part of stack deletion or resource removal.
- `UpdateReplacePolicy: Snapshot` creates a snapshot of the original volume when an update requires its replacement.

The Snapshot option is supported only for specific resource types. An EC2 instance itself does not support this option; its EBS volumes can be protected separately.

## DeletionPolicy vs UpdateReplacePolicy

| Feature | DeletionPolicy | UpdateReplacePolicy |
|---------|----------------|---------------------|
| Trigger | Stack deletion or resource removal | Resource replacement during an update |
| Default Behavior | Delete for most resources | Delete |
| Delete Option | Supported | Supported |
| Retain Option | Supported | Supported |
| Snapshot Option | Supported resource types only | Supported resource types only |
| RetainExceptOnCreate | Supported | Not supported |
| Primary Purpose | Protect resources during deletion | Protect original resources during replacement |

Both attributes can be configured on the same resource to protect data throughout its lifecycle.

## Resource Lifecycle Summary

| Lifecycle Stage | Attribute / Resource | Responsibility |
|-----------------|----------------------|----------------|
| Resource Ordering | DependsOn | Ensures resources are created in the required order. |
| Resource Initialization | CreationPolicy | Waits for successful initialization. |
| External Configuration | WaitCondition | Waits for external success or failure signals. |
| Resource Update | UpdatePolicy | Controls supported resource update behavior. |
| Resource Replacement | UpdateReplacePolicy | Controls the fate of the original resource. |
| Resource Deletion | DeletionPolicy | Controls resource deletion or retention. |

## Key Points for the AWS Certification Exam

- `CreationPolicy` prevents a resource from reaching `CREATE_COMPLETE` until the required success signals are received.
- `cfn-init` configures resources, while `cfn-signal` communicates initialization status.
- `DependsOn` defines explicit resource dependencies.
- `WaitConditionHandle` provides a presigned URL for receiving signals.
- `DeletionPolicy` controls resource behavior during stack deletion or removal from a template.
- The default DeletionPolicy is `Delete` for most resources, with specific exceptions such as RDS.
- `UpdatePolicy` controls how supported resources are updated.
- `AutoScalingRollingUpdate` updates Auto Scaling Group instances in batches.
- `UpdateReplacePolicy` controls what happens to the original resource during replacement.
- The `Snapshot` option is available only for supported resource types.
- Retained resources and snapshots may continue to incur AWS charges.

## Best Practices

- Use CreationPolicy and cfn-signal to validate application readiness.
- Define explicit dependencies only when implicit dependencies are insufficient.
- Use DeletionPolicy to protect persistent and business-critical resources.
- Use UpdateReplacePolicy to protect data during resource replacement.
- Configure rolling updates to minimize application disruption.
- Review CloudFormation change sets before applying infrastructure updates.
- Configure appropriate initialization and update timeouts.
- Monitor and clean up retained resources and snapshots when no longer required.

## References

- [CreationPolicy Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-creationpolicy.html)
- [DeletionPolicy Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)
- [DependsOn Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-dependson.html)
- [WaitCondition Resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-waitcondition.html)
- [WaitConditionHandle Resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-waitconditionhandle.html)
- [UpdatePolicy Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatepolicy.html)
- [UpdateReplacePolicy Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatereplacepolicy.html)
- [CloudFormation cfn-signal Helper Script](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/cfn-signal.html)
