# Lab – Deploy an EC2 Instance Using AWS CloudFormation

## Objective

Deploy an Amazon EC2 instance using a CloudFormation template, monitor the stack creation process, validate the deployed resources, and delete the stack.

## AWS Services Used

- AWS CloudFormation
- Amazon EC2
- Amazon VPC
- Amazon S3

## Lab Configuration

| Configuration | Value |
|---------------|-------|
| AWS Region | US East (N. Virginia) – us-east-1 |
| Stack Name | MyFirstEC2Instance |
| Template Format | YAML |
| AMI | Amazon Linux 2023 |
| Instance Type | t2.micro |
| Instance Name | MyFirstCFNInstance |
| VPC | Default VPC |
| Subnet | Automatically selected default subnet |
| Security Group | Default security group |
| Failure Behavior | Roll back all stack resources |

## 1. Prepare the CloudFormation Template

Download the EC2 CloudFormation template from the course GitHub repository or create the following YAML template.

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

### Identify the AMI ID

1. Navigate to the Amazon EC2 console.
2. Select the appropriate AWS Region.
3. Click **Launch instances**.
4. Select the Amazon Linux 2023 AMI.
5. Copy the AMI ID.
6. Replace the placeholder `ImageId` in the CloudFormation template.
7. Save the YAML file.

AMI IDs are Region-specific. Ensure that the selected AMI exists in the Region where the stack will be deployed.

## 2. Create the CloudFormation Stack

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select **Create stack → With new resources (standard)**.
3. Select **Choose an existing template**.
4. Select **Upload a template file**.
5. Upload the YAML template.
6. Click **Next**.
7. Enter the stack name: `MyFirstEC2Instance`.
8. Click **Next**.

CloudFormation uploads the template to an Amazon S3 bucket as part of the console upload process.

### Template Source Options

CloudFormation supports multiple ways to provide templates.

| Option | Description |
|--------|-------------|
| Amazon S3 URL | Reference a template stored in an S3 bucket. |
| Upload a template file | Upload a JSON or YAML template from a local computer. |
| Git Sync | Synchronize stack deployments with a supported Git repository. |
| Infrastructure Composer | Visually design infrastructure and generate CloudFormation templates. |

## 3. Configure Stack Options

Review the following stack configuration options.

| Option | Description |
|--------|-------------|
| Parameters | Provide custom input values defined in the template. |
| Tags | Associate key-value pairs with the stack and supported resources. |
| IAM Service Role | Specify an IAM role that CloudFormation assumes to manage resources. |
| Rollback Configuration | Determine how CloudFormation handles deployment failures. |
| Deletion Policy | Control resource retention or deletion behavior through template configuration. |

For this lab:

- No template parameters are defined.
- No dedicated CloudFormation service role is specified.
- Select **Roll back all stack resources** as the provisioning failure behavior.
- Retain the remaining default settings.

Review the stack configuration and click **Submit**.

## 4. Monitor Stack Creation

Navigate to the stack's **Events** tab to monitor the provisioning process.

| Stack Status | Description |
|--------------|-------------|
| `CREATE_IN_PROGRESS` | CloudFormation is provisioning resources. |
| `CREATE_COMPLETE` | Stack or resource creation completed successfully. |
| `CREATE_FAILED` | Resource creation failed. |
| `ROLLBACK_IN_PROGRESS` | CloudFormation is rolling back a failed stack creation. |
| `ROLLBACK_COMPLETE` | Rollback completed successfully. |

Wait until the stack reaches `CREATE_COMPLETE`.

The **Resources** tab displays the resources managed by the stack, including their logical IDs, physical IDs, resource types, and statuses.

## 5. Validate the EC2 Instance

1. Navigate to **Amazon EC2 → Instances**.
2. Locate the instance named `MyFirstCFNInstance`.
3. Verify the instance configuration.
4. Wait for the instance to enter the running state and pass its status checks.
5. Connect using EC2 Instance Connect, provided the required network access and permissions are configured.

### Default Resource Behavior

The CloudFormation template does not explicitly define a VPC, subnet, or security group.

In the course demonstration, EC2 used the following default resources:

| Resource | Behavior |
|----------|----------|
| VPC | Default VPC |
| Subnet | An available default subnet |
| Availability Zone | Determined by the selected subnet |
| Security Group | Default security group associated with the VPC |
| Public IPv4 Address | Assigned based on the subnet configuration |

This behavior depends on the availability and configuration of the default VPC and its resources.

### Security Considerations

In the course demonstration, the default security group had previously been modified to allow SSH and HTTP traffic.

By default, a VPC's default security group does not allow unrestricted inbound SSH or HTTP traffic.

For production environments:

- Explicitly define the VPC, subnet, and security groups.
- Avoid relying on default network configurations.
- Restrict inbound access to authorized sources.
- Prefer AWS Systems Manager Session Manager for administrative access where appropriate.

## 6. Delete the CloudFormation Stack

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select `MyFirstEC2Instance`.
3. Click **Delete**.
4. Confirm stack deletion.
5. Monitor the deletion process under the **Events** tab.

| Stack Status | Description |
|--------------|-------------|
| `DELETE_IN_PROGRESS` | CloudFormation is deleting stack resources. |
| `DELETE_COMPLETE` | Stack deletion completed successfully. |
| `DELETE_FAILED` | One or more resources could not be deleted. |

CloudFormation terminates the EC2 instance as part of the stack deletion process.

Resources configured with a retention policy may remain after stack deletion.

## 7. Validation and Cleanup Checklist

- [ ] CloudFormation stack reached `CREATE_COMPLETE`.
- [ ] EC2 instance was successfully provisioned.
- [ ] Instance type and AMI matched the template.
- [ ] Instance name tag was applied correctly.
- [ ] Default VPC, subnet, and security group configurations were verified.
- [ ] EC2 Instance Connect connectivity was validated, where configured.
- [ ] CloudFormation stack was deleted successfully.
- [ ] EC2 instance termination was verified.
- [ ] No unintended billable resources remain.

## Key Learnings

- CloudFormation provisions AWS resources using declarative JSON or YAML templates.
- Resources are created and managed collectively as a stack.
- The Events tab provides visibility into resource creation, failures, rollback, and deletion.
- EC2 may use default networking resources when network properties are not explicitly defined.
- Stack deletion simplifies infrastructure cleanup.
- Explicit resource configurations improve security, consistency, and repeatability.

## References

- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Creating a CloudFormation Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-create-stack.html)
- [AWS::EC2::Instance Resource Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html)
- [AWS Infrastructure Composer](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/what-is-composer.html)
- [CloudFormation DeletionPolicy Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)
- [Default VPC](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html)
