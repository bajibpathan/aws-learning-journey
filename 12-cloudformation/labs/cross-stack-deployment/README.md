# Lab – Multi-AZ Web Application Using CloudFormation Cross-Stack References

![AWS](https://img.shields.io/badge/AWS-CloudFormation-FF9900)
![IaC](https://img.shields.io/badge/IaC-YAML-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Objective

Deploy a multi-AZ web application infrastructure using three independent AWS CloudFormation stacks connected through cross-stack references.

The lab demonstrates modular Infrastructure as Code, network isolation, application load balancing, automated EC2 configuration, and secure instance administration.

## Lab Status

| Activity | Status |
|----------|--------|
| VPC Stack | Completed |
| ALB Stack | Completed |
| ASG Stack | Completed |
| Deployment and Testing | Successful |

## Architecture

```mermaid
flowchart TD
    User[Internet Users] -->|HTTP 80| ALB

    subgraph VPC["VPC - 10.0.0.0/16"]
        IGW[Internet Gateway]

        subgraph Public["Public Subnets - Two AZs"]
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end

        TG[Target Group]

        subgraph Private["Private Subnets - Two AZs"]
            subgraph ASG["Auto Scaling Group"]
                EC2A[EC2 - Apache Web Server]
                EC2B[EC2 - Apache Web Server]
            end
        end

        ALB --> TG
        TG --> EC2A
        TG --> EC2B

        EC2A -. Outbound traffic .-> NAT
        EC2B -. Outbound traffic .-> NAT
        NAT --> IGW
    end

    EC2A -. IAM Instance Profile .-> SSM[AWS Systems Manager]
    EC2B -. IAM Instance Profile .-> SSM
```

## AWS Services Used

| Service | Purpose |
|---------|---------|
| AWS CloudFormation | Infrastructure provisioning and lifecycle management |
| Amazon VPC | Network isolation |
| Amazon EC2 | Apache web servers |
| Elastic Load Balancing | Application traffic distribution |
| EC2 Auto Scaling | Maintaining the required instance capacity |
| AWS IAM | EC2 permissions for Systems Manager |
| AWS Systems Manager | Secure instance administration |
| NAT Gateway | Outbound internet connectivity for private instances |
| Elastic IP | Public IP address associated with the NAT Gateway |

## CloudFormation Templates

| Template | Purpose |
|----------|---------|
| [vpc-stack.yaml](templates/vpc-stack.yaml) | Provision networking infrastructure |
| [alb-stack.yaml](templates/alb-stack.yaml) | Provision application load balancing |
| [asg-stack.yaml](templates/asg-stack.yaml) | Provision compute infrastructure |

## 1. VPC Stack

The VPC stack provisions the foundational networking infrastructure.

### Network Configuration

The following CIDR ranges are the default parameter values defined in the template.

| Resource | CIDR | Availability Zone |
|----------|------|-------------------|
| VPC | 10.0.0.0/16 | Regional |
| Public Subnet 1 | 10.0.1.0/24 | AZ 1 |
| Public Subnet 2 | 10.0.2.0/24 | AZ 2 |
| Private Subnet 1 | 10.0.10.0/24 | AZ 1 |
| Private Subnet 2 | 10.0.11.0/24 | AZ 2 |

Availability Zones are dynamically selected using `Fn::GetAZs` and `Fn::Select`.

### Resources Provisioned

- VPC with DNS support and DNS hostnames enabled.
- Two public subnets.
- Two private subnets.
- Internet Gateway and VPC attachment.
- NAT Gateway in Public Subnet 1.
- Elastic IP for the NAT Gateway.
- Public and private route tables.
- Subnet route table associations.
- Load balancer and web server security groups.

### Routing Configuration

| Route Table | Destination | Target |
|-------------|-------------|--------|
| Public | 0.0.0.0/0 | Internet Gateway |
| Private | 0.0.0.0/0 | NAT Gateway |

Both private subnets share a single NAT Gateway.

### Security Groups

| Security Group | Protocol | Port | Source |
|----------------|----------|------|--------|
| LoadBalancerSG | TCP | 80 | 0.0.0.0/0 |
| WebServerSG | TCP | 80 | LoadBalancerSG |

The web servers accept inbound HTTP traffic only from the Application Load Balancer security group.

No inbound SSH rule is configured.

### Exported Values

| Export Name | Description |
|-------------|-------------|
| `${VpcName}-VPCId` | VPC ID |
| `${VpcName}-PublicSubnets` | Public subnet IDs |
| `${VpcName}-PrivateSubnets` | Private subnet IDs |
| `${VpcName}-PublicRouteTableId` | Public route table ID |
| `${VpcName}-PrivateRouteTableId` | Private route table ID |
| `${VpcName}-NatGatewayId` | NAT Gateway ID |
| `${VpcName}-LoadBalancerSGId` | Load balancer security group ID |
| `${VpcName}-WebServerSGId` | Web server security group ID |

## 2. ALB Stack

The ALB stack provisions an internet-facing Application Load Balancer using resources exported by the VPC stack.

### Load Balancer Configuration

| Configuration | Value |
|---------------|-------|
| Load Balancer Type | Application |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| Subnets | Two public subnets |
| Listener Protocol | HTTP |
| Listener Port | 80 |
| Default Action | Forward to target group |

### Target Group Configuration

| Configuration | Value |
|---------------|-------|
| Target Type | Instance |
| Protocol | HTTP |
| Port | 80 |
| Health Check Protocol | HTTP |
| Health Check Port | 80 |
| Health Check Path | / |
| Success Code | 200 |

The target group is initially created without registered instances. The Auto Scaling Group registers its EC2 instances during compute stack deployment.

### Imported Values

- `${VpcName}-VPCId`
- `${VpcName}-PublicSubnets`
- `${VpcName}-LoadBalancerSGId`

### Exported Values

| Export Name | Description |
|-------------|-------------|
| `${VpcName}-ALBDNS` | Application Load Balancer DNS name |
| `${VpcName}-TargetGroupArn` | Target group ARN |

## 3. ASG Stack

The ASG stack provisions EC2 web servers using a launch template and Auto Scaling Group.

### Launch Template Configuration

| Configuration | Value |
|---------------|-------|
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| AMI ID | ami-08982f1c5bf93d976 |
| Subnets | Private subnets |
| Security Group | Imported WebServerSG |
| Web Server | Apache HTTPD |
| Administration | AWS Systems Manager Session Manager |

The AMI ID is Region-specific and must be reviewed before redeployment.

### IAM Configuration

An IAM role and instance profile are created for the EC2 instances.

| Configuration | Value |
|---------------|-------|
| IAM Role Logical ID | EC2SSMRole |
| Trusted Service | ec2.amazonaws.com |
| Managed Policy | AmazonSSMManagedInstanceCore |
| Instance Profile Logical ID | EC2InstanceProfile |

This configuration enables Systems Manager access when the required SSM Agent, network connectivity, and user permissions are available.

### EC2 User Data

The launch template uses the following User Data script to configure Apache automatically.

```bash
#!/bin/bash
sleep 60
dnf update -y
dnf install -y httpd
systemctl enable httpd
systemctl start httpd
echo "Welcome to CloudFormation" > /var/www/html/index.html
```

### Auto Scaling Group Configuration

| Configuration | Value |
|---------------|-------|
| Minimum Capacity | 2 |
| Maximum Capacity | 2 |
| Desired Capacity | 2 |
| Health Check Type | ELB |
| Health Check Grace Period | 180 seconds |
| Subnets | Two private subnets |
| Target Group | Imported from ALB stack |
| Launch Template Version | Latest version at stack evaluation |

The Auto Scaling Group maintains two EC2 instances and registers them with the Application Load Balancer target group.

The configuration maintains a fixed capacity of two instances. Dynamic scaling policies are not configured.

### Imported Values

- `${VpcName}-PrivateSubnets`
- `${VpcName}-WebServerSGId`
- `${VpcName}-TargetGroupArn`

### Exported Values

| Export Name | Description |
|-------------|-------------|
| `${VpcName}-WebServerASG` | Auto Scaling Group name |
| `${VpcName}-EC2InstanceProfile` | EC2 instance profile name |

## Cross-Stack Dependencies

```mermaid
flowchart TD
    VPC[VPC Stack]
    ALB[ALB Stack]
    ASG[ASG Stack]

    VPC -->|VPC ID, Public Subnets, ALB SG| ALB
    VPC -->|Private Subnets, Web Server SG| ASG
    ALB -->|Target Group ARN| ASG
```

All three templates use the same `VpcName` parameter to construct consistent export and import names.

## Deployment Process

### Step 1 – Deploy the VPC Stack

1. Navigate to the AWS CloudFormation console.
2. Create a stack using `vpc-stack.yaml`.
3. Provide a value for the `VpcName` parameter.
4. Configure the required CIDR parameters or retain their defaults.
5. Submit the stack.
6. Wait for `CREATE_COMPLETE`.
7. Review the exported networking values.

### Step 2 – Deploy the ALB Stack

1. Create a stack using `alb-stack.yaml`.
2. Provide the same `VpcName` parameter value.
3. Submit the stack.
4. Wait for `CREATE_COMPLETE`.
5. Review the load balancer DNS name and target group ARN.

### Step 3 – Deploy the ASG Stack

1. Verify that the AMI ID is valid for the deployment Region.
2. Create a stack using `asg-stack.yaml`.
3. Provide the same `VpcName` parameter value.
4. Acknowledge the IAM resource creation capability.
5. Submit the stack.
6. Wait for `CREATE_COMPLETE`.
7. Allow time for EC2 initialization and target group health checks.

## Application Request Flow

```mermaid
flowchart LR
    A[User] -->|HTTP 80| B[Public ALB]
    B --> C[Target Group]
    C --> D[Private EC2 Instance 1]
    C --> E[Private EC2 Instance 2]
```

Users access the application through the Application Load Balancer DNS name.

Expected application response:

```text
Welcome to CloudFormation
```

## Validation

All three CloudFormation templates were created and tested successfully during the hands-on course lab.

The following checks can be used when reproducing the deployment.

| Validation | Expected Result |
|------------|-----------------|
| VPC Stack | CREATE_COMPLETE |
| ALB Stack | CREATE_COMPLETE |
| ASG Stack | CREATE_COMPLETE |
| EC2 Instance Count | 2 |
| EC2 Network Placement | Private subnets |
| Target Group Health | Healthy targets |
| Application Access | Accessible through ALB DNS |
| Application Response | Welcome to CloudFormation |
| Systems Manager | Instances available for Session Manager access |
| Cross-Stack References | Exported values imported successfully |

## Design Decisions and Trade-offs

| Design Decision | Consideration |
|-----------------|---------------|
| Three independent stacks | Improves modularity and resource reuse but introduces cross-stack dependencies. |
| Multi-AZ subnet configuration | Supports distributing application instances across two Availability Zones. |
| Single NAT Gateway | Reduces lab costs but introduces a shared outbound connectivity dependency. |
| Private EC2 instances | Prevents direct public access to web servers. |
| Systems Manager access | Avoids exposing inbound SSH ports. |
| Fixed ASG capacity | Maintains two instances without dynamic scaling. |
| HTTP listener | Simplifies the lab but does not provide TLS encryption. |
| Hardcoded AMI ID | Simplifies the template but limits regional portability. |

## Cleanup

Delete the stacks in reverse dependency order.

1. Delete the ASG stack.
2. Wait for `DELETE_COMPLETE`.
3. Delete the ALB stack.
4. Wait for `DELETE_COMPLETE`.
5. Delete the VPC stack.
6. Wait for `DELETE_COMPLETE`.
7. Verify that no unintended billable resources remain.

CloudFormation prevents deletion of exported values while they are being imported by another stack.

## Production Enhancements

- Deploy a NAT Gateway per Availability Zone.
- Configure HTTPS using AWS Certificate Manager.
- Replace the hardcoded AMI ID with an SSM public parameter.
- Configure target tracking scaling policies.
- Implement application readiness signaling using `cfn-signal`.
- Add CloudWatch monitoring and alarms.
- Configure ALB access logging.
- Integrate CloudFormation deployments with CI/CD pipelines.
- Validate templates using `cfn-lint`.

## Skills Demonstrated

- Infrastructure as Code using AWS CloudFormation.
- Modular infrastructure architecture.
- Cross-stack exports and imports.
- CloudFormation intrinsic functions.
- Multi-AZ VPC design.
- Public and private subnet routing.
- Security group referencing.
- Application Load Balancer configuration.
- EC2 launch templates and Auto Scaling Groups.
- Automated software installation using User Data.
- IAM roles and instance profiles.
- AWS Systems Manager integration.
- Infrastructure dependency management.

## Acknowledgments

This hands-on lab was completed as part of the AWS Solutions Architect Associate course from IaaS Academy.

Thanks to Rajesh and IaaS Academy for providing practical guidance on AWS infrastructure provisioning and CloudFormation.

## References

- [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation Cross-Stack References](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/walkthrough-crossstackref.html)
- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
