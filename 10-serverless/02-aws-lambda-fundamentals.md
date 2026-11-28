# AWS Lambda – Fundamentals and Architecture

---

## 1. Introduction

In the previous lesson, we explored the evolution of application architectures from traditional monolithic applications to decoupled, microservices-based, and event-driven architectures.

One of the fundamental AWS services that enables event-driven architectures is **AWS Lambda**.

AWS Lambda helps organizations build applications that are:

- Cost-effective
- Highly available
- Scalable
- Loosely coupled
- Event-driven
- Easier to maintain
- Less dependent on infrastructure management

Traditional applications often require servers to remain operational even when they are not processing requests.

AWS Lambda introduces a different compute model where application code executes in response to invocations without requiring customers to provision or manage the underlying servers.

---

## 2. What Is AWS Lambda?

AWS Lambda is a serverless compute service that allows you to execute code without provisioning or managing servers.

It belongs to a cloud computing category known as:

**Function as a Service (FaaS)**

Developers write application code, configure the required resources, and deploy the function to AWS Lambda.

AWS manages the underlying infrastructure required to execute the function.

### High-Level Architecture

```text
                    EVENT SOURCE
                         |
                         v
                     AWS LAMBDA
                         |
                         v
                 EXECUTION ENVIRONMENT
                         |
              +----------+----------+
              |          |          |
              v          v          v
             CPU       MEMORY     RUNTIME
              |          |          |
              +----------+----------+
                         |
                         v
                  APPLICATION CODE
                         |
                         v
                       RESULT
```

### Key Features

| Feature | Description |
|---|---|
| Serverless Compute | No customer-managed servers |
| Function as a Service | Executes individual functions |
| Event-Driven | Responds to events and invocations |
| Automatic Scaling | Scales execution capacity based on demand |
| High Availability | AWS manages the underlying compute infrastructure |
| Multiple Runtimes | Supports various programming languages |
| Flexible Packaging | ZIP archives and container images |
| Usage-Based Pricing | Charges based on requests, execution duration, and applicable features |
| AWS Integration | Integrates with numerous AWS services |

### AWS Exam Point

**AWS Lambda = Serverless Compute + Function as a Service + Event-Driven Execution**

---

## 3. Understanding Function as a Service (FaaS)

Function as a Service allows developers to deploy and execute individual functions without managing the underlying compute infrastructure.

### Traditional Compute Model

```text
                   APPLICATION
                        |
                        v
                 APPLICATION SERVER
                        |
                        v
                  OPERATING SYSTEM
                        |
                        v
                   EC2 INSTANCE
                        |
                        v
                 COMPUTE INFRASTRUCTURE
```

With traditional EC2-based applications, customers are responsible for managing:

- EC2 instances
- Operating systems
- Operating system patching
- Application runtime installation
- Capacity planning
- Application deployment
- Scaling configuration

### Function as a Service Model

```text
                    APPLICATION EVENT
                            |
                            v
                        AWS LAMBDA
                            |
                            v
                      FUNCTION CODE
                            |
                            v
                          RESULT
```

With Lambda, AWS manages the underlying compute infrastructure.

Developers primarily focus on:

- Application code
- Business logic
- Function configuration
- Dependencies
- Permissions
- Event integrations

### Important Concept

Serverless does not mean that servers do not exist.

It means that customers do not need to provision or manage those servers.

---

## 4. AWS Lambda Shared Responsibility Model

Although AWS Lambda is a fully managed compute service, customers still have responsibilities.

### AWS Responsibilities

- Physical infrastructure
- Underlying compute infrastructure
- Infrastructure availability
- Capacity provisioning
- Underlying operating system maintenance
- Infrastructure patching
- Execution environment isolation
- Automatic compute scaling within service limits

### Customer Responsibilities

- Application code
- Application dependencies
- Function configuration
- IAM permissions
- Data protection
- Application security
- Error handling
- Monitoring and troubleshooting
- Runtime lifecycle management where applicable

### Responsibility Comparison

| Responsibility | Amazon EC2 | AWS Lambda |
|---|---|---|
| Physical Infrastructure | AWS | AWS |
| Guest OS Management | Customer | AWS-managed infrastructure |
| OS Patching | Customer | AWS-managed infrastructure |
| Compute Provisioning | Customer | AWS |
| Application Code | Customer | Customer |
| Application Dependencies | Customer | Customer |
| IAM Permissions | Customer | Customer |
| Application Security | Customer | Customer |

### Important Concept

Lambda reduces infrastructure management responsibilities but does not eliminate application security and operational responsibilities.

---

## 5. How AWS Lambda Works

The Lambda execution process begins when a function is invoked.

### Architecture

```text
                      EVENT OCCURS
                           |
                           v
                    LAMBDA INVOCATION
                           |
                           v
                 EXECUTION ENVIRONMENT
                           |
                           v
                    FUNCTION HANDLER
                           |
                           v
                  PROCESS EVENT DATA
                           |
                           v
                   EXECUTE BUSINESS LOGIC
                           |
                           v
                     RETURN / COMPLETE
```

### Execution Workflow

1. An event occurs in an application or AWS service.
2. A configured integration invokes the Lambda function.
3. Lambda creates or reuses an execution environment.
4. The event data is passed to the function handler.
5. The handler executes the application logic.
6. The function may interact with other AWS services.
7. The invocation completes.
8. Lambda may retain the execution environment for subsequent invocations.

### Example

A customer uploads an image to Amazon S3.

The S3 object creation event invokes a Lambda function.

The function resizes the image and uploads the processed image to another S3 bucket.

---

## 6. Lambda Function Handler

A function handler is the entry point in the application code that Lambda invokes to process an event.

A Lambda function may contain multiple methods and helper functions, but it has one configured handler entry point.

### Basic Python Example

```python
def lambda_handler(event, context):
    print("Hello World")

    return {
        "statusCode": 200,
        "body": "Hello from AWS Lambda"
    }
```

### Handler Components

| Component | Description |
|---|---|
| `lambda_handler` | Configured function entry point |
| `event` | Input data supplied by the invocation |
| `context` | Information about the invocation and execution environment |
| `print()` | Writes information to standard output |
| `return` | Returns the execution result when applicable |

### Handler Configuration

If the Python source file is named:

```text
lambda_function.py
```

And the handler method is named:

```python
lambda_handler
```

The Lambda handler configuration is:

```text
lambda_function.lambda_handler
```

The format is:

```text
<module_name>.<function_name>
```

### Important Concept

Lambda invokes the configured handler rather than automatically executing every function defined in the source code.

---

## 7. Multiple Methods Within a Lambda Function

Although Lambda has one configured handler, the application code can contain multiple helper methods.

### Example

```python
def validate_recipe(recipe):
    return bool(recipe.get("name"))


def process_recipe(recipe):
    return {
        "name": recipe["name"],
        "status": "processed"
    }


def lambda_handler(event, context):

    if not validate_recipe(event):
        return {
            "statusCode": 400,
            "body": "Invalid recipe"
        }

    result = process_recipe(event)

    return {
        "statusCode": 200,
        "body": result
    }
```

### Execution Flow

```text
                    LAMBDA INVOCATION
                            |
                            v
                     lambda_handler()
                            |
                            v
                     validate_recipe()
                            |
                            v
                     process_recipe()
                            |
                            v
                          RESULT
```

### Important Concept

The handler acts as the entry point and coordinates other methods required to complete the business operation.

This example illustrates handler organization. An API Gateway proxy integration would require a response matching its expected format, including a serialized response body where applicable.

---

## 8. Understanding Event and Context Objects

Lambda passes invocation information to the configured handler.

In Python, this information is commonly represented through two parameters:

```python
def lambda_handler(event, context):
    pass
```

### Event Object

The event object contains input data supplied by the event source or application.

Examples include:

- S3 object creation information
- API Gateway HTTP requests
- SQS messages
- Kinesis stream records
- DynamoDB Streams records
- EventBridge events

### Example Event

```json
{
    "recipe_id": "R1001",
    "name": "Cappuccino",
    "category": "Coffee"
}
```

### Processing the Event

```python
def lambda_handler(event, context):

    recipe_id = event["recipe_id"]
    recipe_name = event["name"]

    print(f"Processing recipe: {recipe_id}")
    print(f"Recipe name: {recipe_name}")

    return {
        "message": "Recipe processed successfully"
    }
```

### Context Object

The context object provides information about the current invocation.

Examples include:

- AWS request ID
- Function name
- Function version
- Configured memory
- Remaining execution time

### Example

```python
def lambda_handler(event, context):

    print("Function:", context.function_name)
    print("Request ID:", context.aws_request_id)
    print("Memory:", context.memory_limit_in_mb)

    print(
        "Remaining time:",
        context.get_remaining_time_in_millis()
    )

    return "Execution completed"
```

### AWS Exam Point

**Event = Invocation input**

**Context = Invocation and execution environment information**

---

## 9. Lambda Deployment Packages

To deploy a Lambda function, the application code and required dependencies must be packaged.

Lambda supports two primary deployment package types:

1. ZIP archives
2. Container images

### ZIP Archive Architecture

```text
                    APPLICATION CODE
                           |
                           v
                     DEPENDENCIES
                           |
                           v
                       ZIP ARCHIVE
                           |
                           v
                       AWS LAMBDA
```

### Example ZIP Package Structure

```text
lambda-deployment.zip
|
|-- lambda_function.py
|-- helper.py
|-- requests/
|-- other_dependencies/
```

The deployment package contains the function code and any dependencies that are not otherwise available in the runtime or configured layers.

### Container Image Architecture

```text
                    APPLICATION CODE
                           |
                           v
                        DOCKERFILE
                           |
                           v
                    CONTAINER IMAGE
                           |
                           v
                       AMAZON ECR
                           |
                           v
                       AWS LAMBDA
```

Container images allow developers to package application code, dependencies, and compatible runtime components together.

### ZIP vs. Container Images

| Feature | ZIP Archive | Container Image |
|---|---|---|
| Package Format | ZIP | Container image |
| Deployment Source | Direct upload or S3 | Amazon ECR |
| Dependencies | Packaged files or layers | Included in image |
| Runtime | Managed or custom runtime | Lambda-compatible runtime |
| Typical Use Case | Standard functions | Customized or larger dependencies |
| Maximum Uncompressed Size | 250 MB, including layers | 10 GB |

### Important Clarification

The container image size limit is an additional reference beyond the supplied lecture.

A Lambda container image must satisfy Lambda's runtime requirements. An arbitrary containerized application cannot necessarily run unchanged as a Lambda function.

---

## 10. Lambda Container Images vs. Amazon ECS

The lecture emphasizes that Lambda container images should not be confused with continuously running container services.

### Lambda Container Image

```text
                    EVENT OCCURS
                         |
                         v
                     AWS LAMBDA
                         |
                         v
                CONTAINER-BASED FUNCTION
                         |
                         v
                    EXECUTE CODE
                         |
                         v
                     COMPLETE
```

### Amazon ECS Service

```text
                       USERS
                         |
                         v
                  APPLICATION LOAD BALANCER
                         |
                         v
                      ECS SERVICE
                         |
              +----------+----------+
              |                     |
              v                     v
           ECS TASK 1            ECS TASK 2
              |                     |
              v                     v
           CONTAINER             CONTAINER
```

### Comparison

| Feature | Lambda Container Image | Amazon ECS |
|---|---|---|
| Compute Model | Function as a Service | Container orchestration |
| Execution | Invocation-based | Tasks and services |
| Application Model | Lambda-compatible function | General containerized application |
| Maximum Invocation Duration | 15 minutes | No equivalent 15-minute task limit |
| Scaling | Lambda-managed within limits | Configured task/service scaling |
| Typical Use Case | Event processing | Web applications and microservices |
| Image Repository | Amazon ECR | ECR or other supported registries |

### Important Concept

A container image is a packaging format.

Using a container image with Lambda does not change Lambda into an ECS service.

---

## 11. Lambda Runtime Environments

Lambda provides runtime environments in which application code executes.

Examples of managed runtime languages include:

- Python
- Node.js
- Java
- .NET
- Ruby

Languages such as Go and Rust can be used through appropriate custom runtimes or compatible container images.

### Architecture

```text
                       AWS LAMBDA
                           |
                    RUNTIME SELECTION
                           |
          +--------+-------+-------+--------+
          |        |       |       |        |
          v        v       v       v        v
        PYTHON   NODE.JS  JAVA    .NET    CUSTOM
                                          RUNTIME
```

### Custom Runtime

A custom runtime allows developers to execute code using a language or runtime environment that is not provided as a dedicated managed runtime.

### Important Clarification

The lecture mentions Go among supported languages. Go remains usable on Lambda, but the older dedicated Go managed runtime has been retired.

Go applications can use an appropriate OS-only runtime or compatible container image.

### AWS Exam Point

Lambda supports managed runtimes and custom runtime options.

Customers do not need to manually provision servers to host these runtimes.

---

## 12. Lambda Execution Environment

When a Lambda function is invoked, AWS provides an execution environment containing the resources required to execute the application code.

### Execution Environment Components

- Application code
- Runtime environment
- Memory
- CPU resources
- Temporary storage
- Network resources
- Application dependencies

### Architecture

```text
              +--------------------------------+
              |     EXECUTION ENVIRONMENT      |
              |                                |
              |   +------------------------+   |
              |   |   Runtime Environment  |   |
              |   +------------------------+   |
              |                                |
              |   +------------------------+   |
              |   |     Function Code      |   |
              |   +------------------------+   |
              |                                |
              |   +----------+-----------+     |
              |   |  Memory  |    CPU    |     |
              |   +----------+-----------+     |
              |                                |
              |   +----------+-----------+     |
              |   | Storage  |  Network  |     |
              |   +----------+-----------+     |
              +--------------------------------+
```

### Important Concept

AWS manages the lifecycle of Lambda execution environments.

Customers configure the function's resource requirements rather than managing the underlying compute instances.

---

## 13. Lambda Memory Allocation

Lambda allows developers to configure the amount of memory available to a function.

### Memory Configuration Limits

| Configuration | Value |
|---|---:|
| Minimum Memory | 128 MB |
| Maximum Memory | 10,240 MB |
| Configuration Increment | 1 MB |

### Example Configurations

| Function | Memory Allocation | Example Workload |
|---|---:|---|
| Function A | 128 MB | Lightweight event processing |
| Function B | 512 MB | Basic API processing |
| Function C | 1,024 MB | Data transformation |
| Function D | 3,072 MB | CPU-intensive processing |
| Function E | 10,240 MB | Resource-intensive functions |

These are illustrative configurations rather than recommended settings for every workload.

### Important Concept

Memory allocation affects both the resources available to the function and its execution cost.

---

## 14. Relationship Between Lambda Memory and CPU

This is one of the most important concepts emphasized by the instructor.

**Lambda allocates CPU capacity in proportion to the configured memory.**

Unlike EC2, where customers select an instance type with a defined CPU and memory configuration, Lambda primarily exposes memory as the configurable compute resource.

Increasing memory also increases the available CPU capacity and can improve network performance.

### Architecture

```text
                 INCREASE LAMBDA MEMORY
                           |
                           v
              +------------+------------+
              |            |            |
              v            v            v
         MORE MEMORY    MORE CPU    POTENTIALLY
                                    MORE NETWORK
                                     THROUGHPUT
              |            |            |
              +------------+------------+
                           |
                           v
                  POTENTIALLY FASTER
                      EXECUTION
```

### Example

A Lambda function performs image processing.

At a lower memory configuration, the function takes longer to complete.

Increasing the memory allocation provides additional CPU capacity, which may reduce execution duration.

### Additional Reference

At approximately 1,769 MB of configured memory, Lambda provides CPU capacity equivalent to one vCPU.

### Important Clarification

Increasing memory does not guarantee faster execution.

Performance depends on the workload's bottleneck, such as:

- CPU utilization
- Memory utilization
- Network throughput
- Database response time
- External API latency

### AWS Exam Point

**To increase CPU capacity available to a Lambda function, increase its configured memory allocation.**

---

## 15. Lambda Memory and Cost Optimization

Lambda compute pricing depends partly on the configured memory and execution duration.

A function with more memory may execute faster, potentially reducing its overall compute cost.

### Illustrative Example

| Configuration | Memory | Duration | Compute Usage |
|---|---:|---:|---:|
| Function A | 512 MB | 8 seconds | 4 GB-seconds |
| Function B | 1,024 MB | 3 seconds | 3 GB-seconds |
| Function C | 2,048 MB | 2 seconds | 4 GB-seconds |

In this example, Function B consumes fewer GB-seconds than the other configurations.

### Calculation

```text
Compute Usage (GB-seconds) =
Configured Memory (GB) × Execution Duration (Seconds)
```

For Function B:

```text
1 GB × 3 seconds = 3 GB-seconds
```

### Important Concept

The lowest memory configuration is not necessarily the most cost-effective configuration.

### Production Recommendation

Benchmark different memory configurations and evaluate:

- Execution duration
- Compute cost
- Error rate
- Memory consumption
- Application latency

AWS Lambda Power Tuning is an additional tool that can help evaluate different memory configurations.

---

## 16. Lambda Execution Environment Lifecycle

Lambda does not necessarily destroy an execution environment immediately after a function completes.

An execution environment may be retained and reused for subsequent invocations.

### First Invocation

```text
                     FIRST INVOCATION
                            |
                            v
                 CREATE EXECUTION ENVIRONMENT
                            |
                            v
                     INITIALIZE RUNTIME
                            |
                            v
                     INITIALIZE CODE
                            |
                            v
                      EXECUTE HANDLER
                            |
                            v
                         COMPLETE
```

### Subsequent Invocation

```text
                    NEXT INVOCATION
                           |
                           v
                  REUSE EXISTING ENVIRONMENT
                           |
                           v
                     EXECUTE HANDLER
                           |
                           v
                        COMPLETE
```

### Lifecycle Phases

| Phase | Description |
|---|---|
| Initialization | Initialize runtime, extensions, and application code |
| Invocation | Execute the configured handler |
| Shutdown | Clean up the execution environment when it is retired |

### Important Concept

Execution environment reuse can improve performance by avoiding repeated initialization.

However, reuse is not guaranteed.

Applications must be designed to operate correctly even when Lambda creates a completely new execution environment.

---

## 17. Cold Starts and Warm Invocations

The execution environment lifecycle introduces two important Lambda concepts.

### Cold Start

A cold start occurs when Lambda needs to initialize a new execution environment before executing the function.

```text
                     INVOCATION
                          |
                          v
                  CREATE ENVIRONMENT
                          |
                          v
                  INITIALIZE RUNTIME
                          |
                          v
                  INITIALIZE CODE
                          |
                          v
                  EXECUTE HANDLER
```

### Warm Invocation

A warm invocation occurs when Lambda reuses an existing initialized execution environment.

```text
                     INVOCATION
                          |
                          v
                  EXISTING ENVIRONMENT
                          |
                          v
                  EXECUTE HANDLER
```

### Comparison

| Feature | Cold Start | Warm Invocation |
|---|---|---|
| New Environment | Required | Not required |
| Runtime Initialization | Required | Already initialized |
| Initialization Overhead | Present | Generally reduced |
| Execution Latency | Potentially higher | Potentially lower |
| Environment Reuse | No | Yes |

### Important Concept

Cold starts are not limited to the first invocation of a function.

They can also occur when Lambda creates additional execution environments to handle increased demand.

---

## 18. Reusing Resources Across Invocations

Developers can take advantage of execution environment reuse by initializing reusable resources outside the function handler.

### Less Efficient Pattern

```python
import boto3


def lambda_handler(event, context):

    s3 = boto3.client("s3")

    return s3.list_buckets()
```

The SDK client is created during every invocation.

### Improved Pattern

```python
import boto3

s3 = boto3.client("s3")


def lambda_handler(event, context):

    return s3.list_buckets()
```

The SDK client can be reused when Lambda reuses the execution environment.

### Benefits

- Reduced repeated initialization
- Improved execution performance
- Reduced processing overhead

### Production Consideration

Do not use execution environment memory as a durable data store.

Persistent application state should be stored in an appropriate service, such as:

- Amazon DynamoDB
- Amazon S3
- Amazon RDS
- Amazon ElastiCache

The execution environment may be removed at any time.

---

## 19. Lambda Event Sources

AWS Lambda is designed to execute application code in response to invocations.

Events can originate from different AWS services and applications.

### Common Event Sources

| Event Source | Example Event |
|---|---|
| Amazon S3 | Object uploaded |
| Amazon API Gateway | HTTP request |
| Amazon SQS | Message available |
| Amazon Kinesis Data Streams | Streaming record available |
| Amazon DynamoDB Streams | Database record changed |
| Amazon EventBridge | Application or infrastructure event |
| Amazon SNS | Notification published |

### Architecture

```text
                       EVENT SOURCES
                            |
       +----------+---------+---------+----------+
       |          |         |         |          |
       v          v         v         v          v
      S3      API GATEWAY   SQS     KINESIS  EVENTBRIDGE
       |          |         |         |          |
       +----------+---------+---------+----------+
                            |
                            v
                        AWS LAMBDA
                            |
                            v
                      FUNCTION HANDLER
                            |
                            v
                       PROCESS EVENT
```

### Important Concept

An event source provides the input that causes a Lambda function to execute through a configured integration.

---

## 20. Understanding Lambda Triggers

A trigger connects a Lambda function to an event source.

When a relevant event occurs, the configured integration causes the Lambda function to be invoked.

### Example: Amazon S3 Trigger

```text
                     USER UPLOADS FILE
                            |
                            v
                         AMAZON S3
                            |
                            v
                     OBJECT CREATED EVENT
                            |
                            v
                        AWS LAMBDA
                            |
                            v
                       PROCESS FILE
```

### Processing Flow

1. A user uploads an object to an S3 bucket.
2. S3 generates an object creation event.
3. The configured event notification invokes Lambda.
4. Lambda receives the event data.
5. The handler processes the event.
6. The function completes.

### Example: Website Form Submission

```text
                       CUSTOMER
                           |
                           v
                       WEB FORM
                           |
                           v
                     SUBMIT BUTTON
                           |
                           v
                     API GATEWAY
                           |
                           v
                      AWS LAMBDA
                           |
                           v
                      DYNAMODB
```

### Important Clarification

Clicking a website button does not directly invoke Lambda by itself.

The application must use a supported invocation mechanism, such as API Gateway, a Lambda function URL, or an AWS SDK.

---

## 21. Push-Based Event Invocation

Some AWS services invoke Lambda directly when an event occurs.

This is commonly described as a push-based integration.

### Examples

- Amazon S3
- Amazon SNS
- Amazon EventBridge
- Amazon API Gateway

### Architecture

```text
                     EVENT SOURCE
                          |
                          | Push / Invoke
                          v
                      AWS LAMBDA
                          |
                          v
                    PROCESS EVENT
```

### Example: Amazon S3

```text
                     OBJECT UPLOAD
                          |
                          v
                       AMAZON S3
                          |
                          | Asynchronous Invocation
                          v
                      AWS LAMBDA
                          |
                          v
                     PROCESS OBJECT
```

### Example: API Gateway

```text
                      HTTP REQUEST
                           |
                           v
                       API GATEWAY
                           |
                           | Synchronous Invocation
                           v
                        AWS LAMBDA
                           |
                           v
                       HTTP RESPONSE
```

### Important Concept

Push-based integrations can use synchronous or asynchronous invocation depending on the event source.

Push-based does not automatically mean asynchronous.

---

## 22. Lambda Event Source Mapping

The lecture introduces another important integration mechanism called **Event Source Mapping**.

An event source mapping is a Lambda-managed resource that reads records from a supported queue or stream and invokes a Lambda function with those records.

Unlike a direct push-based integration, Lambda manages the polling process.

### Supported Examples

- Amazon SQS
- Amazon Kinesis Data Streams
- Amazon DynamoDB Streams
- Amazon MSK

### Architecture

```text
                     DATA PRODUCERS
                            |
                            v
                     QUEUE OR STREAM
                            |
                            v
                   EVENT SOURCE MAPPING
                            |
                     POLL FOR RECORDS
                            |
                            v
                      CREATE BATCH
                            |
                            v
                       AWS LAMBDA
                            |
                            v
                      PROCESS RECORDS
```

### Processing Workflow

1. Producers write messages or records to a queue or stream.
2. Lambda-managed pollers retrieve available records.
3. The event source mapping groups records into batches according to its configuration.
4. Lambda invokes the function with the batch.
5. The function processes the records.
6. The event source mapping handles subsequent processing according to the source and configuration.

### Important Concept

**Event Source Mapping = Lambda-managed polling and batch invocation.**

### AWS Exam Point

When a question mentions Lambda processing records from SQS, Kinesis Data Streams, or DynamoDB Streams, think of event source mappings.

---

## 23. Amazon SQS and Lambda Integration

Amazon SQS is commonly used to decouple applications.

Lambda can process messages from SQS using an event source mapping.

### Architecture

```text
                       APPLICATION
                            |
                            v
                       AMAZON SQS
                            |
                     MESSAGE BACKLOG
                            |
                            v
                   EVENT SOURCE MAPPING
                            |
                       POLL MESSAGES
                            |
                            v
                       MESSAGE BATCH
                            |
                            v
                        AWS LAMBDA
                            |
                            v
                     PROCESS MESSAGES
```

### Processing Flow

1. An application sends messages to SQS.
2. Messages remain available in the queue.
3. Lambda-managed pollers retrieve messages.
4. Messages are passed to the Lambda function in batches.
5. Lambda processes the messages.
6. Successfully processed messages are deleted by the integration.
7. Failed messages can become visible again after the visibility timeout, depending on the failure-handling configuration.

### Example SQS Event

```json
{
    "Records": [
        {
            "messageId": "message-001",
            "body": "Process recipe R1001"
        },
        {
            "messageId": "message-002",
            "body": "Process recipe R1002"
        }
    ]
}
```

### Example Lambda Handler

```python
def lambda_handler(event, context):

    for record in event["Records"]:

        message_id = record["messageId"]
        message_body = record["body"]

        print(f"Message ID: {message_id}")
        print(f"Processing: {message_body}")
```

### Important Clarification

Unlike a custom EC2-based SQS consumer, the Lambda event source mapping handles polling and successful message deletion.

Production implementations should also account for duplicate delivery and partial batch failures.

### AWS Exam Point

**Amazon SQS + Lambda = Serverless, decoupled message processing.**

---

## 24. Amazon Kinesis Data Streams and Lambda Integration

Lambda can process streaming data from Amazon Kinesis Data Streams using an event source mapping.

### Architecture

```text
                     DATA PRODUCERS
                            |
                            v
                  KINESIS DATA STREAM
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
           SHARD 1       SHARD 2       SHARD 3
              |             |             |
              +-------------+-------------+
                            |
                            v
                   EVENT SOURCE MAPPING
                            |
                            v
                        AWS LAMBDA
                            |
                            v
                    STREAM PROCESSING
```

### Example Use Cases

- Application log processing
- Financial transaction analysis
- IoT data processing
- Real-time monitoring
- Streaming data transformation

### Important Concept

Lambda reads records from the stream through its event source mapping and processes them in batches.

Kinesis shards influence the available processing parallelism.

### AWS Exam Point

**Kinesis Data Streams + Lambda = Serverless streaming data processing.**

---

## 25. DynamoDB Streams and Lambda Integration

DynamoDB Streams can capture changes made to items in a DynamoDB table.

Lambda can process these changes using an event source mapping.

### Architecture

```text
                       APPLICATION
                            |
                            v
                        DYNAMODB
                            |
                   ITEM INSERT / UPDATE
                        / DELETE
                            |
                            v
                     DYNAMODB STREAMS
                            |
                            v
                   EVENT SOURCE MAPPING
                            |
                            v
                        AWS LAMBDA
                            |
                            v
                    PROCESS DATA CHANGE
```

### Example Use Cases

- Audit processing
- Data synchronization
- Application notifications
- Updating downstream systems
- Event-driven business workflows

### Important Concept

DynamoDB Streams provides change records, while Lambda executes the processing logic.

---

## 26. Push-Based Triggers vs. Event Source Mapping

This is one of the most important architectural distinctions in the lecture.

### Push-Based Integration

```text
EVENT SOURCE
     |
     | Invokes Lambda
     v
AWS LAMBDA
```

### Poll-Based Event Source Mapping

```text
QUEUE / STREAM
      ^
      | Polls for records
      |
EVENT SOURCE MAPPING
      |
      | Invokes with records
      v
AWS LAMBDA
```

### Comparison

| Feature | Push-Based Integration | Event Source Mapping |
|---|---|---|
| Invocation Initiator | Event source or caller | Lambda-managed pollers |
| Data Retrieval | Event source sends invocation | Pollers retrieve records |
| Batching | Depends on integration | Configurable within source limits |
| Common Sources | S3, SNS, API Gateway, EventBridge | SQS, Kinesis, DynamoDB Streams, MSK |
| Permissions | Often resource-based invocation permissions | Execution role permissions to read source |
| Typical Use Case | Event notifications and API requests | Queue and stream processing |

### AWS Exam Memory Trick

```text
S3 / SNS / EventBridge / API Gateway
                |
                v
          PUSH / INVOKE


SQS / Kinesis / DynamoDB Streams
                |
                v
       POLL / EVENT SOURCE MAPPING
```

### Important Clarification

The Lambda console may describe both types of integrations as triggers.

The important distinction is how records reach the function: direct invocation versus Lambda-managed polling.

---

## 27. Lambda Invocation Models

The following classification extends the lecture's discussion of triggers and event source mappings.

Lambda integrations commonly use three processing models.

### 27.1 Synchronous Invocation

The caller invokes Lambda and waits for a response.

```text
CALLER
   |
   | Request
   v
AWS LAMBDA
   |
   | Response
   v
CALLER
```

Example:

```text
API Gateway --> Lambda --> HTTP Response
```

Typical use cases:

- REST APIs
- Form submissions
- Request-response applications

### 27.2 Asynchronous Invocation

The event source submits an event to Lambda without waiting for the function's processing result.

```text
EVENT SOURCE
      |
      v
LAMBDA INTERNAL EVENT QUEUE
      |
      v
FUNCTION EXECUTION
```

Example:

```text
S3 Object Created --> Lambda --> Process Object
```

Typical use cases:

- Image processing
- File processing
- Notifications
- Background automation

### 27.3 Poll-Based Invocation

Lambda-managed pollers retrieve records from a queue or stream and invoke the function synchronously with the retrieved batch.

```text
QUEUE / STREAM
      |
      v
EVENT SOURCE MAPPING
      |
      v
LAMBDA FUNCTION
```

Typical use cases:

- SQS message processing
- Kinesis stream processing
- DynamoDB Streams processing

### Comparison

| Invocation Model | Example Source | Processing Behavior |
|---|---|---|
| Synchronous | API Gateway | Caller waits for result |
| Asynchronous | Amazon S3, SNS, EventBridge | Event submitted for processing |
| Poll-Based | SQS, Kinesis, DynamoDB Streams | Lambda-managed pollers retrieve records |

### Important Concept

Invocation behavior influences retry handling, error management, and application architecture.

---

## 28. AWS Lambda and IAM Permissions

Lambda functions frequently need to interact with other AWS services.

For example, a function might need to:

- Read objects from S3
- Write objects to S3
- Update DynamoDB tables
- Publish SNS notifications
- Retrieve secrets
- Write CloudWatch logs

To perform these operations, Lambda requires appropriate IAM permissions.

The lecture introduces two important permission mechanisms:

1. Lambda execution role
2. Lambda resource-based policy

### Architecture

```text
                     EVENT SOURCE
                          |
                          | Permission to invoke
                          v
               RESOURCE-BASED POLICY
                          |
                          v
                      AWS LAMBDA
                          |
                          | Execution role permissions
                          v
                    TARGET AWS SERVICE
```

### Important Concept

These two permission mechanisms solve different problems.

---

## 29. Lambda Execution Role

A Lambda execution role is an IAM role that grants the Lambda function permission to access AWS services and resources.

Lambda assumes this role during execution.

### Architecture

```text
                      AWS LAMBDA
                           |
                           v
                    IAM EXECUTION ROLE
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
         AMAZON S3      DYNAMODB     CLOUDWATCH
```

### Example Permissions

| Operation | Required IAM Action |
|---|---|
| Read S3 object | `s3:GetObject` |
| Write S3 object | `s3:PutObject` |
| Insert DynamoDB item | `dynamodb:PutItem` |
| Update DynamoDB item | `dynamodb:UpdateItem` |
| Read DynamoDB item | `dynamodb:GetItem` |
| Publish SNS message | `sns:Publish` |
| Receive SQS message | `sqs:ReceiveMessage` |

### Example IAM Trust Policy

The execution role must trust the Lambda service.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "lambda.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

### Important Concept

The trust policy determines who can assume the role.

The permissions policies determine what actions the assumed role can perform.

### AWS Exam Point

**Lambda needs to access another AWS service → IAM Execution Role.**

---

## 30. Example Execution Role Permissions for S3

Consider a Lambda function that reads an original image from one S3 bucket and writes a processed image to another bucket.

### Architecture

```text
                   SOURCE S3 BUCKET
                          |
                          | GetObject
                          v
                      AWS LAMBDA
                          |
                     PROCESS IMAGE
                          |
                          | PutObject
                          v
                DESTINATION S3 BUCKET
```

### Example IAM Permissions Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadSourceImages",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::ritual-roast-source-images/*"
            ]
        },
        {
            "Sid": "WriteProcessedImages",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::ritual-roast-processed-images/*"
            ]
        }
    ]
}
```

### Important Concept

The execution role should grant only the permissions required by the function.

This follows the principle of least privilege.

The example assumes appropriate bucket and encryption permissions. Additional permissions may be required when using customer-managed KMS keys.

---

## 31. Lambda Resource-Based Policy

A Lambda resource-based policy grants permissions to supported AWS services, accounts, or principals to access or invoke the Lambda function.

### Example

An S3 bucket needs to invoke a Lambda function whenever an object is uploaded.

The Lambda function must allow Amazon S3 to invoke it.

### Architecture

```text
                     AMAZON S3
                          |
                          | InvokeFunction
                          v
               LAMBDA RESOURCE-BASED POLICY
                          |
                          v
                      AWS LAMBDA
```

### Example Resource-Based Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowS3Invocation",
            "Effect": "Allow",
            "Principal": {
                "Service": "s3.amazonaws.com"
            },
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:eu-west-2:123456789012:function:process-image",
            "Condition": {
                "ArnLike": {
                    "AWS:SourceArn": "arn:aws:s3:::ritual-roast-source-images"
                },
                "StringEquals": {
                    "AWS:SourceAccount": "123456789012"
                }
            }
        }
    ]
}
```

The account ID, function name, region, and bucket name are illustrative.

### Important Concept

The resource-based policy is attached to the Lambda function.

It authorizes the specified principal or service to perform the permitted action on that function.

### AWS Exam Point

**Another AWS service needs permission to invoke Lambda → Lambda Resource-Based Policy, where required by the integration.**

---

## 32. Execution Role vs. Resource-Based Policy

This is a critical AWS certification concept.

### Complete Permission Architecture

```text
                       AMAZON S3
                     SOURCE BUCKET
                           |
                           | InvokeFunction
                           v
                +-----------------------+
                | RESOURCE-BASED POLICY |
                | Allows S3 Invocation  |
                +-----------------------+
                           |
                           v
                     AWS LAMBDA
                           |
                +-----------------------+
                |    EXECUTION ROLE     |
                | Grants AWS API Access |
                +-----------------------+
                           |
              +------------+------------+
              |                         |
              v                         v
         READ S3 OBJECT            WRITE S3 OBJECT
              |                         |
              v                         v
         SOURCE BUCKET           DESTINATION BUCKET
```

### Comparison

| Feature | Execution Role | Resource-Based Policy |
|---|---|---|
| Policy Location | IAM role | Lambda function |
| Primary Purpose | Authorize function actions | Authorize access to the function |
| Permission Direction | Lambda to AWS resources | External principal or service to Lambda |
| Example | Lambda reads S3 | S3 invokes Lambda |
| Principal | Lambda assumes IAM role | Authorized service, account, or principal |
| Common Action | `s3:GetObject` | `lambda:InvokeFunction` |

### Memory Trick

```text
INBOUND PERMISSIONS
        |
        v
RESOURCE-BASED POLICY
        |
        v
    AWS LAMBDA
        |
        v
  EXECUTION ROLE
        |
        v
OUTBOUND AWS API PERMISSIONS
```

### Important Clarification

The inbound/outbound terminology describes authorization direction, not network traffic or security group rules.

Same-account IAM principals may also invoke Lambda using appropriate identity-based permissions.

---

## 33. Lambda Deployment Package Limits

The lecture highlights important deployment package limits.

### ZIP Deployment Limits

| Configuration | Limit |
|---|---:|
| Direct ZIP Upload | 50 MB compressed |
| Uncompressed Package | 250 MB |
| Container Image | 10 GB uncompressed |

### Important Clarifications

- The 50 MB compressed limit applies to direct ZIP uploads through the Lambda API or console.
- Larger compressed ZIP packages can be uploaded through Amazon S3, subject to the uncompressed size limit.
- The 250 MB uncompressed limit includes the function package, layers, and applicable custom runtime contents.
- Container images have a separate size limit.

### Architecture

```text
                    DEPLOYMENT OPTIONS
                            |
              +-------------+-------------+
              |                           |
              v                           v
          ZIP ARCHIVE                CONTAINER IMAGE
              |                           |
              v                           v
      50 MB DIRECT UPLOAD            UP TO 10 GB
              |
              v
      250 MB UNCOMPRESSED
```

### AWS Exam Point

Remember the commonly tested Lambda ZIP deployment limits:

**50 MB compressed direct upload**

**250 MB uncompressed**

---

## 34. Lambda Execution Timeout

This is one of the most important AWS certification limits discussed in the lecture.

A standard Lambda function has a maximum execution duration of:

**900 seconds = 15 minutes**

### Timeout Configuration

| Configuration | Value |
|---|---:|
| Minimum Timeout | 1 second |
| Maximum Timeout | 900 seconds |
| Maximum Duration | 15 minutes |
| Default Timeout | 3 seconds |

### Architecture

```text
                     FUNCTION INVOCATION
                              |
                              v
                       START EXECUTION
                              |
                              v
                      PROCESS WORKLOAD
                              |
                     COMPLETED IN TIME?
                        /           \
                      YES            NO
                       |              |
                       v              v
                    SUCCESS       FUNCTION TIMEOUT
```

### Example

A Lambda function is configured with a timeout of 60 seconds.

If the function does not complete within 60 seconds, Lambda terminates the invocation.

Increasing the timeout can help, but only up to the maximum supported duration of 900 seconds.

### AWS Exam Point

**Lambda maximum invocation duration = 15 minutes.**

---

## 35. When AWS Lambda Is Not Suitable

Lambda is not the appropriate compute service for every workload.

Consider a company that needs to perform a data-processing operation that takes 45 minutes.

### Unsuitable Architecture

```text
                    DATA PROCESSING JOB
                            |
                            v
                        AWS LAMBDA
                            |
                            v
                    REQUIRED TIME: 45 MIN
                            |
                            v
                    MAXIMUM TIME: 15 MIN
                            |
                            v
                          TIMEOUT
```

### Alternative AWS Services

| Requirement | Suitable Service |
|---|---|
| Long-running containerized processing | Amazon ECS / AWS Fargate |
| General-purpose long-running compute | Amazon EC2 |
| Batch processing jobs | AWS Batch |
| Apache Spark or Hadoop processing | Amazon EMR |
| Large-scale ETL processing | AWS Glue |
| Multi-step workflow orchestration | AWS Step Functions |

### Important Clarification

AWS Step Functions can coordinate multiple Lambda functions or other compute services.

However, Step Functions does not increase the 15-minute execution limit of an individual standard Lambda invocation.

### AWS Exam Point

If a single processing operation requires more than 15 minutes and cannot be divided into smaller operations, consider an alternative compute service.

---

## 36. Lambda Pricing Model

Lambda uses a usage-based pricing model.

The primary pricing components include:

- Number of requests
- Execution duration
- Configured memory
- Applicable additional features

### Simplified Pricing Model

```text
LAMBDA COST
    |
    +-- REQUEST CHARGES
    |
    +-- COMPUTE DURATION CHARGES
    |
    +-- APPLICABLE ADDITIONAL CHARGES
```

### Traditional Compute Model

```text
EC2 INSTANCE RUNNING
        |
        +-- Processing requests
        |
        +-- Waiting for requests
        |
        +-- Idle periods
        |
        v
INSTANCE USAGE CHARGES
```

### Lambda Compute Model

```text
EVENT OCCURS
     |
     v
FUNCTION EXECUTES
     |
     v
EXECUTION COMPLETES
     |
     v
USAGE-BASED CHARGES
```

### Comparison

| Feature | Amazon EC2 | AWS Lambda |
|---|---|---|
| Billing Model | Instance usage | Requests and execution duration |
| Idle Compute | Running instances incur charges | No standard invocation-duration charge while idle |
| Capacity Management | Customer-configured | AWS-managed |
| Suitable Workloads | Continuous or general-purpose workloads | Intermittent and event-driven workloads |

### Important Clarification

Lambda is not always cheaper than EC2 or ECS.

High-volume, continuously running workloads may be more economical on other compute platforms.

Features such as Provisioned Concurrency can also introduce charges outside active function execution.

---

## 37. Real-World Example: Ritual Roast Recipe Submission

The lecture uses the Ritual Roast application as an example of a suitable Lambda workload.

A customer submits a recipe through a web application.

The backend needs to validate the recipe and store it in a database.

### Architecture

```text
                       CUSTOMER
                           |
                           v
                   RITUAL ROAST WEBSITE
                           |
                           v
                      RECIPE FORM
                           |
                           v
                       API GATEWAY
                           |
                           v
                        AWS LAMBDA
                           |
                  +--------+--------+
                  |                 |
                  v                 v
             VALIDATE RECIPE    PROCESS DATA
                  |                 |
                  +--------+--------+
                           |
                           v
                        DYNAMODB
                           |
                           v
                    SUCCESS RESPONSE
```

### Processing Flow

1. The customer enters recipe information.
2. The customer submits the form.
3. The frontend sends an HTTP request to API Gateway.
4. API Gateway invokes Lambda.
5. Lambda validates the submitted information.
6. Lambda writes the recipe to DynamoDB.
7. Lambda returns a response.
8. API Gateway returns the response to the application.

### Example Request

```json
{
    "recipe_id": "R1001",
    "name": "Cappuccino",
    "category": "Coffee",
    "description": "Espresso with steamed milk"
}
```

### Example Lambda Function

```python
import json
import os
import boto3

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ["TABLE_NAME"])


def lambda_handler(event, context):

    try:
        recipe = json.loads(event.get("body") or "{}")

        if not recipe.get("recipe_id") or not recipe.get("name"):
            return {
                "statusCode": 400,
                "body": json.dumps({
                    "message": "Recipe ID and name are required"
                })
            }

        table.put_item(Item=recipe)

        return {
            "statusCode": 201,
            "body": json.dumps({
                "message": "Recipe created successfully"
            })
        }

    except json.JSONDecodeError:
        return {
            "statusCode": 400,
            "body": json.dumps({
                "message": "Invalid JSON request"
            })
        }
```

### Required Configuration

| Component | Configuration |
|---|---|
| Lambda Runtime | Python |
| Environment Variable | `TABLE_NAME` |
| DynamoDB Table | `ritual-roast-recipes` |
| Partition Key | `recipe_id` |
| Execution Role | `dynamodb:PutItem` permission |
| Trigger | API Gateway |
| Logging | Amazon CloudWatch Logs |

### Why Lambda Is Suitable

Recipe submission is a relatively short-lived operation.

It does not require a continuously running application server solely to process recipe submissions.

### Production Consideration

The example is illustrative and has not been deployed or tested as part of this lecture. Production implementations should include authentication, additional validation, duplicate-record handling, and appropriate error handling.

---

## 38. Real-World Example: Serverless Image Processing

An application allows customers to upload recipe images.

The organization wants to resize uploaded images automatically.

### Architecture

```text
                       CUSTOMER
                           |
                           v
                       UPLOAD IMAGE
                           |
                           v
                   SOURCE S3 BUCKET
                           |
                     OBJECT CREATED
                           |
                           v
                 RESOURCE-BASED POLICY
                           |
                           v
                       AWS LAMBDA
                           |
                    IAM EXECUTION ROLE
                           |
                           v
                     PROCESS IMAGE
                           |
                           v
                  DESTINATION S3 BUCKET
```

### Required Permissions

**Resource-Based Policy:**

- Allow the source S3 bucket to invoke Lambda.

**Execution Role:**

- Read the original image.
- Write the processed image.
- Write application logs.

### Benefits

- Event-driven processing
- No dedicated image-processing server
- Independent processing
- Automatic scaling within service limits
- Reduced idle compute costs

### Production Consideration

If the processed image is written to the same bucket that triggers Lambda, configure appropriate object prefixes or filters to prevent recursive invocations.

Using separate source and destination buckets is another way to avoid this problem.

---

## 39. Real-World Example: Serverless Order Processing

An e-commerce application needs to process customer orders asynchronously.

### Architecture

```text
                       CUSTOMER
                           |
                           v
                     ORDER APPLICATION
                           |
                           v
                        AMAZON SQS
                           |
                           v
                   EVENT SOURCE MAPPING
                           |
                           v
                        AWS LAMBDA
                           |
              +------------+------------+
              |            |            |
              v            v            v
          VALIDATE       UPDATE       PUBLISH
           ORDER        DYNAMODB        EVENT
```

### Benefits

- Decoupled order processing
- Queue-based workload buffering
- Independent scaling
- Reduced infrastructure administration
- Support for retry and failure-handling mechanisms

### Important Concept

The frontend can submit an order-processing message without waiting for the entire background workflow to complete.

---

## 40. AWS Lambda vs. Amazon EC2 vs. Amazon ECS

| Feature | AWS Lambda | Amazon EC2 | Amazon ECS |
|---|---|---|---|
| Compute Model | Function as a Service | Virtual machines | Container orchestration |
| Server Management | AWS-managed | Customer-managed guest OS | Depends on launch type |
| Application Packaging | ZIP or container image | Application installation | Container image |
| Execution Model | Invocation-based | Running instance | Running task or service |
| Maximum Invocation Duration | 15 minutes | No equivalent limit | No equivalent limit |
| CPU Configuration | Linked to memory | Instance type | Task CPU configuration |
| Memory Configuration | Function memory | Instance type | Task memory configuration |
| Scaling | Automatic within limits | EC2 Auto Scaling | ECS service/task scaling |
| Idle Capacity Charges | Generally none for standard invocation compute | Running instances incur charges | Running resources incur applicable charges |
| Typical Use Case | Event processing | General-purpose applications | Containerized applications |

### Architecture Selection

```text
                 APPLICATION REQUIREMENT
                            |
                            v
                  SHORT EVENT-DRIVEN TASK?
                       /           \
                     YES            NO
                      |              |
                      v              v
                  AWS LAMBDA    CONTAINERIZED?
                                  /       \
                                YES        NO
                                 |          |
                                 v          v
                            AMAZON ECS   AMAZON EC2
```

This is a simplified decision guide. Actual service selection also depends on performance, security, cost, runtime, operational, and application requirements.

---

## 41. Lambda Monitoring and Observability

The following production considerations extend the supplied lecture.

Amazon CloudWatch provides monitoring capabilities for Lambda functions.

### Important Lambda Metrics

| Metric | Description |
|---|---|
| Invocations | Number of function invocations |
| Errors | Number of failed function invocations |
| Duration | Time spent executing function code |
| Throttles | Invocation requests rejected due to capacity constraints |
| ConcurrentExecutions | Number of concurrent executions |
| IteratorAge | Age of records being processed for applicable stream sources |

### Architecture

```text
                      EVENT SOURCE
                           |
                           v
                       AWS LAMBDA
                           |
              +------------+------------+
              |                         |
              v                         v
       CLOUDWATCH METRICS        CLOUDWATCH LOGS
              |                         |
              v                         v
       CLOUDWATCH ALARMS          TROUBLESHOOTING
              |
              v
         NOTIFICATIONS
```

### Example Monitoring Requirements

- Detect increased Lambda error rates.
- Identify functions approaching their configured timeout.
- Monitor invocation latency.
- Detect concurrency throttling.
- Monitor SQS backlog.
- Monitor streaming consumer lag.

### Production Recommendation

Monitor both the Lambda function and its upstream and downstream dependencies.

A Lambda function may appear healthy while an SQS backlog or downstream database latency continues to increase.

---

## 42. Production Architecture Considerations

### 42.1 Least Privilege

Grant the function only the permissions required to perform its intended operations.

### 42.2 Idempotency

Event-driven systems can deliver the same event more than once.

Functions should be designed to avoid unintended duplicate business operations.

### 42.3 Error Handling

Handle expected application errors and define suitable retry and failure-handling mechanisms.

### 42.4 Timeout Configuration

Configure the timeout according to the expected processing duration.

Avoid unnecessarily high timeouts for lightweight functions.

### 42.5 Memory Optimization

Evaluate different memory configurations to balance performance and cost.

### 42.6 External Dependencies

Database latency, network latency, and external API failures can affect Lambda execution duration.

### 42.7 Secrets Management

Avoid hardcoding passwords and credentials in function code.

Use appropriate services such as AWS Secrets Manager.

### 42.8 Persistent State

Do not rely on execution environment reuse for persistent application state.

### 42.9 Concurrency

Automatic scaling must be considered alongside downstream service capacity.

A large number of concurrent Lambda invocations can overload a database or external API.

### 42.10 Function Responsibility

Design functions around clearly defined business responsibilities.

A function should ideally perform a focused operation rather than becoming an unnecessarily complex application.

---

## 43. Common Mistakes

### Mistake 1: Assuming Serverless Means No Servers

Servers still exist, but AWS manages the underlying infrastructure.

### Mistake 2: Configuring CPU Independently of Memory

Lambda CPU capacity is proportional to configured memory.

### Mistake 3: Assuming More Memory Always Improves Performance

Performance depends on the workload's actual bottleneck.

### Mistake 4: Assuming Execution Environment Reuse Is Guaranteed

Lambda may create a new execution environment at any time.

### Mistake 5: Storing Persistent Data in Execution Environment Memory

Execution environments are temporary and should not be treated as durable storage.

### Mistake 6: Confusing Lambda Container Images with ECS Services

Lambda container images still follow the Lambda invocation model.

### Mistake 7: Assuming SQS Directly Pushes Messages to Lambda

Lambda-managed event source mappings poll SQS.

### Mistake 8: Confusing Execution Roles with Resource-Based Policies

Execution roles authorize Lambda's actions.

Resource-based policies authorize access to the Lambda function.

### Mistake 9: Assuming Lambda Can Run Indefinitely

A standard Lambda invocation has a maximum duration of 15 minutes.

### Mistake 10: Assuming Every Event Has the Same JSON Structure

Event payloads differ between S3, API Gateway, SQS, Kinesis, and other sources.

### Mistake 11: Assuming Lambda Is Always Cheaper Than EC2

Cost depends on workload characteristics and usage.

### Mistake 12: Ignoring Duplicate Event Delivery

Event-driven functions should be designed to handle duplicate processing safely.

### Mistake 13: Creating Recursive S3 Invocations

Writing output to the same triggering bucket without appropriate filters can cause repeated invocations.

### Mistake 14: Assuming Lambda Eliminates All Security Responsibilities

Customers remain responsible for application code, dependencies, permissions, and data protection.

---

## 44. AWS Certification Exam Scenarios

### Scenario 1 – Serverless Compute

A company wants to execute application code without provisioning or managing servers.

**Answer: AWS Lambda**

### Scenario 2 – Function Entry Point

A developer needs to configure the method that Lambda executes when invoked.

**Answer: Lambda Function Handler**

### Scenario 3 – Increase CPU Capacity

A Lambda function is CPU-intensive and needs additional processing capacity.

**Answer: Increase the configured memory allocation.**

### Scenario 4 – Deployment Package

A developer wants to package Python code and its dependencies into a ZIP archive.

**Answer: Lambda ZIP Deployment Package**

### Scenario 5 – Customized Runtime

A company wants to package an application using a Lambda-compatible container image.

**Answer: Lambda Container Image stored in Amazon ECR**

### Scenario 6 – S3 File Processing

A company wants to automatically process files when they are uploaded to an S3 bucket.

**Answer: S3 Event Notifications + AWS Lambda**

### Scenario 7 – Serverless REST API

A company wants to process HTTP requests without managing application servers.

**Answer: Amazon API Gateway + AWS Lambda**

### Scenario 8 – SQS Message Processing

A company wants Lambda to retrieve and process messages from an SQS queue.

**Answer: Lambda Event Source Mapping**

### Scenario 9 – Streaming Data Processing

A company wants Lambda to process records from Kinesis Data Streams.

**Answer: Lambda Event Source Mapping**

### Scenario 10 – DynamoDB Change Processing

A company wants to execute application logic when DynamoDB items change.

**Answer: DynamoDB Streams + Lambda Event Source Mapping**

### Scenario 11 – Lambda Access to DynamoDB

A Lambda function needs permission to write items to a DynamoDB table.

**Answer: IAM Execution Role with appropriate DynamoDB permissions**

### Scenario 12 – S3 Invoking Lambda

An S3 bucket needs permission to invoke a Lambda function.

**Answer: Lambda Resource-Based Policy**

### Scenario 13 – Long-Running Processing

A data-processing operation requires 45 minutes to complete and cannot be divided into smaller operations.

**Answer: Consider ECS/Fargate, AWS Batch, EC2, or another suitable compute service instead of a standard Lambda invocation.**

### Scenario 14 – Maximum Execution Duration

A developer wants to configure the maximum possible Lambda timeout.

**Answer: 900 seconds or 15 minutes**

### Scenario 15 – Maximum Memory

A function requires the maximum supported standard Lambda memory allocation.

**Answer: 10,240 MB**

### Scenario 16 – Minimum Memory

A lightweight Lambda function requires the minimum supported memory configuration.

**Answer: 128 MB**

### Scenario 17 – Execution Environment Initialization

A Lambda invocation experiences additional latency because a new execution environment must be initialized.

**Answer: Cold Start**

### Scenario 18 – Execution Environment Reuse

A subsequent invocation uses an existing initialized execution environment.

**Answer: Warm Invocation**

### Scenario 19 – Large ZIP Deployment

A deployment package exceeds the direct ZIP upload limit but remains within the uncompressed package limit.

**Answer: Upload the deployment package through Amazon S3.**

### Scenario 20 – Intermittent Workload

An application executes short processing tasks occasionally and does not need a continuously running server.

**Answer: AWS Lambda**

---

## 45. Interview Questions

### Q1. What is AWS Lambda?

AWS Lambda is a serverless compute service that executes code without requiring customers to provision or manage servers.

### Q2. What does FaaS stand for?

Function as a Service.

### Q3. What is a Lambda function handler?

The configured entry point that Lambda invokes to process an event.

### Q4. Can a Lambda function contain multiple methods?

Yes. However, the function has one configured handler entry point.

### Q5. What is the event object?

It contains input data supplied by the invocation source.

### Q6. What is the context object?

It contains information about the invocation and execution environment.

### Q7. What deployment package formats does Lambda support?

ZIP archives and compatible container images.

### Q8. Where are Lambda container images stored?

Amazon Elastic Container Registry (ECR).

### Q9. What is a Lambda execution environment?

An AWS-managed environment containing the runtime, application code, and compute resources required to execute a function.

### Q10. How is CPU allocated in Lambda?

CPU capacity is proportional to configured memory.

### Q11. How do you increase Lambda CPU capacity?

Increase the configured memory allocation.

### Q12. What is the minimum Lambda memory allocation?

128 MB.

### Q13. What is the maximum Lambda memory allocation?

10,240 MB.

### Q14. What is the maximum Lambda execution duration?

900 seconds, or 15 minutes, for a standard invocation.

### Q15. What is the maximum direct compressed ZIP upload size?

50 MB.

### Q16. What is the maximum uncompressed ZIP deployment size?

250 MB, including layers and applicable runtime contents.

### Q17. What is the maximum Lambda container image size?

10 GB uncompressed.

### Q18. What is a Lambda cold start?

Initialization of a new execution environment before function execution.

### Q19. What is a warm invocation?

An invocation that reuses an initialized execution environment.

### Q20. Is execution environment reuse guaranteed?

No.

### Q21. What is a Lambda trigger?

A configured integration that connects a function to an event source.

### Q22. What is an event source mapping?

A Lambda-managed resource that polls supported event sources and invokes a function with retrieved records.

### Q23. Does Amazon SQS directly push messages to Lambda?

No. Lambda-managed pollers retrieve messages through an event source mapping.

### Q24. Can Lambda process Kinesis Data Streams records?

Yes, using an event source mapping.

### Q25. Can Lambda process DynamoDB changes?

Yes, using DynamoDB Streams and an event source mapping.

### Q26. What is a Lambda execution role?

An IAM role that grants the function permissions to access AWS resources.

### Q27. What is a Lambda resource-based policy?

A policy attached to the Lambda function that grants authorized principals or services permission to access or invoke it.

### Q28. What is the difference between an execution role and a resource-based policy?

An execution role authorizes actions performed by Lambda. A resource-based policy authorizes access to the Lambda function.

### Q29. What happens when Lambda reaches its configured timeout?

Lambda terminates the invocation.

### Q30. Is Lambda suitable for a single processing task requiring 45 minutes?

Not as a standard individual invocation. Consider an alternative compute service or redesign the workload into smaller operations.

### Q31. How is Lambda priced?

Primarily through requests, execution duration, configured resources, and applicable additional features.

### Q32. Why is Lambda suitable for intermittent workloads?

It does not require customers to maintain continuously running compute resources solely to wait for requests.

### Q33. Can increasing memory reduce Lambda costs?

Yes, if the increased compute capacity reduces execution duration sufficiently.

### Q34. How do you monitor Lambda functions?

Using services such as Amazon CloudWatch Metrics and CloudWatch Logs.

### Q35. How do you prevent recursive S3-triggered Lambda invocations?

Use separate source and destination buckets or appropriate event notification filters.

---

## 46. Key Takeaways

1. AWS Lambda is a serverless compute service.
2. Lambda follows the Function as a Service model.
3. AWS manages the underlying compute infrastructure.
4. Lambda executes application code in response to invocations.
5. A function has one configured handler entry point.
6. The event object contains invocation input.
7. The context object contains invocation information.
8. Lambda supports ZIP deployment packages.
9. Lambda supports compatible container images.
10. Container images are stored in Amazon ECR.
11. Lambda provides an execution environment for function execution.
12. CPU allocation is proportional to configured memory.
13. Increasing memory can increase CPU and network capacity.
14. Lambda memory ranges from 128 MB to 10,240 MB.
15. Execution environments may be reused.
16. Cold starts involve execution environment initialization.
17. Warm invocations reuse initialized environments.
18. S3 can invoke Lambda through event notifications.
19. API Gateway can invoke Lambda for HTTP request processing.
20. Event source mappings poll supported queues and streams.
21. SQS integrates with Lambda through event source mappings.
22. Kinesis integrates with Lambda through event source mappings.
23. DynamoDB Streams integrates with Lambda through event source mappings.
24. IAM execution roles authorize Lambda's actions.
25. Resource-based policies authorize access to Lambda functions.
26. Direct ZIP uploads support packages up to 50 MB compressed.
27. ZIP deployment packages support up to 250 MB uncompressed.
28. Lambda container images support up to 10 GB uncompressed.
29. A standard Lambda invocation has a maximum timeout of 15 minutes.
30. Lambda is particularly suitable for short-lived, event-driven workloads.

---

## 47. AWS Exam Cheat Sheet

| Requirement | AWS Service or Feature |
|---|---|
| Execute Code Without Managing Servers | **AWS Lambda** |
| Serverless Compute Model | **Function as a Service** |
| Function Entry Point | **Handler** |
| Invocation Input | **Event Object** |
| Invocation Metadata | **Context Object** |
| Standard Deployment Package | **ZIP Archive** |
| Customized Container Packaging | **Container Image** |
| Container Image Repository | **Amazon ECR** |
| Increase CPU Capacity | **Increase Memory** |
| Minimum Memory | **128 MB** |
| Maximum Memory | **10,240 MB** |
| Maximum Direct ZIP Upload | **50 MB Compressed** |
| Maximum Uncompressed ZIP Package | **250 MB** |
| Maximum Container Image | **10 GB Uncompressed** |
| Maximum Execution Timeout | **900 Seconds / 15 Minutes** |
| Initialize New Environment | **Cold Start** |
| Reuse Existing Environment | **Warm Invocation** |
| Process S3 Upload | **S3 Event + Lambda** |
| Process HTTP Requests | **API Gateway + Lambda** |
| Process SQS Messages | **Event Source Mapping** |
| Process Kinesis Records | **Event Source Mapping** |
| Process DynamoDB Changes | **DynamoDB Streams + Event Source Mapping** |
| Lambda Accessing AWS Resources | **IAM Execution Role** |
| AWS Service Invoking Lambda | **Resource-Based Policy, where required** |
| Long-Running Processing | **ECS / Fargate / EC2 / AWS Batch** |
| Workflow Orchestration | **AWS Step Functions** |
| Function Monitoring | **Amazon CloudWatch** |

---

## 48. Final Architecture Summary

```text
                    AWS LAMBDA ARCHITECTURE
                    =======================


                    PUSH-BASED INTEGRATIONS
                    -----------------------

       +----------+----------+----------+-----------+
       |          |          |          |           |
       v          v          v          v           v
      S3         SNS    API GATEWAY  EVENTBRIDGE  SDK CALLER
       |          |          |          |           |
       +----------+----------+----------+-----------+
                             |
                             v
                   INVOCATION AUTHORIZATION
                             |
                             |
                             v
                       AWS LAMBDA
                             ^
                             |
                             |
                   EVENT SOURCE MAPPING
                             ^
                             |
       +----------+----------+----------+
       |          |          |          |
       |          |          |          |
      SQS      KINESIS    DYNAMODB     MSK
                           STREAMS

                    POLL-BASED INTEGRATIONS
                    -----------------------


                       AWS LAMBDA
                             |
                             v
                  EXECUTION ENVIRONMENT
                             |
       +----------+----------+----------+
       |          |          |          |
       v          v          v          v
     MEMORY      CPU       RUNTIME    FUNCTION
                                       CODE
       |          |          |          |
       +----------+----------+----------+
                             |
                             v
                      FUNCTION HANDLER
                             |
                             v
                       BUSINESS LOGIC
                             |
                             v
                       EXECUTION ROLE
                             |
       +----------+----------+----------+
       |          |          |          |
       v          v          v          v
      S3       DYNAMODB     SNS     OTHER AWS
                                     SERVICES


                      IMPORTANT LIMITS
                      ----------------

               MEMORY: 128 MB - 10,240 MB

               TIMEOUT: MAXIMUM 15 MINUTES

               ZIP DIRECT UPLOAD: 50 MB

               ZIP UNCOMPRESSED: 250 MB

               CONTAINER IMAGE: 10 GB


                      PERMISSION MODEL
                      ----------------

        EVENT SOURCE --> INVOCATION PERMISSION
                              |
                              v
                          AWS LAMBDA
                              |
                              v
                        EXECUTION ROLE
                              |
                              v
                        AWS RESOURCES
```

---

## 49. Related AWS Services

- AWS Lambda
- Amazon API Gateway
- Amazon S3
- Amazon SQS
- Amazon SNS
- Amazon EventBridge
- Amazon Kinesis Data Streams
- Amazon DynamoDB
- Amazon DynamoDB Streams
- Amazon MSK
- Amazon ECR
- Amazon ECS
- AWS Fargate
- Amazon EC2
- AWS Batch
- AWS Step Functions
- AWS IAM
- Amazon CloudWatch
- AWS Secrets Manager

---

## 50. AWS Documentation References

- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [AWS Lambda Quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [Lambda Execution Environment](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
- [Lambda Execution Roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Lambda Resource-Based Policies](https://docs.aws.amazon.com/lambda/latest/dg/access-control-resource-based.html)
- [Lambda Event Source Mapping](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html)
- [Lambda Memory Configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)

---
