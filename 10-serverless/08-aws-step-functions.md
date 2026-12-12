# AWS Step Functions

AWS Step Functions is a fully managed serverless orchestration service that coordinates multiple AWS services into workflows.

It enables developers to:

- Build distributed applications.
- Orchestrate Lambda functions and microservices.
- Automate business processes.
- Create data processing and machine learning pipelines.

## 1. Why AWS Step Functions?

Although Lambda functions can directly invoke other Lambda functions (daisy chaining), this approach introduces several challenges.

| Challenge | Description |
|---|---|
| Tight Coupling | Each function needs to know which function to invoke next |
| State Management | Workflow progress must be managed separately |
| Execution Timeout | Individual Lambda functions have a maximum execution duration of 15 minutes |
| Error Handling | Retry and failure-handling logic must be implemented manually |
| Troubleshooting | Difficult to track failures across multiple functions |
| Maintainability | Modifying workflows becomes increasingly complex |

Step Functions addresses these challenges by separating workflow orchestration from application logic.

Each Lambda function focuses on performing a specific task, while Step Functions manages the overall workflow.

## 2. State Machines

A state machine is a workflow consisting of multiple steps called **states**.

State machines are defined using **Amazon States Language (ASL)**, a JSON-based structured language.

Step Functions manages:

- State transitions.
- Workflow execution.
- Passing data between states.
- Conditional decisions.
- Error handling and retries.
- Execution progress.

### Example: Ritual Roast Order Processing

```text
                Start
                  |
                  v
           Validate Order
                  |
                  v
           Process Payment
                  |
                  v
           Payment Successful?
              /          \
            Yes           No
             |             |
             v             v
       Process Order   Handle Failed Payment
             |             |
             v             v
          Parallel    Offer Alternative Payment
         /    |    \
        v     v     v
    Dispatch  Update  Send
     Order     DB     Email
         \    |    /
              v
           Success
```

Step Functions determines which task to execute next based on the workflow definition and the outcome of previous states.

## 3. State Types

Step Functions supports different state types for performing tasks and controlling workflow execution.

| State Type | Description | Example |
|---|---|---|
| Task | Performs a unit of work using an integrated service | Invoke Lambda |
| Choice | Determines the next state based on conditions | Payment success or failure |
| Wait | Delays execution for a specified duration or until a timestamp | Wait before retrying |
| Parallel | Executes multiple workflow branches concurrently | Update database and send email |
| Map | Processes individual items in a collection | Process multiple orders |
| Pass | Passes input to the next state, optionally transforming it | Prepare workflow data |
| Succeed | Terminates the workflow successfully | Order completed |
| Fail | Terminates the workflow with an error | Order processing failed |

### Parallel vs. Map State

| Parallel State | Map State |
|---|---|
| Executes multiple predefined branches concurrently | Executes a workflow for each item in a collection |
| Branches can perform different operations | Applies the same processing logic to multiple items |
| Example: Send email and update database | Example: Process 100 uploaded images |

## 4. Human Approval Workflows

Step Functions can pause workflow execution until an external process or human completes an approval.

This can be implemented using the **callback pattern with a task token** in Standard Workflows.

```text
Submit Application
        |
        v
Request Human Approval
        |
        v
Wait for Callback
        |
        v
Approval Decision
     /       \
Approved    Rejected
    |           |
    v           v
Continue     End Workflow
```

Common use cases include:

- Financial transaction approvals.
- Customer identity verification.
- Account registration approvals.
- Manual deployment approvals.

## 5. Step Functions Workflow Types

AWS Step Functions provides two workflow types: Standard and Express.

| Feature | Standard Workflow | Express Workflow |
|---|---|---|
| Maximum Duration | 1 year | 5 minutes |
| Execution Model | Exactly-once | At-least-once (asynchronous), at-most-once (synchronous) |
| Execution History | Available for 90 days after completion | CloudWatch Logs when configured |
| Workload | Long-running, auditable processes | High-volume, short-duration processing |
| Human Approval Callbacks | Supported | Not supported |
| Pricing | Based on state transitions | Based on executions, duration, and memory |
| Typical Use Cases | Order processing, payment workflows, approvals | IoT, data ingestion, event processing |

### Standard Workflows

Designed for durable, long-running, and auditable business processes.

Suitable for:

- Financial transactions.
- Order processing.
- Human approval workflows.
- Long-running data processing pipelines.

### Express Workflows

Designed for high-volume, short-duration event processing workloads.

Suitable for:

- IoT data processing.
- Streaming data transformation.
- High-volume event processing.
- Data ingestion pipelines.

**Important:** Asynchronous Express Workflows can execute more than once. Tasks should be designed to be idempotent to prevent duplicate business operations.

Standard Workflows can also repeat tasks when explicit retries are configured.

## 6. Error Handling

Step Functions provides built-in mechanisms to manage workflow failures.

| Mechanism | Purpose |
|---|---|
| Retry | Automatically retries a failed state based on configured conditions |
| Catch | Redirects execution to an alternative state when an error occurs |
| Fail | Terminates the workflow with an error |

For example, a temporary payment service failure can trigger a retry, while a permanent failure can redirect execution to an alternative payment workflow.

## 7. AWS Exam Cheat Sheet

| Requirement | Solution |
|---|---|
| Orchestrate multiple Lambda functions | AWS Step Functions |
| Define a state machine | Amazon States Language (ASL) |
| Execute an AWS service operation | Task State |
| Implement conditional branching | Choice State |
| Delay workflow execution | Wait State |
| Execute different tasks concurrently | Parallel State |
| Process each item in a collection | Map State |
| Automatically retry failed tasks | Retry |
| Handle failures using an alternative path | Catch |
| Wait for human approval | Standard Workflow with task token |
| Long-running workflow up to one year | Standard Workflow |
| High-volume processing up to five minutes | Express Workflow |
| Maintain execution history for 90 days | Standard Workflow |
| Prevent duplicate business operations | Idempotent tasks |

## AWS Documentation

- [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [Amazon States Language](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-amazon-states-language.html)
- [Standard vs. Express Workflows](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)
- [Error Handling in Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html)
