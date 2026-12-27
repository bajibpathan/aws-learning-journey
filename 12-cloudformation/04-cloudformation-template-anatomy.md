# AWS CloudFormation – Template Anatomy

## CloudFormation Template Structure

A CloudFormation template consists of several sections that define infrastructure resources, input parameters, conditional logic, resource configurations, and output values.

Templates can be written in JSON or YAML.

| Section | Description | Required |
|---------|-------------|----------|
| AWSTemplateFormatVersion | Specifies the template format version. | No |
| Description | Describes the purpose of the template. | No |
| Metadata | Provides additional information about the template. | No |
| Parameters | Accepts user-defined input values. | No |
| Mappings | Defines lookup tables for configuration values. | No |
| Conditions | Controls resource creation and configuration based on conditions. | No |
| Resources | Defines the AWS resources to be provisioned. | Yes |
| Outputs | Returns useful information about deployed resources. | No |
| Transform | Processes or expands templates before deployment. | No |

The `Resources` section is the only mandatory section of a standard CloudFormation template.

## 1. AWSTemplateFormatVersion

Identifies the CloudFormation template format version.

The supported template format version is `2010-09-09`.

### YAML

```yaml
AWSTemplateFormatVersion: '2010-09-09'
```

### JSON

```json
{
  "AWSTemplateFormatVersion": "2010-09-09"
}
```

Although optional, including the template format version is recommended.

## 2. Description

Provides information about the purpose of the CloudFormation template.

When included, the description must follow the template format version section, if that section is present.

```yaml
Description: >
  Deploy an EC2 instance using AWS CloudFormation.
```

Including a meaningful description improves template readability and maintainability.

## 3. Metadata

Provides additional information about the template or its resources.

Metadata can be used for:

- Providing documentation and descriptive information.
- Organizing parameters in the AWS Management Console.
- Providing configuration information to tools such as `cfn-init`.

### Example

```yaml
Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: EC2 Configuration
        Parameters:
          - InstanceType

    ParameterLabels:
      InstanceType:
        default: Select EC2 Instance Type
```

The `AWS::CloudFormation::Interface` metadata key controls how parameters are grouped and displayed in the CloudFormation console.

Metadata does not directly provision infrastructure resources.

## 4. Parameters

Parameters allow users to provide input values when creating or updating a CloudFormation stack.

They improve template flexibility and reusability by avoiding hardcoded configuration values.

```yaml
Parameters:
  InstanceType:
    Type: String
    Default: t2.micro
    AllowedValues:
      - t2.micro
      - t3.micro
      - t3.small
    Description: Select the EC2 instance type
```

### Parameter Properties

| Property | Description |
|----------|-------------|
| Type | Specifies the parameter data type. |
| Default | Defines the default value. |
| AllowedValues | Restricts input to a predefined set of values. |
| Description | Describes the purpose of the parameter. |

If the user does not provide a value, CloudFormation uses the default value when one is defined.

Parameters can be referenced using the `Ref` intrinsic function.

```yaml
InstanceType: !Ref InstanceType
```

## 5. Mappings

Mappings define static lookup tables that associate keys with configuration values.

A common use case is selecting Region-specific AMI IDs.

```yaml
Mappings:
  RegionMap:
    us-east-1:
      AMI: ami-xxxxxxxxxxxxxxxxx
    eu-west-2:
      AMI: ami-yyyyyyyyyyyyyyyyy
    ap-south-1:
      AMI: ami-zzzzzzzzzzzzzzzzz
```

The appropriate AMI can be retrieved using the `Fn::FindInMap` intrinsic function.

```yaml
ImageId: !FindInMap
  - RegionMap
  - !Ref AWS::Region
  - AMI
```

CloudFormation identifies the Region where the stack is being deployed and retrieves the corresponding AMI ID.

### Common Use Cases

- Region-specific AMI IDs.
- Environment-specific configuration values.
- Reusable templates across multiple Regions.

Mappings contain predefined values and must be maintained when those values change.

## 6. Conditions

Conditions control whether resources are created or whether specific property values are applied.

They are commonly used to support different environments using a single template.

```yaml
Parameters:
  Environment:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - test
      - prod

Conditions:
  IsProduction: !Equals
    - !Ref Environment
    - prod

Resources:
  ProductionBucket:
    Type: AWS::S3::Bucket
    Condition: IsProduction
```

In this example, the S3 bucket is created only when the `Environment` parameter is set to `prod`.

### Conditional Intrinsic Functions

| Function | Description |
|----------|-------------|
| Fn::Equals | Compares two values. |
| Fn::And | Returns true when all conditions are true. |
| Fn::Or | Returns true when at least one condition is true. |
| Fn::Not | Reverses a condition. |
| Fn::If | Returns a value based on whether a condition is true or false. |

## 7. Resources

The Resources section defines the AWS infrastructure components that CloudFormation provisions and manages.

```yaml
Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-xxxxxxxxxxxxxxxxx
      InstanceType: !Ref InstanceType
      Tags:
        - Key: Name
          Value: MyCFNInstance
```

### Resource Components

| Component | Description |
|-----------|-------------|
| Logical ID | Unique identifier for the resource within the template. |
| Type | Specifies the AWS resource type. |
| Properties | Defines resource-specific configuration values. |

In this example:

- `MyEC2Instance` is the logical ID.
- `AWS::EC2::Instance` is the resource type.
- `ImageId`, `InstanceType`, and `Tags` are resource properties.
- `!Ref InstanceType` retrieves the value supplied through the parameter.

Resource properties vary depending on the AWS resource type.

## 8. Outputs

Outputs return useful information about resources after a stack is created or updated.

Common output values include resource IDs, public IP addresses, load balancer DNS names, and application endpoints.

```yaml
Outputs:
  InstanceID:
    Description: EC2 Instance ID
    Value: !Ref MyEC2Instance

  InstancePublicIP:
    Description: Public IP address of the EC2 instance
    Value: !GetAtt MyEC2Instance.PublicIp
```

Output values can be viewed under the **Outputs** tab of the CloudFormation stack.

Avoid exposing passwords, credentials, or other sensitive information through outputs.

## 9. Transform

The Transform section instructs CloudFormation to process or expand template definitions before provisioning resources.

Transforms simplify complex templates and support reusable infrastructure definitions.

### AWS::Include

The `AWS::Include` transform allows external template snippets stored in Amazon S3 to be included within a CloudFormation template.

```yaml
Resources:
  Fn::Transform:
    Name: AWS::Include
    Parameters:
      Location: s3://my-template-bucket/security-groups.yaml
```

This is useful for reusing common infrastructure configurations, such as security group definitions.

### AWS::Serverless

The AWS Serverless Application Model (SAM) transform provides simplified syntax for defining serverless applications.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Transform: AWS::Serverless-2016-10-31

Description: Simple serverless application

Resources:
  HelloFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      Runtime: python3.13
      CodeUri: s3://my-code-bucket/hello-function.zip
      MemorySize: 128
      Timeout: 10
      Events:
        HelloAPI:
          Type: Api
          Properties:
            Path: /hello
            Method: get
```

The SAM transform expands the simplified definition into the underlying CloudFormation resources.

Depending on the configuration, SAM can automatically generate:

- Lambda functions.
- API Gateway resources and methods.
- IAM execution roles.
- Lambda invocation permissions.

This reduces the amount of code required to define serverless infrastructure.

---

## CloudFormation Intrinsic Functions

Intrinsic functions allow CloudFormation to retrieve values, reference resources, and dynamically configure infrastructure.

### 1. Ref

The `Ref` function returns the value of a parameter or the reference value of a resource.

```yaml
InstanceType: !Ref InstanceType
```

For AWS resources, the returned value depends on the resource type.

| Reference | Returned Value |
|-----------|----------------|
| `!Ref InstanceType` | Parameter value |
| `!Ref MyEC2Instance` | EC2 instance ID |
| `!Ref MyVPC` | VPC ID |
| `!Ref MySubnet` | Subnet ID |
| `!Ref MyEIP` | Elastic IP address |

### 2. Fn::GetAtt

The `Fn::GetAtt` function retrieves a specific attribute of an AWS resource.

```yaml
!GetAtt MyEC2Instance.PublicIp
```

### Example – NAT Gateway

```yaml
Resources:
  NatIP:
    Type: AWS::EC2::EIP
    Properties:
      Domain: vpc

  NatGateway:
    Type: AWS::EC2::NatGateway
    Properties:
      SubnetId: !Ref PublicSubnet
      AllocationId: !GetAtt NatIP.AllocationId
```

In this example:

- `!Ref PublicSubnet` retrieves the subnet ID.
- `!GetAtt NatIP.AllocationId` retrieves the Elastic IP allocation ID required by the NAT Gateway.

The `PublicSubnet` resource must be defined elsewhere in the template.

### 3. Fn::FindInMap

The `Fn::FindInMap` function retrieves a value from a mapping defined within the template.

### Syntax

```yaml
!FindInMap [MapName, TopLevelKey, SecondLevelKey]
```

### Example

```yaml
ImageId: !FindInMap
  - RegionMap
  - !Ref AWS::Region
  - AMI
```

| Component | Description |
|-----------|-------------|
| RegionMap | Name of the mapping. |
| AWS::Region | Region where the stack is being deployed. |
| AMI | Configuration value to retrieve. |

`AWS::Region` is a CloudFormation pseudo parameter that automatically returns the current deployment Region.

### Intrinsic Function Comparison

| Function | Purpose |
|----------|---------|
| Ref | Retrieves a parameter value or resource-specific reference value. |
| Fn::GetAtt | Retrieves a specific resource attribute. |
| Fn::FindInMap | Retrieves a value from a predefined mapping. |

For example, referencing an Elastic IP resource using `Ref` returns its IP address, whereas using `Fn::GetAtt` with `AllocationId` returns its allocation ID.

---

## Complete CloudFormation Template Example

The following template combines the key sections discussed in this lesson.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: >
  Deploy an EC2 instance using parameters,
  mappings, conditions, and outputs.

Parameters:
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues:
      - t3.micro
      - t3.small
      - t3.medium

  Environment:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - prod

Mappings:
  RegionMap:
    us-east-1:
      AMI: ami-xxxxxxxxxxxxxxxxx
    eu-west-2:
      AMI: ami-yyyyyyyyyyyyyyyyy

Conditions:
  IsProduction: !Equals
    - !Ref Environment
    - prod

Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !FindInMap
        - RegionMap
        - !Ref AWS::Region
        - AMI
      InstanceType: !Ref InstanceType
      Monitoring: !If
        - IsProduction
        - true
        - false
      Tags:
        - Key: Name
          Value: MyCFNInstance
        - Key: Environment
          Value: !Ref Environment

Outputs:
  InstanceID:
    Description: EC2 Instance ID
    Value: !Ref MyEC2Instance

  InstancePrivateIP:
    Description: EC2 Private IP Address
    Value: !GetAtt MyEC2Instance.PrivateIp
```

This template demonstrates:

- User-defined instance types through parameters.
- Region-specific AMI selection through mappings.
- Conditional detailed monitoring for production environments.
- Dynamic resource configuration using intrinsic functions.
- Resource identification through outputs.

Replace the placeholder AMI IDs with valid Region-specific AMI IDs before deployment.

## Best Practices

- Use descriptive logical IDs and parameter names.
- Use parameters to improve template reusability.
- Use mappings for predefined configuration values.
- Use conditions to support multiple environments.
- Use intrinsic functions instead of hardcoding resource identifiers.
- Avoid exposing sensitive information in metadata and outputs.
- Store templates in version control.
- Validate templates before deployment.

## References

- [CloudFormation Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)
- [CloudFormation Parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html)
- [CloudFormation Mappings](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html)
- [CloudFormation Conditions](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/conditions-section-structure.html)
- [CloudFormation Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html)
- [CloudFormation Transform](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/transform-section-structure.html)
- [CloudFormation Intrinsic Functions](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/intrinsic-function-reference.html)
- [AWS Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
