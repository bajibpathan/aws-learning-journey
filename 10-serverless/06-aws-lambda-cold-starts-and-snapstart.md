# AWS Lambda – Cold Starts, Provisioned Concurrency and SnapStart

## 1. Lambda Cold Starts

A cold start occurs when Lambda creates and initializes a new execution environment to process an invocation.

During the initialization phase, Lambda:

- Downloads the function code.
- Initializes the execution environment and runtime.
- Executes initialization code outside the function handler.
- Invokes the function handler.

```text
Incoming Request
       |
       v
Initialize Execution Environment
       |
       v
Execute Initialization Code
       |
       v
Execute Function Handler
       |
       v
Return Response
```

The time required to initialize the execution environment introduces additional latency known as **cold start latency**.

Cold starts can affect the user experience, particularly in latency-sensitive applications.

## 2. Lambda Warm Starts

After an invocation completes, Lambda freezes and retains the execution environment for potential reuse.

If another request arrives and an existing environment is available, Lambda can reuse it without repeating the initialization phase.

```text
Incoming Request
       |
       v
Reuse Existing Execution Environment
       |
       v
Execute Function Handler
       |
       v
Return Response
```

### Cold Start vs. Warm Start

| Feature | Cold Start | Warm Start |
|---|---|---|
| Execution Environment | Newly initialized | Reused |
| Initialization Phase | Required | Generally skipped |
| Startup Latency | Higher | Lower |
| Execution Environment Availability | Created on demand | Not guaranteed |

AWS provides two mechanisms to reduce cold start latency:

- Provisioned Concurrency
- Lambda SnapStart

## 3. Provisioned Concurrency

Provisioned Concurrency pre-initializes a specified number of execution environments so they are ready to process incoming requests.

For example, if an application requires 50 execution environments to be immediately available, configure Provisioned Concurrency to 50.

### Architecture

```text
Pre-initialized Execution Environments

Environment 1 [READY] ---> Request 1
Environment 2 [READY] ---> Request 2
Environment 3 [READY] ---> Request 3
```

### Key Characteristics

- Initializes execution environments before requests arrive.
- Significantly reduces cold start latency.
- Provides more predictable response times.
- Suitable for latency-sensitive applications.
- Incurs additional charges for provisioned capacity.
- Requests exceeding provisioned capacity may experience cold starts if on-demand concurrency is available.

### Reserved vs. Provisioned Concurrency

| Feature | Reserved Concurrency | Provisioned Concurrency |
|---|---|---|
| Primary Purpose | Reserve and limit concurrency | Reduce startup latency |
| Pre-initializes Environments | No | Yes |
| Reduces Cold Starts | No | Yes |
| Additional Cost | No | Yes |
| Typical Use Case | Protect downstream resources | Latency-sensitive applications |

**AWS Exam Point:** Reserved Concurrency controls concurrency capacity, whereas Provisioned Concurrency pre-initializes execution environments.

## 4. AWS Lambda SnapStart

Lambda SnapStart improves startup performance by restoring execution environments from a cached snapshot instead of initializing them from scratch.

It can provide sub-second startup performance for supported runtimes.

### How SnapStart Works

When a new function version is published with SnapStart enabled:

1. Lambda initializes the execution environment.
2. Lambda takes a snapshot of the initialized memory and disk state.
3. Lambda encrypts and caches the snapshot.
4. When a new execution environment is required, Lambda restores it from the cached snapshot.
5. The function handler executes.

### Architecture

```text
Function Version Published
          |
          v
Initialize Execution Environment
          |
          v
Capture Memory and Disk Snapshot
          |
          v
     Cached Snapshot
          |
          | Incoming Invocation
          v
Restore Execution Environment
          |
          v
Execute Function Handler
```

Lambda maintains the cached snapshots with applicable runtime and security updates.

### Key Characteristics

- Reduces initialization latency.
- Restores initialized execution environments from snapshots.
- Does not require continuously provisioned execution environments.
- Available for supported runtimes.
- Applies to published function versions.
- Cannot be combined with Provisioned Concurrency on the same function version.

## 5. Provisioned Concurrency vs. SnapStart

| Feature | Provisioned Concurrency | SnapStart |
|---|---|---|
| Mechanism | Pre-initializes environments | Restores cached snapshots |
| Startup Latency | Very low | Significantly reduced |
| Pre-provisioned Capacity | Required | Not required |
| Runtime Support | Broad runtime support | Supported runtimes only |
| Pricing | Additional provisioned capacity charges | Runtime-dependent pricing |
| Typical Use Case | Predictable, latency-sensitive workloads | Functions with expensive initialization |

## 6. AWS Exam Cheat Sheet

| Scenario | Solution |
|---|---|
| New execution environment introduces latency | Cold Start |
| Existing execution environment is reused | Warm Start |
| Pre-initialize execution environments | Provisioned Concurrency |
| Restore initialized memory and disk state | Lambda SnapStart |
| Reduce startup latency without provisioning capacity | Lambda SnapStart |
| Provide predictable startup performance | Provisioned Concurrency |
| Limit concurrent executions | Reserved Concurrency |
| Protect downstream database capacity | Reserved Concurrency |

## AWS Documentation

- [Lambda Execution Environment Lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
- [Configuring Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)
- [AWS Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)
