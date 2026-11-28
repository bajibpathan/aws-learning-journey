# AWS Lambda – Concurrency and Throttling

## 1. Lambda Concurrency

Lambda concurrency refers to the number of function invocations being processed simultaneously.

For example, when multiple customers submit recipes on the Ritual Roast website at the same time, Lambda processes these requests concurrently using separate execution environments.

By default, AWS Lambda provides a concurrency quota of **1,000 concurrent executions per AWS account, per Region**, shared across all functions.

This quota can be increased through AWS Service Quotas.

## 2. Execution Environment and Concurrency

A Lambda execution environment consists of two main execution phases:

| Phase | Description |
|---|---|
| Initialization (INIT) | Initializes the runtime, dependencies, and code outside the handler |
| Invocation (INVOKE) | Executes the function handler to process the request |

An execution environment can process only one invocation at a time under the standard Lambda execution model.

If another request arrives while an execution environment is busy, Lambda provisions another environment or uses an available one.

Once an invocation completes, Lambda may reuse the existing execution environment for subsequent requests.

### Concurrency Example

```text
Time ───────────────────────────────────────────>

Environment 1  [INIT][Request 1]     [Request 5]
Environment 2        [INIT][Request 2]
Environment 3           [INIT][Request 3]
Environment 4              [INIT][Request 4]
```

In this example:

- Lambda creates additional execution environments to handle overlapping requests.
- Peak concurrency reaches four.
- Request 5 reuses Environment 1 without requiring another initialization phase.

### Cold Start vs. Warm Invocation

| Cold Start | Warm Invocation |
|---|---|
| Creates and initializes a new execution environment | Reuses an existing execution environment |
| Includes initialization overhead | Avoids repeated initialization |
| Generally higher latency | Generally lower latency |

Execution environment reuse is not guaranteed.

## 3. Lambda Throttling

Throttling occurs when Lambda cannot accommodate additional invocations due to concurrency or scaling limits.

The throttling behavior depends on the invocation type.

### Synchronous Invocation

- Lambda returns an HTTP `429 Too Many Requests` error to the caller.
- The caller is responsible for implementing retry logic.

```text
Caller --> Lambda --> Concurrency limit reached
                              |
                              v
                     HTTP 429 Error
```

### Asynchronous Invocation

When an asynchronous invocation is throttled:

- Lambda returns the event to its internal event queue.
- Lambda retries the event for up to six hours by default.
- The retry interval increases exponentially from one second to a maximum of five minutes.
- If the queue contains a large backlog, Lambda reduces the rate at which it reads events and increases the retry interval.

```text
Event Source
     |
     v
Lambda Internal Queue <-------+
     |                        |
     v                        |
Lambda Function -----> Throttled
```

The six-hour retry behavior applies to throttling and system errors, rather than ordinary function code errors.

## 4. Reserved Concurrency

By default, Lambda functions share the available regional concurrency quota.

A high-traffic function could consume most of the available concurrency, causing other functions to experience throttling.

**Reserved concurrency** allocates a specified portion of the account's concurrency exclusively to a particular Lambda function.

It serves two purposes:

- Guarantees that the allocated concurrency capacity is unavailable to other functions.
- Prevents the function from scaling beyond its reserved concurrency limit.

### Without Reserved Concurrency

```text
Regional Concurrency: 1,000
|
|-- Recipe Function:       1,000
|-- Payment Function:          0
|-- Notification Function:     0
```

The Recipe Function consumes all available concurrency, causing other functions to be throttled.

### With Reserved Concurrency

```text
Regional Concurrency: 1,000
|
|-- Recipe Function:         500 (Reserved)
|-- Payment Function:        300 (Reserved)
|-- Notification Function:   100 (Reserved)
|-- Unreserved Pool:         100
```

Each function has its own reserved capacity and cannot consume concurrency reserved for another function.

AWS requires at least 100 concurrency units to remain available in the unreserved pool when configuring reserved concurrency.

### Key Characteristics

- Configured at the function level.
- Protects critical functions from concurrency contention.
- Limits the maximum concurrent executions of a function.
- Helps prevent overwhelming downstream resources such as databases.
- Setting reserved concurrency to zero prevents the function from processing invocations.
- No additional cost for configuring reserved concurrency.

**Important:** Reserved concurrency does not pre-initialize execution environments or eliminate cold starts.

## 5. Protecting Downstream Resources

Lambda can scale rapidly, potentially overwhelming downstream resources such as RDS databases.

```text
Incoming Requests
        |
        v
   AWS Lambda
Reserved Concurrency: 100
        |
        v
   RDS Database
```

By configuring reserved concurrency to 100, the function can have a maximum of 100 concurrent executions.

This helps control the load placed on the database and reduces the risk of exhausting database connections.

The concurrency limit should be determined based on the downstream resource's capacity.

## 6. AWS Exam Cheat Sheet

| Concept | Important Point |
|---|---|
| Default Regional Concurrency | 1,000 per account, per Region |
| Concurrency Quota | Shared across Lambda functions |
| Quota Increase | AWS Service Quotas |
| Execution Environment | One concurrent invocation per environment |
| Synchronous Throttling | HTTP 429 |
| Asynchronous Throttling | Event queued and retried |
| Default Asynchronous Event Age | Up to 6 hours |
| Maximum Throttling Retry Interval | 5 minutes |
| Reserved Concurrency | Dedicated capacity and maximum execution limit |
| Minimum Unreserved Concurrency | 100 |
| Reserved Concurrency Cost | No additional charge |
| Reserved Concurrency Set to Zero | Prevents function execution |
| Protect Downstream Resources | Configure reserved concurrency |
| Eliminate Cold Starts | Reserved concurrency does not provide this capability |

## AWS Documentation

- [Understanding Lambda Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [Configuring Reserved Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html)
- [Handling Errors for Asynchronous Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)
