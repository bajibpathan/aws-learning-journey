# AWS CloudFormation – Nested Stacks

## What are Nested Stacks?

Nested stacks are CloudFormation stacks created within another CloudFormation stack using the `AWS::CloudFormation::Stack` resource type.

Nested stacks allow complex infrastructure templates to be divided into smaller, modular, and reusable templates.

Instead of repeatedly defining the same infrastructure resources across multiple templates, common infrastructure configurations can be maintained in dedicated templates and referenced whenever required.

For example, an application architecture can be divided into:

- VPC Stack – Networking infrastructure.
- ALB Stack – Application load balancing.
- EC2 Stack – Compute infrastructure.
- Database Stack – Database infrastructure.

These individual templates can be combined using a parent template to deploy the complete application infrastructure.

## Benefits of Nested Stacks

- Modular infrastructure architecture.
- Reusable templates across multiple projects.
- Reduced code duplication.
- Consistent and repeatable deployments.
- Simplified management of complex infrastructure.
- Centralized parameter management.
- Improved template readability and maintainability.
- Centralized infrastructure lifecycle management.

## Nested Stack Architecture

```mermaid
flowchart TD
    A[Parent Stack] --> B[VPC Child Stack]
    A --> C[EC2 Child Stack]
    B -->|VPC and Subnet IDs| C
```

### Components

| Component | Description |
|-----------|-------------|
| Parent Template | Defines the overall infrastructure architecture and references child templates. |
| Parent Stack | Manages the deployment and lifecycle of nested stacks. |
| Child Template | Defines a specific infrastructure component. |
| Child Stack | A stack created and managed through the parent stack. |
| Parameters | Pass configuration values from the parent template to child templates. |
| Outputs | Return resource information from child stacks. |
| TemplateURL | Specifies the Amazon S3 URL of a child template. |

A child stack can also contain additional nested stacks, allowing further modularization.

## AWS::CloudFormation::Stack Resource

The `AWS::CloudFormation::Stack` resource type is used to create a nested stack.

```yaml
Resources:
  VPCStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://my-bucket.s3.amazonaws.com/vpc.yaml
      Parameters:
        VpcName: !Ref VpcName
        VpcCidr: !Ref VpcCidr
```

### Resource Properties

| Property | Description |
|----------|-------------|
| TemplateURL | Location of the child CloudFormation template in Amazon S3. |
| Parameters | Input values passed to the child template. |
| TimeoutInMinutes | Optional timeout for nested stack creation. |
| Tags | Optional tags associated with the nested stack. |

## Passing Parameters to Child Stacks

Parameters can be defined centrally in the parent template and passed to individual child templates.

### Parent Template

```yaml
Parameters:
  VpcName:
    Type: String
    Default: NestedVPC

  VpcCidr:
    Type: String
    Default: 10.0.0.0/16

Resources:
  VPCStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://my-bucket.s3.amazonaws.com/vpc.yaml
      Parameters:
        VpcName: !Ref VpcName
        VpcCidr: !Ref VpcCidr
```

### Child Template

```yaml
Parameters:
  VpcName:
    Type: String

  VpcCidr:
    Type: String

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCidr
      Tags:
        - Key: Name
          Value: !Ref VpcName
```

The user provides parameter values when deploying the parent stack. CloudFormation passes those values to the corresponding child stack.

There is no need to manually provide the same parameter values again.

## Retrieving Nested Stack Outputs

A child stack can return resource information through its `Outputs` section.

### VPC Child Template

```yaml
Outputs:
  VPCId:
    Description: VPC ID
    Value: !Ref VPC

  PublicSubnet1Id:
    Description: Public Subnet 1 ID
    Value: !Ref PublicSubnet1

  PublicSubnet2Id:
    Description: Public Subnet 2 ID
    Value: !Ref PublicSubnet2
```

The parent template can retrieve these values using the `Fn::GetAtt` intrinsic function.

```yaml
Resources:
  EC2Stack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://my-bucket.s3.amazonaws.com/ec2.yaml
      Parameters:
        VpcId: !GetAtt VPCStack.Outputs.VPCId
        Subnet1Id: !GetAtt VPCStack.Outputs.PublicSubnet1Id
        Subnet2Id: !GetAtt VPCStack.Outputs.PublicSubnet2Id
        InstanceType: !Ref InstanceType
```

### Syntax

```yaml
!GetAtt NestedStackLogicalId.Outputs.OutputName
```

Unlike cross-stack references, nested stack outputs can be accessed through the parent stack without defining globally named exports.

## Nested Stack Dependencies

CloudFormation automatically determines dependencies based on resource references.

In this example, the EC2 stack requires the VPC ID and subnet IDs generated by the VPC stack.

Therefore, CloudFormation creates the VPC stack before creating the EC2 stack.

```mermaid
flowchart LR
    A[Deploy Parent Stack] --> B[Create VPC Stack]
    B --> C[Retrieve VPC Outputs]
    C --> D[Create EC2 Stack]
    D --> E[Parent Stack CREATE_COMPLETE]
```

## Nested Stack Lifecycle Management

| Operation | Behavior |
|-----------|----------|
| Create | Deploying the parent stack creates the referenced child stacks. |
| Update | Updating the parent stack can apply changes to affected child stacks. |
| Rollback | CloudFormation coordinates rollback operations across affected nested stacks. |
| Delete | Deleting the parent stack normally deletes its nested stacks and managed resources. |

Updating a child template stored in S3 does not automatically update running infrastructure. A stack update must be initiated.

Nested stacks should generally be updated through their parent stack.

---

## Lab – Deploy VPC and EC2 Using Nested Stacks

### Objective

Deploy a VPC with two public subnets and two EC2 web servers using a parent CloudFormation template and two nested child templates.

### Lab Configuration

| Configuration | Value |
|---------------|-------|
| AWS Region | US East (N. Virginia) – us-east-1 |
| Parent Stack | RitualRoastNestedStack |
| VPC Name | NestedVPC |
| Availability Zones | 2 |
| Public Subnets | 2 |
| EC2 Instances | 2 |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| Application | Hello World web page |
| Protocol | HTTP – Port 80 |
| Template Storage | Amazon S3 |

### Template Structure

```text
nested-stack-deployment/
├── parent-stack.yaml
├── vpc-stack.yaml
└── ec2-stack.yaml
```

### Template Responsibilities

| Template | Responsibility |
|----------|----------------|
| parent-stack.yaml | Defines input parameters, references child templates, and manages dependencies. |
| vpc-stack.yaml | Creates the VPC, public subnets, internet gateway, route table, and subnet associations. |
| ec2-stack.yaml | Creates the security group and two EC2 web servers. |

## Architecture

```mermaid
flowchart TD
    User[Internet Users] --> IGW[Internet Gateway]

    subgraph VPC["VPC"]
        RT[Public Route Table]

        subgraph AZ1["Availability Zone 1"]
            subgraph Subnet1["Public Subnet 1"]
                EC2A[EC2 Web Server 1]
            end
        end

        subgraph AZ2["Availability Zone 2"]
            subgraph Subnet2["Public Subnet 2"]
                EC2B[EC2 Web Server 2]
            end
        end

        RT -. Associated .-> Subnet1
        RT -. Associated .-> Subnet2
    end

    IGW -->|HTTP 80| EC2A
    IGW -->|HTTP 80| EC2B
    RT -. Default Route .-> IGW
```

## 1. Prepare the Parent Template

The parent template defines the configuration parameters required by the VPC and EC2 child templates.

### Parameters

| Parameter | Purpose |
|-----------|---------|
| VpcName | Name of the VPC. |
| VpcCidr | CIDR block for the VPC. |
| Subnet1Cidr | CIDR block for Public Subnet 1. |
| Subnet2Cidr | CIDR block for Public Subnet 2. |
| InstanceType | EC2 instance type. |

The instance type parameter can provide a predefined list of supported values.

```yaml
InstanceType:
  Type: String
  Default: t3.micro
  AllowedValues:
    - t3.micro
    - t3.small
    - t3.medium
    - t3.large
  Description: Select the EC2 instance type
```

### Parent Stack Resources

```yaml
Resources:
  VPCStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://my-bucket.s3.amazonaws.com/vpc-stack.yaml
      Parameters:
        VpcName: !Ref VpcName
        VpcCidr: !Ref VpcCidr
        Subnet1Cidr: !Ref Subnet1Cidr
        Subnet2Cidr: !Ref Subnet2Cidr

  EC2Stack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://my-bucket.s3.amazonaws.com/ec2-stack.yaml
      Parameters:
        VpcId: !GetAtt VPCStack.Outputs.VPCId
        Subnet1Id: !GetAtt VPCStack.Outputs.PublicSubnet1Id
        Subnet2Id: !GetAtt VPCStack.Outputs.PublicSubnet2Id
        InstanceType: !Ref InstanceType
```

The parent stack passes user-defined parameters to the VPC stack and retrieves its outputs to configure the EC2 stack.

## 2. Prepare the VPC Child Template

The VPC child template provisions the networking infrastructure.

### Resources Provisioned

| Resource | Configuration |
|----------|---------------|
| VPC | CIDR block supplied by the parent stack. |
| Internet Gateway | Provides internet connectivity. |
| VPC Gateway Attachment | Attaches the internet gateway to the VPC. |
| Public Subnet 1 | First available Availability Zone. |
| Public Subnet 2 | Second available Availability Zone. |
| Public Route Table | Shared by both public subnets. |
| Default Public Route | 0.0.0.0/0 through the internet gateway. |
| Route Table Associations | Associates both public subnets with the public route table. |

### Dynamic Availability Zone Selection

```yaml
AvailabilityZone: !Select [0, !GetAZs '']
```

```yaml
AvailabilityZone: !Select [1, !GetAZs '']
```

This avoids hardcoding Availability Zone names.

Both public subnets are configured with:

```yaml
MapPublicIpOnLaunch: true
```

### Stack Outputs

The VPC child template returns the following values:

- VPC ID.
- Public Subnet 1 ID.
- Public Subnet 2 ID.

These outputs are consumed by the parent template and passed to the EC2 child stack.

## 3. Prepare the EC2 Child Template

The EC2 child template receives networking information and the instance type from the parent stack.

### Input Parameters

| Parameter | Source |
|-----------|--------|
| VpcId | VPC stack output |
| Subnet1Id | VPC stack output |
| Subnet2Id | VPC stack output |
| InstanceType | Parent stack parameter |

### Security Group Configuration

```yaml
InstanceSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Allow HTTP access
    VpcId: !Ref VpcId
    SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: 80
        ToPort: 80
        CidrIp: 0.0.0.0/0
```

The security group allows inbound HTTP traffic from the internet.

### EC2 Instance Configuration

| Configuration | EC2 Instance 1 | EC2 Instance 2 |
|---------------|----------------|----------------|
| Subnet | Public Subnet 1 | Public Subnet 2 |
| Availability Zone | AZ 1 | AZ 2 |
| Instance Type | Parent parameter | Parent parameter |
| AMI | Amazon Linux 2023 | Amazon Linux 2023 |
| Security Group | InstanceSecurityGroup | InstanceSecurityGroup |
| Public IP | Enabled | Enabled |
| Web Server | Apache HTTPD | Apache HTTPD |

Update the AMI ID in both EC2 resource definitions to match the deployment Region.

### User Data

The EC2 instances use User Data to install and configure Apache.

Example for EC2 Instance 1:

```yaml
UserData:
  Fn::Base64: |
    #!/bin/bash
    dnf install -y httpd
    systemctl enable httpd
    systemctl start httpd
    echo "Hello World from EC2 in Subnet One" > /var/www/html/index.html
```

Example for EC2 Instance 2:

```yaml
UserData:
  Fn::Base64: |
    #!/bin/bash
    dnf install -y httpd
    systemctl enable httpd
    systemctl start httpd
    echo "Hello World from EC2 in Subnet Two" > /var/www/html/index.html
```

## 4. Upload Child Templates to Amazon S3

1. Navigate to the Amazon S3 console.
2. Create a general-purpose S3 bucket with a globally unique name.
3. Retain Block Public Access settings.
4. Upload the following child templates:
   - `vpc-stack.yaml`
   - `ec2-stack.yaml`
5. Copy the object URLs of both templates.
6. Update the corresponding `TemplateURL` properties in the parent template.
7. Save the parent template.

Ensure that the CloudFormation execution identity has the required permissions to retrieve the templates from Amazon S3.

The S3 bucket does not need to be publicly accessible.

## 5. Deploy the Parent Stack

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select **Create stack → With new resources (standard)**.
3. Select **Choose an existing template**.
4. Upload `parent-stack.yaml`.
5. Enter the stack name: `RitualRoastNestedStack`.
6. Review the VPC and subnet CIDR parameters.
7. Select `t3.micro` as the instance type.
8. Configure the required stack options.
9. Acknowledge any applicable CloudFormation capabilities.
10. Review and submit the stack.

### CloudFormation Capabilities

| Capability | Purpose |
|------------|---------|
| CAPABILITY_IAM | Acknowledges that the template may create IAM resources. |
| CAPABILITY_NAMED_IAM | Acknowledges that the template may create IAM resources with custom names. |
| CAPABILITY_AUTO_EXPAND | Acknowledges direct processing of templates containing macros, where applicable. |

The course demonstration includes capability acknowledgments. However, ordinary nested stacks do not inherently require `CAPABILITY_AUTO_EXPAND`, and IAM capabilities depend on the resources defined in the templates.

## 6. Monitor Stack Creation

Navigate to the CloudFormation Events and Resources tabs.

CloudFormation performs the following operations:

1. Creates the parent stack.
2. Retrieves the VPC child template from Amazon S3.
3. Creates the VPC nested stack.
4. Retrieves the VPC and subnet IDs.
5. Passes the required parameters to the EC2 nested stack.
6. Creates the security group and EC2 instances.
7. Completes the parent stack deployment.

The child stacks appear in the CloudFormation console with a **Nested** designation.

Wait until the parent and child stacks reach `CREATE_COMPLETE`.

## 7. Validate the Infrastructure

### VPC Validation

| Validation | Expected Result |
|------------|-----------------|
| VPC | Successfully created |
| Public Subnets | Two subnets across two AZs |
| Internet Gateway | Attached to the VPC |
| Public Route Table | Created |
| Default Route | 0.0.0.0/0 through the internet gateway |
| Subnet Associations | Both public subnets associated |
| Security Group | Inbound HTTP on port 80 |

### EC2 Validation

| Validation | Expected Result |
|------------|-----------------|
| Instance Count | 2 |
| Instance Type | t3.micro |
| Instance State | Running |
| Subnet Placement | One instance in each public subnet |
| Public IPv4 Addresses | Assigned |
| Web Server | Apache running |

### Application Validation

Copy the public IPv4 address of each EC2 instance and access it using HTTP.

EC2 Instance 1:

```text
http://<EC2-INSTANCE-1-PUBLIC-IP>
```

Expected response:

```text
Hello World from EC2 in Subnet One
```

EC2 Instance 2:

```text
http://<EC2-INSTANCE-2-PUBLIC-IP>
```

Expected response:

```text
Hello World from EC2 in Subnet Two
```

HTTPS is not configured in this lab.

CloudFormation stack creation alone does not guarantee successful User Data execution. Validate both web pages independently.

## 8. Cleanup

Unlike independently deployed stacks using cross-stack references, nested stacks can be removed through the parent stack.

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select the parent stack.
3. Click **Delete**.
4. Confirm stack deletion.
5. Monitor the deletion of both child stacks.
6. Verify that the EC2 instances have been terminated.
7. Verify that the VPC and associated networking resources have been deleted.
8. Delete the uploaded S3 objects and bucket if they are no longer required.

The manually created S3 bucket is not managed by the parent stack and must be cleaned up separately.

## Validation and Cleanup Checklist

- [ ] Parent and child templates prepared.
- [ ] Region-specific AMI IDs updated.
- [ ] Child templates uploaded to Amazon S3.
- [ ] Parent template updated with child template URLs.
- [ ] Parent stack deployed successfully.
- [ ] VPC nested stack created successfully.
- [ ] EC2 nested stack created successfully.
- [ ] Cross-nested-stack parameter passing validated.
- [ ] Two public subnets created across two Availability Zones.
- [ ] Two EC2 instances deployed successfully.
- [ ] Both web pages accessible over HTTP.
- [ ] Parent stack deleted.
- [ ] Child stacks deleted.
- [ ] EC2 instances terminated.
- [ ] S3 template storage cleaned up if no longer required.

---

## Nested Stacks vs Cross-Stack References

| Feature | Nested Stacks | Cross-Stack References |
|---------|---------------|------------------------|
| Architecture | Parent-child relationship | Independently deployed stacks |
| Resource Type | AWS::CloudFormation::Stack | Standard CloudFormation resources |
| Value Sharing | Parameters and nested stack outputs | Export and Fn::ImportValue |
| Output Retrieval | Fn::GetAtt | Fn::ImportValue |
| Deployment | Managed through the parent stack | Stacks deployed separately |
| Dependencies | Managed through resource references | Managed through exported and imported values |
| Updates | Generally managed through the parent stack | Managed independently, subject to dependencies |
| Deletion | Delete the parent stack | Delete stacks in reverse dependency order |
| Template Storage | Child templates referenced through S3 URLs | Templates supplied during individual deployments |
| Best Use Case | Modular components of a unified application | Shared infrastructure with separate lifecycles |

### When to Use Nested Stacks

Use nested stacks when infrastructure components belong to a single application and need to be deployed and managed together.

### When to Use Cross-Stack References

Use cross-stack references when infrastructure components have separate lifecycles or need to be shared across multiple independently managed applications.

## Best Practices

- Divide complex infrastructure into logical, reusable child templates.
- Define common input parameters in the parent template.
- Use child stack outputs instead of hardcoding resource IDs.
- Allow CloudFormation to manage dependencies through resource references.
- Manage nested stack updates through the parent stack.
- Store and version CloudFormation templates in Git.
- Keep child templates in private S3 buckets.
- Use versioned or uniquely named S3 objects for repeatable deployments.
- Use parameters or SSM public parameters for Region-specific AMI IDs.
- Review nested stack change sets before updating production infrastructure.
- Deploy production web servers in private subnets behind a load balancer.
- Use `cfn-signal` with a `CreationPolicy` when application initialization must complete before deployment succeeds.

## References

- [Working with Nested Stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-nested-stacks.html)
- [AWS::CloudFormation::Stack Resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudformation-stack.html)
- [Fn::GetAtt](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/intrinsic-function-reference-getatt.html)
- [Fn::GetAZs](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/intrinsic-function-reference-getavailabilityzones.html)
- [Fn::Select](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/intrinsic-function-reference-select.html)
- [CloudFormation Parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html)
- [CloudFormation Cross-Stack References](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/walkthrough-crossstackref.html)
