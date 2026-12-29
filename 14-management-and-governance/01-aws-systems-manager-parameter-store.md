# AWS Systems Manager Parameter Store

## 1. Introduction to AWS Systems Manager

AWS Systems Manager (SSM) is a management service that enables organizations to centrally view, manage, and operate infrastructure resources at scale.

It supports:

- Amazon EC2 instances.
- On-premises servers.
- Virtual machines in other cloud environments, such as Microsoft Azure and Google Cloud.

The Systems Manager unified console provides centralized visibility and management capabilities across AWS accounts and Regions.

### AWS Systems Manager Capabilities

| Capability | Description |
|------------|-------------|
| Run Command | Remotely execute commands across managed nodes. |
| Patch Manager | Automate operating system patch management. |
| Session Manager | Securely access managed nodes without requiring inbound SSH or RDP ports. |
| Inventory | Collect software and configuration information from managed nodes. |
| Automation | Automate common operational and maintenance tasks. |
| Fleet Manager | Centrally view and manage infrastructure nodes. |
| Parameter Store | Centrally store and retrieve configuration data and sensitive information. |

### Managed Node Requirements

For Systems Manager to manage EC2 instances and other supported servers, the following requirements generally apply:

- AWS Systems Manager Agent (SSM Agent) installed and running.
- Appropriate IAM permissions.
- Network connectivity to the required Systems Manager service endpoints.
- Registration with Systems Manager where required.

Many AWS-provided AMIs, including Amazon Linux AMIs, include the SSM Agent by default.

For EC2 instances, an IAM role with the `AmazonSSMManagedInstanceCore` managed policy is a common configuration for enabling Systems Manager capabilities.

**Note:** Parameter Store itself does not require the SSM Agent. Applications can access Parameter Store directly using AWS APIs, SDKs, or the AWS CLI with appropriate permissions.

## 2. What is AWS Systems Manager Parameter Store?

AWS Systems Manager Parameter Store provides centralized and secure storage for application configuration data and sensitive information.

It stores information as key-value pairs, allowing applications, scripts, and automation workflows to dynamically retrieve configuration values at runtime.

### Examples of Data Stored in Parameter Store

- Application configuration settings.
- Environment variables.
- Database connection strings.
- Database usernames and passwords.
- API keys.
- Software license keys.
- Amazon Machine Image (AMI) IDs.
- Feature flags.
- Application version numbers.
- JSON configuration data.
- Lists of configuration values.

Parameter Store helps separate application configuration and sensitive information from application source code.

## 3. Key Features

| Feature | Description |
|---------|-------------|
| Centralized Storage | Store application configuration and sensitive information in a central location. |
| Key-Value Storage | Retrieve parameter values using unique parameter names. |
| Hierarchical Storage | Organize parameters using path-based naming conventions. |
| Encryption | Encrypt sensitive parameter values using AWS KMS. |
| Versioning | Maintain multiple versions of parameter values. |
| Access Control | Control parameter access using IAM policies. |
| AWS Service Integration | Integrates with multiple AWS services and automation tools. |
| Secrets Manager Integration | Supports references to secrets stored in AWS Secrets Manager. |
| Auditing | Monitor Parameter Store API activity using AWS CloudTrail. |
| Parameter Policies | Supports lifecycle-related policies for advanced parameters. |

## 4. Parameter Store Architecture

```mermaid
flowchart TD
    A[Application] -->|Request Parameter| B[AWS Systems Manager Parameter Store]

    B --> C[Application Configuration]
    B --> D[Encrypted Credentials]

    E[AWS KMS] -. Encryption and Decryption .-> D

    B -->|Return Parameter Value| A

    F[IAM Role] -. Access Permissions .-> A

    A -->|Connect Using Retrieved Credentials| G[Database]
    A -->|Use Retrieved Configuration| H[Application Services]
```

### How Parameter Store Works

1. An administrator creates parameters in Parameter Store.
2. Sensitive parameter values are encrypted using the SecureString parameter type.
3. An application is granted appropriate IAM permissions.
4. The application requests the required parameter using its name.
5. Parameter Store retrieves the parameter value.
6. For encrypted parameters, AWS KMS decrypts the value when requested and authorized.
7. The application uses the retrieved value at runtime.

This approach eliminates the need to hardcode credentials and environment-specific configuration values in application source code.

## 5. Parameter Types

Parameter Store supports three parameter types.

| Parameter Type | Description | Example |
|----------------|-------------|---------|
| String | Stores a plain-text value. | Application environment |
| StringList | Stores a comma-separated list of values. | Supported AWS Regions |
| SecureString | Stores an encrypted value using AWS KMS. | Database password |

### String

Used to store non-sensitive configuration values.

Example:

```text
Parameter Name: /ritual-roast/prod/app/environment
Parameter Type: String
Parameter Value: production
```

Other examples include:

- Application versions.
- AMI IDs.
- Database endpoints.
- Logging levels.
- Application port numbers.

### StringList

Used to store multiple comma-separated values within a single parameter.

Example:

```text
Parameter Name: /ritual-roast/prod/app/regions
Parameter Type: StringList
Parameter Value: us-east-1,eu-west-2,ca-central-1
```

StringList values are stored as comma-separated strings rather than structured arrays.

### SecureString

Used to store sensitive information encrypted using AWS KMS.

Example:

```text
Parameter Name: /ritual-roast/prod/database/password
Parameter Type: SecureString
Parameter Value: <database-password>
```

SecureString parameters can use:

- AWS managed KMS key (`alias/aws/ssm`).
- Customer managed KMS keys.

Customer managed keys provide additional control over key permissions and usage.

Sensitive information should not be stored using String or StringList parameter types.

## 6. Hierarchical Parameter Storage

Parameter Store supports hierarchical parameter names, allowing organizations to logically group related configuration values.

Parameters can be organized by:

- Application.
- Environment.
- Application component.
- Configuration category.

### Example – Ritual Roast Application

```text
/ritual-roast/
├── dev/
│   ├── app/
│   │   ├── environment
│   │   └── log-level
│   └── database/
│       ├── endpoint
│       ├── username
│       └── password
└── prod/
    ├── app/
    │   ├── environment
    │   └── log-level
    └── database/
        ├── endpoint
        ├── username
        └── password
```

### Example Parameters

| Parameter Name | Type | Example Value |
|----------------|------|---------------|
| `/ritual-roast/prod/app/environment` | String | production |
| `/ritual-roast/prod/app/log-level` | String | INFO |
| `/ritual-roast/prod/database/endpoint` | String | Database endpoint |
| `/ritual-roast/prod/database/username` | String | appuser |
| `/ritual-roast/prod/database/password` | SecureString | Encrypted password |

Applications can retrieve individual parameters using their full parameter names.

They can also retrieve multiple parameters under a hierarchy using the `GetParametersByPath` API.

Parameter Store supports hierarchies of up to 15 levels.

### Benefits of Hierarchical Storage

- Improved configuration organization.
- Separation of development and production environments.
- Simplified retrieval of related configuration values.
- Improved configuration management.
- Path-based IAM access control.

Carefully configure permissions for hierarchical paths because recursive access to a parent path can expose parameters beneath that path.

## 7. Encryption Using AWS KMS

Parameter Store integrates with AWS Key Management Service (KMS) to encrypt and decrypt SecureString parameters.

```mermaid
flowchart LR
    A[Plaintext Sensitive Value] --> B[Parameter Store]
    C[AWS KMS Key] --> B
    B --> D[Encrypted SecureString Parameter]

    D --> E[Authorized Retrieval]
    C --> E
    E --> F[Decrypted Value]
    F --> G[Application Runtime]
```

### Encryption Workflow

1. A sensitive value is submitted as a SecureString parameter.
2. Parameter Store uses AWS KMS to encrypt the value.
3. The encrypted parameter value is stored.
4. An authorized application requests the parameter with decryption enabled.
5. AWS KMS decrypts the parameter value.
6. The decrypted value is returned to the application over a secure connection.

Applications retrieving encrypted parameters require appropriate Parameter Store permissions and, where applicable, KMS decryption permissions.

Applications must avoid exposing decrypted values in logs, error messages, or source code.

## 8. Parameter Versioning

Parameter Store maintains version history for parameter values.

Whenever an existing parameter value is updated, a new version is created.

### Example

| Version | Parameter Name | Value |
|---------|----------------|-------|
| 1 | `/ritual-roast/prod/app/version` | 1.0.0 |
| 2 | `/ritual-roast/prod/app/version` | 1.1.0 |
| 3 | `/ritual-roast/prod/app/version` | 2.0.0 |

Applications can retrieve:

- The latest parameter version.
- A specific parameter version.
- A parameter version associated with a label.

Parameter Store generally retains up to 100 versions per parameter.

Versioning helps organizations track configuration changes and retrieve previous configuration values when required.

## 9. Parameter Store Tiers

Parameter Store supports two parameter tiers.

| Feature | Standard Tier | Advanced Tier |
|---------|---------------|---------------|
| Maximum Parameter Size | 4 KB | 8 KB |
| Parameters per Account per Region | 10,000 | 100,000 |
| Parameter Policies | Not supported | Supported |
| Cross-Account Parameter Sharing | Not supported | Supported through AWS RAM |
| Encryption | Supported | Supported |
| Versioning | Supported | Supported |
| Parameter Storage Charges | No additional storage charge | Additional charges apply |

### Standard Parameters

Suitable for most application configuration requirements.

Common use cases include:

- Environment variables.
- Application configuration.
- AMI IDs.
- Small configuration values.
- Sensitive values that do not require automatic rotation.

### Advanced Parameters

Suitable for applications requiring:

- Larger parameter values.
- Additional parameter capacity.
- Parameter policies.
- Cross-account parameter sharing.

### Parameter Policies

Advanced parameters support policies such as:

| Policy | Purpose |
|--------|---------|
| Expiration | Deletes a parameter at a specified date and time. |
| ExpirationNotification | Generates a notification before a parameter expires. |
| NoChangeNotification | Generates a notification when a parameter has not been updated for a specified period. |

Parameter policies do not provide native automatic credential rotation.

Parameter Store also supports an Intelligent-Tiering option that selects the appropriate parameter tier based on the request and applicable limits.

## 10. Integration with AWS Services

Parameter Store integrates with multiple AWS services.

| AWS Service | Use Case |
|-------------|----------|
| Amazon EC2 | Retrieve configuration values and application credentials. |
| Amazon ECS | Inject configuration values and secrets into containers. |
| AWS Lambda | Retrieve application configuration and sensitive values at runtime. |
| AWS CloudFormation | Reference supported parameters during infrastructure deployment. |
| AWS CodeBuild | Retrieve configuration values and build environment variables. |
| AWS CodeDeploy | Retrieve configuration values through deployment scripts. |
| Amazon CloudWatch Agent | Store and retrieve agent configuration information. |
| AWS Systems Manager | Reference parameters within commands, automation workflows, and SSM documents. |
| AWS Secrets Manager | Retrieve secrets using supported Parameter Store references. |

The integration mechanism varies depending on the AWS service.

Some services support native parameter references, while others retrieve parameters through application code, scripts, or AWS SDKs.

## 11. Integration with AWS Secrets Manager

Parameter Store allows applications to reference secrets stored in AWS Secrets Manager.

This is useful when an application or AWS service already supports Parameter Store references but requires credentials managed by Secrets Manager.

### Reference Format

```text
/aws/reference/secretsmanager/<secret-name>
```

### Example

```text
/aws/reference/secretsmanager/ritual-roast/prod/database
```

```mermaid
flowchart LR
    A[Application] --> B[Parameter Store Reference]
    B --> C[AWS Secrets Manager]
    C -->|Retrieve Secret| A
    C <-->|Credential Rotation| D[Amazon RDS]
```

In this architecture:

- The application uses a supported Parameter Store reference.
- Parameter Store acts as a pass-through interface.
- The actual secret remains stored in AWS Secrets Manager.
- Secrets Manager manages the secret lifecycle and configured rotation.
- The application retrieves the current secret value.

Parameter Store does not create or maintain a separate copy of the referenced secret.

Appropriate Secrets Manager and KMS permissions are required where applicable.

## 12. Parameter Store vs AWS Secrets Manager

Both services provide secure storage and retrieval capabilities, but they address different requirements.

| Feature | Parameter Store | AWS Secrets Manager |
|---------|-----------------|---------------------|
| Primary Purpose | Application configuration management | Secret and credential lifecycle management |
| Storage Model | Key-value parameters | Secrets |
| Encryption | Optional through SecureString | Encryption at rest using AWS KMS |
| Maximum Value Size | 4 KB standard / 8 KB advanced | 64 KB |
| Automatic Secret Rotation | No native rotation | Supported |
| Native Database Rotation Integration | No | Supported for applicable databases |
| Hierarchical Parameter Storage | Yes | Path-like secret naming supported |
| Parameter Versioning | Yes | Yes |
| IAM Access Control | Yes | Yes |
| CloudTrail Auditing | Yes | Yes |
| Cross-Account Sharing | Advanced parameters through AWS RAM | Supported through resource policies and appropriate permissions |
| Pricing | Standard parameters have no additional storage charge | Charges apply per secret and API usage |
| Typical Use Case | Application settings and configuration values | Database passwords, API keys, and credentials requiring rotation |

Both services integrate with IAM, AWS KMS, and AWS CloudTrail.

The primary distinction is that Secrets Manager provides dedicated secret lifecycle management and native rotation capabilities.

## 13. When to Use Parameter Store

Use Parameter Store when:

- Storing application configuration settings.
- Managing environment-specific configuration values.
- Storing application versions and AMI IDs.
- Managing feature flags.
- Storing logging configuration.
- Storing sensitive values that do not require native automatic rotation.
- Organizing configuration values using hierarchical paths.
- Looking for a simple, lower-cost configuration storage solution.

### Example

```text
/ritual-roast/prod/app/environment = production
/ritual-roast/prod/app/log-level = INFO
/ritual-roast/prod/app/version = 2.0.0
/ritual-roast/prod/app/port = 5000
```

## 14. When to Use AWS Secrets Manager

Use AWS Secrets Manager when:

- Managing database credentials.
- Storing sensitive API keys.
- Managing OAuth tokens.
- Automatically rotating credentials.
- Integrating credential rotation with supported AWS database services.
- Managing secrets throughout their lifecycle.
- Implementing dedicated secret management processes.

Secrets Manager supports rotation integrations for applicable services, including:

- Amazon RDS.
- Amazon Aurora.
- Amazon Redshift.
- Amazon DocumentDB.

Automatic rotation must be configured where required and supported.

For production database credentials requiring automatic rotation, AWS Secrets Manager is generally the preferred service.

## 15. Example – Application Configuration and Secret Management

An application can use both Parameter Store and Secrets Manager as complementary services.

```mermaid
flowchart TD
    A[Web Application] --> B[AWS Systems Manager Parameter Store]
    A --> C[AWS Secrets Manager]

    B --> D[Environment Configuration]
    B --> E[Logging Configuration]
    B --> F[Database Endpoint]
    B --> G[Application Version]

    C --> H[Database Credentials]
    C --> I[API Keys]

    J[AWS KMS] -. Encryption .-> B
    J -. Encryption .-> C

    C <-->|Configured Credential Rotation| K[Amazon RDS]
    A -->|Database Connection| K
```

### Configuration Design

| Configuration | Recommended Service |
|---------------|---------------------|
| Application environment | Parameter Store |
| Application version | Parameter Store |
| Logging level | Parameter Store |
| Database endpoint | Parameter Store |
| Application port | Parameter Store |
| Feature flags | Parameter Store |
| Database credentials requiring rotation | Secrets Manager |
| Sensitive third-party API credentials | Secrets Manager |
| CloudWatch Agent configuration | Parameter Store |

This architecture separates application configuration management from dedicated secret lifecycle management.

## 16. Common Parameter Store API Operations

| API Operation | Purpose |
|---------------|---------|
| PutParameter | Create or update a parameter. |
| GetParameter | Retrieve an individual parameter. |
| GetParameters | Retrieve multiple parameters by name. |
| GetParametersByPath | Retrieve parameters within a hierarchy. |
| GetParameterHistory | Retrieve parameter version history. |
| DescribeParameters | Retrieve parameter metadata. |
| LabelParameterVersion | Associate a label with a parameter version. |
| DeleteParameter | Delete an individual parameter. |
| DeleteParameters | Delete multiple parameters. |

These operations can be performed using the AWS Management Console, AWS CLI, AWS SDKs, and supported infrastructure automation tools.

## 17. Pricing Considerations

Standard parameters do not incur additional parameter storage charges.

However, charges may apply for:

- Advanced parameter storage.
- Advanced parameter API interactions.
- Higher-throughput API interactions.
- Applicable AWS KMS usage.
- Other integrated AWS services.

AWS Secrets Manager has separate secret storage and API usage charges.

Select the appropriate parameter tier based on application requirements rather than enabling advanced parameters unnecessarily.

## Key Points for the AWS Certification Exam

- AWS Systems Manager provides centralized infrastructure management capabilities.
- Parameter Store is a capability of AWS Systems Manager.
- Parameter Store stores application configuration and sensitive information as key-value pairs.
- Parameter Store supports String, StringList, and SecureString parameter types.
- SecureString uses AWS KMS for encryption.
- Parameter Store supports hierarchical parameter names and versioning.
- Standard parameters support values up to 4 KB.
- Advanced parameters support values up to 8 KB.
- AWS Secrets Manager supports secret values up to 64 KB.
- Advanced parameters support parameter policies.
- Parameter Store does not provide native automatic credential rotation.
- Secrets Manager supports automatic credential rotation for supported configurations.
- Parameter Store can reference secrets stored in Secrets Manager.
- Parameter Store does not require the SSM Agent for API-based parameter retrieval.
- Both Parameter Store and Secrets Manager support IAM access control and CloudTrail auditing.
- Use Parameter Store for application configuration.
- Use Secrets Manager for credentials requiring dedicated secret lifecycle management and automatic rotation.

## Best Practices

- Never hardcode sensitive credentials in application source code.
- Use SecureString for sensitive Parameter Store values.
- Use Secrets Manager for credentials requiring automatic rotation.
- Organize parameters using consistent hierarchical naming conventions.
- Separate development, testing, and production parameters.
- Apply least-privilege IAM permissions.
- Use customer managed KMS keys when additional encryption access control is required.
- Retrieve sensitive values securely at runtime.
- Avoid logging decrypted parameter values.
- Cache parameter values appropriately to reduce unnecessary API calls.
- Monitor parameter access using AWS CloudTrail.
- Use standard parameters unless advanced capabilities are required.
- Monitor Parameter Store, Secrets Manager, and KMS usage costs.

## References

- [AWS Systems Manager](https://aws.amazon.com/systems-manager/)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Parameter Store Parameter Types](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-a-parameter.html)
- [Parameter Store Hierarchies](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-hierarchies.html)
- [Parameter Store Tiers](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-advanced-parameters.html)
- [Parameter Store Policies](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-policies.html)
- [Referencing Secrets Manager Secrets from Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/integration-ps-secretsmanager.html)
- [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/)
- [AWS Systems Manager Pricing](https://aws.amazon.com/systems-manager/pricing/)
- [AWS Secrets Manager Pricing](https://aws.amazon.com/secrets-manager/pricing/)
