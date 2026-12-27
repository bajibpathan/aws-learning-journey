# AWS CloudFormation – Metadata and Helper Scripts

## CloudFormation Metadata

Metadata is an optional component of a CloudFormation template that provides additional information about the template or individual resources.

CloudFormation supports two levels of metadata:

| Metadata Type | Description |
|---------------|-------------|
| Template-Level Metadata | Provides additional information about the entire template and controls parameter presentation in the CloudFormation console. |
| Resource-Level Metadata | Provides configuration information associated with a specific resource, which can be consumed by helper scripts such as `cfn-init`. |

## 1. Template-Level Metadata

Template-level metadata is defined at the top level of a CloudFormation template.

The `AWS::CloudFormation::Interface` metadata key improves the user experience in the AWS Management Console by organizing parameters into logical groups and providing meaningful labels.

### Example

```yaml
Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: EC2 Configuration
        Parameters:
          - InstanceType
          - KeyName

    ParameterLabels:
      InstanceType:
        default: Choose your instance type
      KeyName:
        default: Select your key pair
```

| Component | Description |
|-----------|-------------|
| ParameterGroups | Organizes related parameters into logical groups. |
| ParameterLabels | Provides user-friendly display names for parameters. |

The parameters referenced in the metadata must be defined in the `Parameters` section of the template.

This metadata improves console usability without changing the underlying parameter names or resource configurations.

## 2. Resource-Level Metadata

Resource-level metadata is defined within an individual resource block.

The `AWS::CloudFormation::Init` metadata key provides configuration instructions that can be processed by the `cfn-init` helper script.

### Example

```yaml
Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance

    Metadata:
      AWS::CloudFormation::Init:
        config:
          packages:
            yum:
              httpd: []

          files:
            /var/www/html/index.html:
              content: "Hello from CloudFormation"
              mode: '000644'
              owner: root
              group: root

          services:
            sysvinit:
              httpd:
                enabled: true
                ensureRunning: true
```

### Configuration Components

| Component | Description |
|-----------|-------------|
| packages | Installs required software packages. |
| files | Creates files with specified content, ownership, and permissions. |
| services | Configures services to start automatically and ensures they are running. |

In this example, the metadata defines instructions to install Apache, create a web page, and enable the HTTP service.

CloudFormation does not automatically execute these instructions. The `cfn-init` helper script must be invoked from within the EC2 instance.

## 3. CloudFormation Helper Scripts

CloudFormation provides helper scripts that support resource configuration and deployment coordination.

| Helper Script | Purpose |
|---------------|---------|
| cfn-init | Retrieves and applies resource metadata to configure an EC2 instance. |
| cfn-signal | Signals CloudFormation whether resource configuration succeeded or failed. |

## 4. cfn-init

The `cfn-init` helper script runs inside an EC2 instance and processes configuration instructions defined under `AWS::CloudFormation::Init`.

### Common Use Cases

- Install software packages.
- Create application and configuration files.
- Configure file permissions and ownership.
- Execute configuration commands.
- Enable and start services.

### Invoking cfn-init Using User Data

CloudFormation provisions the EC2 instance, but the EC2 User Data script invokes `cfn-init` during the initial boot process.

```yaml
UserData:
  Fn::Base64: !Sub |
    #!/bin/bash
    /opt/aws/bin/cfn-init -v \
      --stack ${AWS::StackName} \
      --resource MyEC2Instance \
      --region ${AWS::Region}
```

### Command Parameters

| Parameter | Description |
|-----------|-------------|
| -v | Enables verbose logging. |
| --stack | Identifies the CloudFormation stack containing the metadata. |
| --resource | Specifies the logical ID of the resource whose metadata should be processed. |
| --region | Specifies the AWS Region where the stack is deployed. |

### CloudFormation Pseudo Parameters

| Pseudo Parameter | Description |
|------------------|-------------|
| AWS::StackName | Returns the name of the current CloudFormation stack. |
| AWS::Region | Returns the Region where the stack is deployed. |

The `Fn::Sub` intrinsic function substitutes these values when processing the template.

### Configuration Workflow

```mermaid
flowchart TD
    A[CloudFormation Template] --> B[Provision EC2 Instance]
    B --> C[Execute User Data]
    C --> D[Invoke cfn-init]
    D --> E[Retrieve Resource Metadata]
    E --> F[Install Apache]
    F --> G[Create index.html]
    G --> H[Enable and Start Apache]
    H --> I[Web Application Available]
```

## 5. cfn-signal

The `cfn-signal` helper script communicates the success or failure of resource initialization to CloudFormation.

Without a signaling mechanism, CloudFormation may report `CREATE_COMPLETE` before application installation and configuration have finished.

Using `cfn-signal` with a `CreationPolicy` allows CloudFormation to wait until the instance reports successful initialization.

### CreationPolicy

```yaml
CreationPolicy:
  ResourceSignal:
    Count: 1
    Timeout: PT5M
```

| Property | Description |
|----------|-------------|
| Count | Number of successful signals required. |
| Timeout | Maximum time CloudFormation waits for the required signals. |
| PT5M | ISO 8601 duration representing five minutes. |

### Invoking cfn-signal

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

The `-e $?` argument passes the exit status of the preceding `cfn-init` command.

| Exit Status | Result |
|-------------|--------|
| 0 | Successful configuration. |
| Non-zero | Configuration failure. |

If CloudFormation receives a failure signal or does not receive the required success signals within the timeout period, resource creation fails and rollback may occur.

### cfn-init vs cfn-signal

| Feature | cfn-init | cfn-signal |
|---------|----------|------------|
| Primary Purpose | Configure the instance. | Report configuration status. |
| Installs Software | Yes | No |
| Creates Files | Yes | No |
| Configures Services | Yes | No |
| Reports Success or Failure | No explicit stack signal | Yes |
| Supports Deployment Coordination | Performs initialization | Confirms initialization status |

---

## Lab – Deploy an Apache Web Server Using cfn-init

### Objective

Deploy an EC2 instance using CloudFormation and automatically configure an Apache web server using resource-level metadata and the `cfn-init` helper script.

### Lab Configuration

| Configuration | Value |
|---------------|-------|
| AWS Region | US East (N. Virginia) – us-east-1 |
| Stack Name | MyCFNInitEC2Stack |
| Operating System | Amazon Linux 2023 |
| Instance Type | t2.micro |
| VPC | Default VPC |
| Subnet | Default public subnet |
| Security Group | Default security group with HTTP access configured |
| Web Server | Apache HTTP Server |
| Application | Hello World web page |
| Protocol | HTTP – Port 80 |

### 1. Prepare the CloudFormation Template

Download the template from the course GitHub repository or use the following example.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: >
  Deploy an EC2 instance and configure
  an Apache web server using cfn-init.

Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance

    Metadata:
      AWS::CloudFormation::Init:
        config:
          packages:
            yum:
              httpd: []

          files:
            /var/www/html/index.html:
              content: |
                <html>
                  <body>
                    <h1>Hello World!</h1>
                    <p>Deployed using AWS CloudFormation.</p>
                  </body>
                </html>
              mode: '000644'
              owner: root
              group: root

          services:
            sysvinit:
              httpd:
                enabled: true
                ensureRunning: true

    Properties:
      ImageId: ami-xxxxxxxxxxxxxxxxx
      InstanceType: t2.micro

      Tags:
        - Key: Name
          Value: CFNInitWebServer

      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash

          dnf install -y aws-cfn-bootstrap

          /opt/aws/bin/cfn-init -v \
            --stack ${AWS::StackName} \
            --resource MyEC2Instance \
            --region ${AWS::Region}
```

### Prerequisites

- Replace the placeholder AMI ID with a valid Amazon Linux 2023 AMI ID for the selected Region.
- Ensure that the instance has network access to the required package repositories and CloudFormation endpoint.
- Ensure that HTTP traffic on port 80 is permitted from the intended client.
- Ensure that the CloudFormation helper scripts are available on the instance.

The course demonstration relies on the existing default VPC and a previously modified default security group.

### 2. Create the CloudFormation Stack

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select **Create stack → With new resources (standard)**.
3. Select **Choose an existing template**.
4. Upload the CloudFormation YAML template.
5. Enter the stack name: `MyCFNInitEC2Stack`.
6. Retain the remaining default settings.
7. Review and submit the stack.
8. Monitor the Events tab until the stack reaches `CREATE_COMPLETE`.

### 3. Validate the EC2 Instance

1. Navigate to **Amazon EC2 → Instances**.
2. Locate the `CFNInitWebServer` instance.
3. Verify that the instance is running.
4. Wait for the EC2 status checks to pass.
5. Copy the public IPv4 address.
6. Access the application using a web browser.

```text
http://<EC2-PUBLIC-IP>
```

Expected response:

```text
Hello World!

Deployed using AWS CloudFormation.
```

Use HTTP rather than HTTPS because TLS has not been configured in this lab.

### 4. Troubleshooting

If the web page is not accessible, verify the following:

| Component | Validation |
|-----------|------------|
| EC2 Instance | Instance is running and status checks have passed. |
| Public IP | A public IPv4 address has been assigned. |
| Route Table | The subnet has an appropriate route to an internet gateway. |
| Security Group | Inbound HTTP traffic is permitted. |
| User Data | The initialization script executed successfully. |
| cfn-init | Metadata was retrieved and processed successfully. |
| Apache | The HTTP service is running. |

### Check Initialization Logs

```bash
sudo cat /var/log/cfn-init.log

sudo cat /var/log/cfn-init-cmd.log

sudo cat /var/log/cloud-init-output.log
```

### Verify Apache

```bash
sudo systemctl status httpd

curl http://localhost

cat /var/www/html/index.html
```

### 5. Cleanup

1. Navigate to **AWS CloudFormation → Stacks**.
2. Select `MyCFNInitEC2Stack`.
3. Click **Delete**.
4. Confirm stack deletion.
5. Wait until the stack reaches `DELETE_COMPLETE`.
6. Verify that the EC2 instance has been terminated.

### Validation and Cleanup Checklist

- [ ] CloudFormation stack created successfully.
- [ ] EC2 instance provisioned successfully.
- [ ] User Data script executed.
- [ ] cfn-init processed resource metadata.
- [ ] Apache web server installed and running.
- [ ] Hello World web page accessible over HTTP.
- [ ] CloudFormation stack deleted.
- [ ] EC2 instance termination verified.

## Best Practices

- Use template-level metadata to organize related parameters.
- Use resource-level metadata to define instance configuration.
- Use `cfn-init` to automate software installation and configuration.
- Use `cfn-signal` with `CreationPolicy` to confirm successful resource initialization.
- Define appropriate timeouts for resource initialization.
- Review initialization logs when troubleshooting deployment failures.
- Explicitly define networking and security groups in production templates.
- Avoid storing credentials or sensitive information in metadata and User Data.
- Store CloudFormation templates in version control.

## References

- [CloudFormation Metadata Section](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/metadata-section-structure.html)
- [AWS::CloudFormation::Interface](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-cloudformation-interface.html)
- [AWS::CloudFormation::Init](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-init.html)
- [CloudFormation Helper Scripts](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/cfn-helper-scripts-reference.html)
- [cfn-init](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/cfn-init.html)
- [cfn-signal](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/cfn-signal.html)
- [CreationPolicy Attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-creationpolicy.html)
