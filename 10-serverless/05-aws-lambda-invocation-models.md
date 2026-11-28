# AWS Lambda – Invocation Models

AWS Lambda supports three primary invocation models:

- Synchronous invocation
- Asynchronous invocation
- Event source mapping

The invocation model determines how events are delivered, responses are returned, and errors are handled.

## 1. Synchronous Invocation

In synchronous invocation, the client invokes a Lambda function and waits for the execution result.

Lambda processes the request and returns a success or failure response to the caller.

### Architecture

```text
Client <----> API Gateway <----> Lambda
                                   |
                                   v
                                Database
```

### Key Characteristics

- The client waits for the function to complete.
- Lambda returns the execution result directly.
- The caller is responsible for error handling and retries.
- Exponential backoff can be used when retrying transient failures.

### Common Invocation Sources

- Amazon API Gateway
- AWS CLI
- AWS SDK

**Use case:** A customer submits a recipe through a website and waits for confirmation that the recipe has been saved.

## 2. Asynchronous Invocation

In asynchronous invocation, the event source submits an event to Lambda without waiting for the function execution result.

Lambda places the event in an internal queue and returns an acknowledgement. Lambda then processes the event independently.

### Architecture

```text
Amazon S3
    |
    | Object Created Event
    v
Lambda Internal Event Queue
    |
    v
Lambda Function
    |
    v
Destination S3 Bucket
```

### Common Invocation Sources

- Amazon S3
- Amazon SNS
- Amazon EventBridge

### Error Handling

If the function returns an error, Lambda automatically retries the invocation.

| Attempt | Retry Interval |
|---|---|
| Initial invocation | Immediate |
| First retry | After 1 minute |
| Second retry | After another 2 minutes |

By default, Lambda makes a total of three execution attempts, including the original invocation.

Failed events can be sent to a Dead Letter Queue (DLQ), such as Amazon SQS or Amazon SNS, for further investigation.

Throttling and system errors follow a different retry mechanism, with retries continuing for up to six hours by default.

**Use case:** Automatically resize an image uploaded to an S3 bucket and save the processed image to another bucket.

## 3. Event Source Mapping

An event source mapping is a Lambda-managed resource that polls supported queues and streams, retrieves records, and invokes a Lambda function with batches of records.

### Supported Event Sources

- Amazon SQS
- Amazon Kinesis Data Streams
- Amazon DynamoDB Streams
- Amazon MSK

### Architecture

```text
User Upload
     |
     v
Amazon S3 (Source Bucket)
     |
     | Event Notification
     v
Amazon SQS
     |
     | Records retrieved by pollers
     v
Event Source Mapping
     |
     | Batch of records
     v
Lambda Function
     |
     v
Amazon S3 (Destination Bucket)
```

In this architecture, SQS buffers event notifications, allowing the producer and consumer to operate independently.

Lambda retrieves the S3 object information from the SQS message and downloads the actual image from S3.

### Event Pollers

- Lambda manages pollers that retrieve records from the event source.
- Pollers automatically scale based on workload and source-specific limits.
- Supported event sources can use provisioned mode to configure minimum and maximum event pollers.

### Batching Configuration

| Configuration | Description |
|---|---|
| Batch Size | Maximum number of records per invocation |
| Maximum Batching Window | Maximum time spent collecting records |
| Maximum Payload Size | 6 MB per invocation |

Lambda invokes the function when any of the following conditions is met:

- The configured batch size is reached.
- The maximum batching window expires.
- The payload reaches the 6 MB limit.

**Important:** Configure the batch size carefully so that the function can process the records within Lambda's maximum execution timeout of 15 minutes.

The batching window occurs before function invocation and does not consume the function's execution timeout.

### IAM Permissions

The Lambda execution role must have appropriate permissions to retrieve and process records from the event source.

For example, SQS integration requires:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`

AWS provides the managed policy `AWSLambdaSQSQueueExecutionRole` for this integration.

Additional permissions may be required for encrypted queues.

## 4. Lambda Idempotency

Asynchronous invocations and event source mappings can result in duplicate event delivery.

An idempotent function ensures that processing the same event multiple times does not produce unintended duplicate business operations.

### Example: Coffee Voucher

A customer requests a free coffee voucher through the Ritual Roast application.

```text
Incoming Request
       |
       v
Check Unique Request ID
       |
       +-- Already processed --> Return existing result
       |
       +-- New request --------> Issue voucher
                                 Record request ID
```

Even if Lambda receives the same event multiple times, the customer should receive only one voucher.

Amazon DynamoDB can be used to track processed request IDs. Conditional writes help prevent duplicate processing when multiple invocations occur concurrently.

**Important:** Idempotency is the responsibility of the application developer.

## 5. Invocation Models Comparison

| Feature | Synchronous | Asynchronous | Event Source Mapping |
|---|---|---|---|
| Invocation Mechanism | Direct invocation | Event submitted to Lambda | Lambda-managed polling |
| Caller Waits for Execution Result | Yes | No | No direct producer response |
| Queue | Not required | Lambda internal queue | External queue or stream |
| Batch Processing | Not managed by Lambda | Not managed by Lambda | Supported |
| Retry Responsibility | Caller | Lambda | Event source mapping, source-specific behavior |
| Duplicate Processing | Possible | Possible | Possible |
| Common Sources | API Gateway, CLI, SDK | S3, SNS, EventBridge | SQS, Kinesis, DynamoDB Streams |

## 6. AWS Exam Cheat Sheet

| Scenario | Solution |
|---|---|
| Client requires an immediate execution response | Synchronous invocation |
| Process an uploaded S3 object in the background | Asynchronous invocation |
| Process messages from SQS | Event source mapping |
| Process Kinesis or DynamoDB Streams records | Event source mapping |
| Synchronous invocation fails | Caller handles retries |
| Asynchronous function execution fails | Two automatic retries by default |
| Retain failed asynchronous events | Dead Letter Queue |
| Prevent duplicate business operations | Idempotent function |
| Maximum event source mapping payload | 6 MB |
| Maximum standard Lambda execution timeout | 15 minutes |
| Lambda needs to retrieve SQS messages | IAM execution role with SQS permissions |
| Decouple producers and consumers | SQS + Lambda event source mapping |

## AWS Documentation

- [Synchronous Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-sync.html)
- [Asynchronous Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html)
- [Asynchronous Error Handling](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)
- [Event Source Mapping](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
