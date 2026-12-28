# AWS CloudFormation – Cross-Stack References

## What are Cross-Stack References?

Cross-stack references allow resources created in one CloudFormation stack to be referenced and used by another stack.

Instead of defining the entire infrastructure in a single template, infrastructure can be divided into smaller, reusable, and independently managed stacks.

For example:

- Networking Stack – VPC, subnets, route tables, and security groups.
- Load Balancer Stack – Application Load Balancer, listener, and target group.
- Compute Stack – Launch template, IAM role, and Auto Scaling Group.

## Benefits

- Modular infrastructure design.
- Reusable infrastructure components.
- Separation of responsibilities.
- Improved template maintainability.
- Reduced duplication of infrastructure configurations.
- Independent stack lifecycle management, subject to cross-stack dependencies.

## How Cross-Stack References Work

CloudFormation uses the `Export` property in the Outputs section and the `Fn::ImportValue` intrinsic function to share values between stacks.

```mermaid
flowchart LR
    A[VPC Stack] -->|Networking Exports| B[ALB Stack]
    A -->|Networking Exports| C[ASG Stack]
    B -->|Target Group ARN| C
```

### Exporting Values

The following example exports the VPC ID from the networking stack.

```yaml
Outputs:
  VPCId:
    Description: VPC ID
    Value: !Ref VPC
    Export:
      Name: !Sub "${VpcName}-VPCId"
```

The `Fn::Sub` intrinsic function dynamically generates the export name using the `VpcName` parameter.

For example, if `VpcName` is `MyVPC`, the export name becomes `MyVPC-VPCId`.

### Importing Values

Another stack can import the exported VPC ID.

```yaml
VpcId: !ImportValue
  'Fn::Sub': "${VpcName}-VPCId"
```

This eliminates the need to manually retrieve and hardcode the VPC ID.

## Exporting and Importing Multiple Values

CloudFormation outputs can represent multiple resource IDs as a comma-separated string.

### Export Public Subnet IDs

```yaml
Outputs:
  PublicSubnets:
    Description: Public Subnet IDs
    Value: !Join [",", [!Ref PublicSubnet1, !Ref PublicSubnet2]]
    Export:
      Name: !Sub "${VpcName}-PublicSubnets"
```

### Import Public Subnet IDs

```yaml
Subnets:
  !Split
    - ","
    - !ImportValue
        'Fn::Sub': "${VpcName}-PublicSubnets"
```

The `Fn::Join` function combines multiple subnet IDs into a string, while `Fn::Split` converts the imported string back into a list.

## Intrinsic Functions Used

| Function | Purpose |
|----------|---------|
| Ref | Retrieves parameter values or resource reference values. |
| Fn::GetAtt | Retrieves a specific resource attribute. |
| Fn::Sub | Substitutes variables within a string. |
| Fn::ImportValue | Imports a value exported by another stack. |
| Fn::Join | Combines multiple values into a single string. |
| Fn::Split | Splits a string into a list of values. |
| Fn::GetAZs | Retrieves available Availability Zones. |
| Fn::Select | Selects an item from a list. |
| Fn::Base64 | Encodes EC2 User Data. |

## Cross-Stack Reference Limitations

- Export names must be unique within an AWS account and Region.
- `Fn::ImportValue` references must be within the same AWS account and Region.
- An exported value cannot be modified or removed while another stack imports it.
- A stack cannot be deleted while its exported values are being used by another stack.
- Dependent stacks must be deployed and deleted in the appropriate order.

## Stack Deployment and Deletion Order

| Operation | Order |
|-----------|-------|
| Deployment | VPC → ALB → ASG |
| Deletion | ASG → ALB → VPC |

## Best Practices

- Separate infrastructure into logical stacks.
- Use consistent export naming conventions.
- Use parameters instead of hardcoded resource identifiers.
- Document dependencies between stacks.
- Avoid circular stack dependencies.
- Review dependent stacks before modifying exported values.
- Store CloudFormation templates in version control.

## Hands-on Lab

[Deploy a Multi-AZ Web Application Using CloudFormation Cross-Stack References](labs/cross-stack-deployment/README.md)

## References

- [CloudFormation Cross-Stack References](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/walkthrough-crossstackref.html)
- [Fn::ImportValue](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/intrinsic-function-reference-importvalue.html)
- [CloudFormation Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html)
- [CloudFormation Intrinsic Functions](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/intrinsic-function-reference.html)
