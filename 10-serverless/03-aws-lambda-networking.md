# AWS Lambda – Networking

---

## 1. Default Lambda Networking

By default, AWS Lambda functions execute within an AWS-managed VPC, not within the customer's VPC.

AWS manages the underlying networking infrastructure and execution environments.

### Default Architecture

```text
AWS Cloud
|
|-- AWS-Managed VPC
|   |
|   +-- Lambda Function
|           |
|           +----> Amazon S3
|           +----> DynamoDB
|           +----> Public Internet
|
|-- Customer VPC
    |
    +-- Private Subnet
        |
        +-- EC2
        +-- RDS

Lambda has no direct access to private VPC resources.
```

### Default Connectivity

| Resource | Accessible by Default? |
|---|---|
| Amazon S3 | Yes |
| Amazon DynamoDB | Yes |
| Public Internet | Yes |
| Private EC2 instances | No |
| Private RDS database | No |
| Private ElastiCache cluster | No |

Access to AWS services still requires appropriate IAM permissions.

If a Lambda function only needs to access public AWS service endpoints, attaching it to a customer VPC is generally unnecessary.

---

## 2. Connecting Lambda to a Customer VPC

When a Lambda function needs to access private resources, such as an RDS database, it must be configured with connectivity to the customer VPC.

### Required Configuration

- Select the customer VPC.
- Select appropriate subnets, preferably across multiple Availability Zones.
- Associate security groups.
- Configure the required IAM execution role permissions.

Lambda creates and manages a **Hyperplane Elastic Network Interface (ENI)** to establish connectivity with the customer VPC.

### Architecture

```text
AWS-Managed VPC
+--------------------------+
|     Lambda Function      |
+------------+-------------+
             |
             v
Customer VPC
+--------------------------------------+
|                                      |
|  Private Subnet                      |
|  +----------------------+            |
|  |   Hyperplane ENI     |            |
|  |   Lambda SG          |            |
|  +----------+-----------+            |
|             |                        |
|             v                        |
|  +----------------------+            |
|  |    RDS Database      |            |
|  |    Database SG       |            |
|  +----------------------+            |
|                                      |
+--------------------------------------+
```

**Important:** Lambda continues to execute within the AWS-managed infrastructure. The Hyperplane ENI provides network connectivity to the customer VPC.

---

## 3. Hyperplane Elastic Network Interface (ENI)

A Hyperplane ENI is an AWS-managed network interface that enables Lambda functions to communicate with resources inside a customer VPC.

### Key Characteristics

- Created and managed automatically by Lambda.
- Associated with a subnet and security group combination.
- Multiple Lambda functions within the same account can share an ENI when they use the same subnet and security group combination.
- Each Hyperplane ENI supports up to 65,000 connections/ports.
- Lambda can create additional ENIs as required.

### ENI Sharing

```text
Lambda Function A ----+
                      |
Lambda Function B ----+---> Hyperplane ENI ---> RDS
                      |
Lambda Function C ----+

Same subnet and security group combination
```

### Function State During ENI Creation

When Lambda needs to create a new Hyperplane ENI, a newly created function remains in the Pending state until the interface is ready.

```text
Pending --> Hyperplane ENI Created --> Active
```

This process may take several minutes. Once the interface is available, subsequent invocations can use it.

---

## 4. IAM Permissions for VPC Connectivity

Lambda requires permissions to create and manage network interfaces in the customer VPC.

AWS provides the following managed IAM policy:

`AWSLambdaVPCAccessExecutionRole`

### Key Permissions

| IAM Action | Purpose |
|---|---|
| `ec2:CreateNetworkInterface` | Create network interfaces |
| `ec2:DescribeNetworkInterfaces` | Retrieve interface information |
| `ec2:DeleteNetworkInterface` | Remove network interfaces |
| `ec2:DescribeSubnets` | Retrieve subnet information |
| `ec2:AssignPrivateIpAddresses` | Assign private IP addresses |
| `ec2:UnassignPrivateIpAddresses` | Release private IP addresses |

The managed policy also includes CloudWatch Logs permissions.

**Important:** IAM permissions allow Lambda to manage network interfaces, while security groups and other VPC networking configurations control network connectivity.

---

## 5. Internet Access for VPC-Connected Lambda

By default, Lambda has access to the public internet.

However, once Lambda is connected to a customer VPC, its outbound network connectivity depends on the customer VPC configuration.

For standard IPv4 internet access, configure:

- Lambda connectivity through private subnets.
- A NAT Gateway in a public subnet.
- An Internet Gateway attached to the VPC.
- Appropriate route table entries.

### Architecture

```text
AWS-Managed VPC
        |
   Lambda Function
        |
        v
Customer VPC
+-----------------------------------+
|                                   |
|  Private Subnet                   |
|  Hyperplane ENI                   |
|        |                          |
|        | 0.0.0.0/0                |
|        v                          |
|  Public Subnet                    |
|  NAT Gateway                      |
|        |                          |
|        v                          |
|  Internet Gateway                 |
|                                   |
+--------+--------------------------+
         |
         v
    Public Internet
```

### Route Table Configuration

| Route Table | Destination | Target |
|---|---|---|
| Private Subnet | `0.0.0.0/0` | NAT Gateway |
| Public Subnet | `0.0.0.0/0` | Internet Gateway |

**AWS Exam Point:** Connecting Lambda to a public subnet does not automatically provide internet access because Lambda's Hyperplane ENI does not receive a public IP address.

---

## 6. Accessing AWS Services Using VPC Endpoints

A VPC-connected Lambda function can access supported AWS services privately using VPC endpoints without requiring a NAT Gateway or Internet Gateway for that traffic.

### Architecture

```text
Lambda Function
       |
       v
Hyperplane ENI
       |
       +---> Private RDS Database
       |
       +---> S3 Gateway Endpoint -------> Amazon S3
       |
       +---> DynamoDB Gateway Endpoint -> DynamoDB
```

### Common VPC Endpoint Types

| AWS Service | Endpoint Type |
|---|---|
| Amazon S3 | Gateway Endpoint |
| Amazon DynamoDB | Gateway Endpoint |
| AWS Secrets Manager | Interface Endpoint |
| Amazon SQS | Interface Endpoint |

### Benefits

- Private connectivity to supported AWS services.
- No public internet access required.
- Reduced dependency on NAT Gateways.
- Gateway endpoints for S3 and DynamoDB have no additional endpoint charges.

Interface endpoints generally incur additional charges.

---

## 7. VPC Networking and Security Restrictions

Once connected to a customer VPC, Lambda network traffic is subject to the VPC networking configuration.

| Component | Purpose |
|---|---|
| Security Groups | Control allowed network traffic |
| Network ACLs | Control subnet-level traffic |
| Route Tables | Determine traffic routing |
| NAT Gateway | Provide outbound IPv4 internet connectivity |
| VPC Endpoints | Provide private access to supported AWS services |

### Example: Lambda Connecting to RDS MySQL

| Security Group | Direction | Port | Source/Destination |
|---|---|---:|---|
| Lambda-SG | Outbound | 3306 | Database-SG |
| Database-SG | Inbound | 3306 | Lambda-SG |

The database security group should allow connections from the Lambda security group rather than exposing the database publicly.

---

## 8. Default Lambda vs. VPC-Connected Lambda

| Feature | Default Lambda | VPC-Connected Lambda |
|---|---|---|
| Execution Infrastructure | AWS-managed | AWS-managed |
| Private VPC Access | No | Yes, subject to configuration |
| Public Internet Access | Available by default | Requires appropriate routing |
| S3 and DynamoDB Access | Public service endpoints | NAT Gateway or VPC endpoints |
| Hyperplane ENI in Customer VPC | Not required | Required |
| Customer Security Groups | Not applicable | Applicable |
| Networking Management | AWS-managed | Additional customer configuration |

---

## 9. AWS Certification Exam Cheat Sheet

| Scenario | Solution |
|---|---|
| Lambda needs to access a private RDS database | Configure VPC connectivity |
| Lambda needs to create network interfaces | `AWSLambdaVPCAccessExecutionRole` |
| Lambda needs connectivity to customer VPC resources | Hyperplane ENI |
| Multiple functions use the same subnet and security group combination | Hyperplane ENI sharing |
| VPC-connected Lambda needs IPv4 internet access | Private subnet + NAT Gateway + Internet Gateway |
| Lambda needs private access to S3 or DynamoDB | Gateway VPC Endpoint |
| Lambda needs private access to Secrets Manager | Interface VPC Endpoint |
| Lambda is connected to a public subnet but cannot access the internet | Lambda ENI does not receive a public IP |
| Lambda cannot connect to RDS | Verify security groups, routes, NACLs and database configuration |
| Lambda only accesses public AWS service endpoints | VPC connectivity is generally unnecessary |

---

## 10. Key Takeaways

- Lambda executes within AWS-managed infrastructure.
- By default, Lambda cannot directly access private customer VPC resources.
- Hyperplane ENIs provide connectivity between Lambda and customer VPC resources.
- Lambda functions can share Hyperplane ENIs based on subnet and security group combinations.
- Appropriate IAM permissions are required to manage network interfaces.
- VPC-connected Lambda traffic is subject to VPC networking and security restrictions.
- A NAT Gateway provides outbound IPv4 internet access.
- VPC endpoints provide private access to supported AWS services.

---

## AWS Documentation

- [Connecting Lambda Functions to a VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [Internet Access for VPC-Connected Lambda Functions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html)
- [AWSLambdaVPCAccessExecutionRole](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSLambdaVPCAccessExecutionRole.html)
