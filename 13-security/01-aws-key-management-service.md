# AWS Key Management Service (KMS)

## What is AWS KMS?

AWS Key Management Service (KMS) is a managed service that allows users to create, manage, and control cryptographic keys used to protect data.

AWS KMS integrates with several AWS services, including Amazon S3, Amazon EBS, Amazon RDS, AWS Lambda, and AWS Secrets Manager.

### Key Features

- Centralized cryptographic key management.
- Data encryption and decryption.
- Symmetric and asymmetric encryption.
- Digital signing and signature verification.
- Envelope encryption.
- Automatic and manual key rotation.
- Access control through key policies, IAM policies, and grants.
- Cross-account key access.
- Auditing key usage through AWS CloudTrail.

## 1. Symmetric and Asymmetric Keys

AWS KMS supports symmetric and asymmetric cryptographic keys.

### Symmetric Keys

Symmetric encryption uses the same cryptographic key to encrypt and decrypt data.

```mermaid
flowchart LR
    A[Plaintext] --> B[Encryption]
    K[Symmetric Key] --> B
    B --> C[Ciphertext]
    C --> D[Decryption]
    K --> D
    D --> E[Plaintext]
```

For example, a CTO needs to share a confidential business document with the CEO.

1. The CTO encrypts the document using a symmetric key.
2. The encrypted document is shared with the CEO.
3. The CEO uses the same key to decrypt the document.
4. Both users must have the appropriate KMS permissions for their respective operations.

The underlying symmetric KMS key material does not leave AWS KMS in plaintext.

### Characteristics

- Uses the same key for encryption and decryption.
- Default symmetric encryption algorithm is AES-256-GCM.
- Fast and efficient for data encryption.
- Commonly used with AWS service integrations.
- Supports envelope encryption for large volumes of data.

### Common Use Cases

- Amazon S3 object encryption.
- Amazon EBS volume encryption.
- Amazon RDS database encryption.
- Application data encryption.
- Secrets and sensitive configuration protection.

### Asymmetric Keys

Asymmetric encryption uses a mathematically related pair of cryptographic keys:

| Key | Purpose |
|-----|---------|
| Public Key | Can be distributed to other users or applications. |
| Private Key | Remains protected within AWS KMS. |

For confidential data sharing, the public key is used to encrypt data, and the corresponding private key is used to decrypt it.

```mermaid
flowchart LR
    A[Plaintext] --> B[Encrypt]
    K1[Public Key] --> B
    B --> C[Ciphertext]
    C --> D[Decrypt]
    K2[Private Key] --> D
    D --> E[Plaintext]
```

An external application can download the public key and encrypt data outside AWS. Only an authorized principal using the corresponding private key through KMS can decrypt that data.

### Digital Signatures

Asymmetric signing keys can also be used to verify data authenticity and integrity.

```mermaid
flowchart LR
    A[Original Message] --> B[Sign]
    K1[Private Key] --> B
    B --> C[Digital Signature]
    C --> D[Verify Signature]
    A --> D
    K2[Public Key] --> D
    D --> E[Verification Result]
```

- The private key is used to generate a digital signature.
- The public key is used to verify the signature.
- Digital signatures provide authenticity and integrity, not confidentiality.

The supported cryptographic operations depend on the key specification and configured key usage.

### Symmetric vs Asymmetric Keys

| Feature | Symmetric | Asymmetric |
|---------|-----------|------------|
| Number of Keys | One | Public and private key pair |
| Encryption | Same key | Public key |
| Decryption | Same key | Private key |
| Performance | Generally faster | Generally slower |
| Key Distribution | KMS key material remains protected | Public key can be distributed |
| AWS Service Encryption | Commonly supported | Generally not supported |
| Digital Signatures | Not supported by symmetric encryption keys | Supported by signing keys |
| Automatic Rotation | Supported for eligible keys | Not supported |
| Typical Use Case | Data encryption | External encryption and digital signatures |

## 2. KMS Encryption Size Limitation

AWS KMS can directly encrypt up to 4,096 bytes (4 KiB) of plaintext using a symmetric encryption KMS key through the `Encrypt` API.

Asymmetric encryption has smaller limits that depend on the key specification and encryption algorithm.

For larger files and datasets, AWS uses data encryption keys and a mechanism called **envelope encryption**.

## 3. Data Encryption Keys (DEKs)

A Data Encryption Key (DEK), also called a data key, is a cryptographic key used to encrypt and decrypt application data.

AWS KMS generates data keys through the `GenerateDataKey` API.

The API returns two versions of the data key:

| Data Key | Purpose |
|----------|---------|
| Plaintext Data Key | Encrypts or decrypts the actual application data. |
| Encrypted Data Key | Encrypted copy of the data key, protected by a KMS key. |

The plaintext data key is used temporarily and should be discarded after the cryptographic operation is complete.

The encrypted data key can be stored alongside the encrypted application data.

Unlike direct KMS encryption, data keys can be used locally to encrypt large volumes of data.

## 4. Envelope Encryption

Envelope encryption is a mechanism in which application data is encrypted using a data key, and the data key itself is encrypted using a KMS key.

This provides an efficient and scalable approach to protecting large amounts of data.

### Encryption Workflow – Amazon S3 with SSE-KMS

```mermaid
flowchart TD
    A[User Uploads Plaintext File] --> B[Amazon S3]
    B -->|GenerateDataKey| C[AWS KMS]
    C --> D[Plaintext Data Key]
    C --> E[Encrypted Data Key]
    D --> F[Encrypt File]
    F --> G[Encrypted File]
    G --> H[S3 Storage]
    E --> H
    D --> I[Discard Plaintext Data Key]
```

1. A user uploads a plaintext file to Amazon S3.
2. Amazon S3 requests a data key from AWS KMS.
3. AWS KMS returns a plaintext data key and an encrypted copy of the data key.
4. Amazon S3 uses the plaintext data key to encrypt the file.
5. The encrypted file and encrypted data key are stored in Amazon S3.
6. The plaintext data key is discarded.

### Decryption Workflow

```mermaid
flowchart TD
    A[User Requests S3 Object] --> B[Amazon S3]
    B --> C[Retrieve Encrypted Object]
    B --> D[Retrieve Encrypted Data Key]
    D -->|Decrypt| E[AWS KMS]
    E --> F[Plaintext Data Key]
    F --> G[Decrypt Object]
    C --> G
    G --> H[Return Plaintext to User]
    F --> I[Discard Plaintext Data Key]
```

1. An authorized user requests the encrypted S3 object.
2. Amazon S3 retrieves the encrypted object and encrypted data key.
3. Amazon S3 sends the encrypted data key to AWS KMS for decryption.
4. AWS KMS returns the plaintext data key.
5. Amazon S3 decrypts the object using the plaintext data key.
6. The plaintext data is returned to the user.
7. The plaintext data key is discarded.

This illustrates the standard SSE-KMS workflow. S3 Bucket Keys can optimize the process and reduce the number of requests made to AWS KMS.

### Required Permissions

Users accessing SSE-KMS encrypted objects require appropriate permissions for both Amazon S3 and AWS KMS.

| Operation | S3 Permission | KMS Permission |
|-----------|---------------|----------------|
| Upload Object | s3:PutObject | kms:GenerateDataKey |
| Download Object | s3:GetObject | kms:Decrypt |
| Multipart Upload | s3:PutObject | kms:GenerateDataKey and kms:Decrypt |

### Benefits of Envelope Encryption

- Supports encryption of large files and datasets.
- Reduces the need to send application data directly to KMS.
- Protects data keys using centrally managed KMS keys.
- Improves encryption performance and scalability.
- Separates data encryption from key management.

## 5. KMS Key Ownership and Management Types

AWS provides three key ownership and management models.

### AWS Owned Keys

AWS owned keys are created, owned, and managed entirely by AWS.

- Not visible in the customer's AWS account.
- Customers cannot manage key policies or lifecycle.
- Rotation is managed by AWS.
- May be used by AWS services across multiple accounts.
- No direct KMS charges for customers.

### AWS Managed Keys

AWS managed keys are created and managed by AWS services on behalf of customers.

Examples:

| AWS Managed Key Alias | Service |
|-----------------------|---------|
| aws/s3 | Amazon S3 |
| aws/ebs | Amazon EBS |
| aws/rds | Amazon RDS |
| aws/lambda | AWS Lambda |
| aws/secretsmanager | AWS Secrets Manager |

Characteristics:

- Visible in the AWS Management Console.
- Key metadata and policies can be viewed.
- Customers cannot modify key policies or manage the key lifecycle.
- Automatically rotated approximately every 365 days.
- Cannot be shared directly with other AWS accounts.
- No monthly key storage charge.
- Applicable KMS API request charges may apply.

### Customer Managed Keys

Customer managed keys are KMS keys created and managed by customers.

Customers can control:

- Key policies.
- IAM permissions and grants.
- Key aliases.
- Key rotation.
- Key enablement and disablement.
- Scheduled key deletion.
- Cross-account access.

Customer managed keys are particularly useful when organizations have specific security, compliance, regulatory, or auditing requirements.

Monthly key storage charges and applicable API request charges apply.

The older term **Customer Master Key (CMK)** has been replaced by **KMS key** in AWS terminology.

### Key Management Comparison

| Feature | AWS Owned | AWS Managed | Customer Managed |
|---------|-----------|-------------|------------------|
| Created By | AWS | AWS Service | Customer |
| Visible in Account | No | Yes | Yes |
| View Key Metadata | No | Yes | Yes |
| Modify Key Policy | No | No | Yes |
| Manage Key Lifecycle | No | No | Yes |
| Rotation Control | AWS controlled | Every 365 days | Customer controlled for eligible keys |
| Customer-Controlled Cross-Account Access | No | No | Yes |
| Monthly Key Charge | No | No | Yes |
| KMS API Usage Charges | No | Applicable | Applicable |

## 6. KMS Key Rotation

Key rotation replaces the cryptographic key material used for future encryption operations.

Rotation is an important security practice that helps organizations meet security and compliance requirements.

### Automatic Key Rotation

Automatic rotation is supported for eligible symmetric encryption customer managed keys.

- Can be enabled or disabled by the customer.
- Default rotation period is 365 days when enabled.
- Supports configurable rotation periods between 90 and 2,560 days.
- Retains the same key ID, ARN, and aliases.
- Retains previous key material to decrypt existing ciphertext.
- Uses new key material for subsequent encryption operations.

Automatic rotation does not re-encrypt existing data or rotate previously generated data keys.

AWS managed keys are automatically rotated approximately every 365 days.

### On-Demand Key Rotation

AWS KMS also supports on-demand rotation for eligible symmetric encryption keys.

This allows customers to initiate key material rotation without waiting for the next scheduled rotation.

The key ID and ARN remain unchanged.

### Manual Key Rotation

Manual rotation involves creating a new KMS key and updating applications or AWS service configurations to use the new key.

It is commonly required for key types that do not support automatic rotation, including asymmetric keys and HMAC keys.

```mermaid
flowchart LR
    A[Application] --> B[KMS Alias]
    B -->|Before Rotation| C[Original KMS Key]
    B -->|After Rotation| D[New KMS Key]
```

### Manual Rotation Process

1. Create a new KMS key.
2. Configure the required key policies and permissions.
3. Update the application configuration or key alias.
4. Use the new key for future cryptographic operations.
5. Retain the original key as long as it is required to decrypt existing data or verify existing signatures.
6. Retire the original key only after confirming that it is no longer required.

### Automatic vs Manual Rotation

| Feature | Automatic Rotation | Manual Rotation |
|---------|-------------------|-----------------|
| New Key Material | Yes | Yes |
| New KMS Key | No | Yes |
| Key ID Changes | No | Yes |
| ARN Changes | No | Yes |
| Application Changes | Generally not required | May be required |
| Existing Data Decryption | Previous key material retained automatically | Original key must remain available |
| Asymmetric Key Support | No | Yes |

## 7. KMS Key Aliases

A KMS alias provides a user-friendly name for a KMS key.

Instead of hardcoding a key ID in an application, an alias can be used for supported KMS operations.

### Example

```text
alias/production-encryption-key
alias/application-data-key
alias/database-encryption-key
```

### Create an Alias Using AWS CLI

```bash
aws kms create-alias \
  --alias-name alias/application-data-key \
  --target-key-id <KMS-KEY-ID>
```

### Update an Alias During Manual Rotation

```bash
aws kms update-alias \
  --alias-name alias/application-data-key \
  --target-key-id <NEW-KMS-KEY-ID>
```

Aliases simplify key management and reduce application configuration changes during manual rotation.

However, changing an alias does not automatically re-encrypt existing data or migrate existing AWS resources to the new key.

## 8. KMS Key Policies

A key policy is a resource-based policy that controls access to a KMS key.

Every KMS key has exactly one key policy.

KMS key policies define which principals can perform administrative and cryptographic operations.

### Default Key Policy

When a customer managed key is created programmatically without a custom key policy, AWS KMS applies a default key policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    }
  ]
}
```

This policy grants permissions to the AWS account principal and enables the account to delegate KMS permissions through IAM policies.

It does not automatically grant every IAM user or role unrestricted access to the key.

The AWS Management Console may generate additional policy statements for selected key administrators and key users.

### Custom Key Policy

Custom key policies allow customers to define specific users, roles, and AWS accounts that can access a KMS key.

### Example – Allow an Application Role to Use a KMS Key

The following statement can be added to an existing key policy.

```json
{
  "Sid": "AllowApplicationRoleToUseKey",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::111122223333:role/ApplicationRole"
  },
  "Action": [
    "kms:Encrypt",
    "kms:Decrypt",
    "kms:GenerateDataKey",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

In this example, the application role can perform encryption and decryption operations but cannot modify or delete the key.

### Key Administrators vs Key Users

| Role | Responsibility |
|------|----------------|
| Key Administrator | Manages key policies, aliases, rotation, and lifecycle. |
| Key User | Performs permitted cryptographic operations. |

Separating administrative and cryptographic permissions supports the principle of least privilege and separation of duties.

## 9. Cross-Account KMS Access

Customer managed keys can be shared with authorized principals in other AWS accounts.

For example:

- Account A owns a customer managed KMS key.
- Account B contains an application that needs to decrypt data protected by that key.

```mermaid
flowchart LR
    subgraph AccountA[Account A - Key Owner]
        K[KMS Key]
        P[Key Policy]
        P --> K
    end

    subgraph AccountB[Account B - Key Consumer]
        R[Application IAM Role]
        I[IAM Policy]
        I --> R
    end

    R -->|Authorized KMS Request| K
```

Cross-account access requires permissions in both accounts.

| Account | Required Configuration |
|---------|------------------------|
| Key Owner Account | Key policy allowing the external account or principal to use the key. |
| Consumer Account | IAM policy allowing the principal to perform the required KMS operations. |

AWS managed keys cannot be directly shared with other AWS accounts. Customer managed keys should be used when cross-account encryption access is required.

## 10. Common KMS API Operations

| API Operation | Purpose |
|---------------|---------|
| CreateKey | Creates a KMS key. |
| Encrypt | Encrypts supported small plaintext payloads. |
| Decrypt | Decrypts ciphertext. |
| GenerateDataKey | Returns a plaintext data key and its encrypted copy. |
| GenerateDataKeyWithoutPlaintext | Returns an encrypted data key without exposing its plaintext version. |
| ReEncrypt | Re-encrypts ciphertext using KMS without exposing plaintext to the caller. |
| DescribeKey | Retrieves key metadata. |
| GetPublicKey | Retrieves the public key of an asymmetric KMS key. |
| Sign | Generates a digital signature. |
| Verify | Verifies a digital signature. |
| EnableKeyRotation | Enables automatic rotation for an eligible key. |
| RotateKeyOnDemand | Initiates on-demand rotation for an eligible key. |
| ScheduleKeyDeletion | Schedules a customer managed key for deletion. |

## Key Points for the AWS Certification Exam

- Symmetric encryption uses the same key for encryption and decryption.
- Asymmetric encryption uses a public key for encryption and a private key for decryption.
- Digital signatures use a private key for signing and a public key for verification.
- Direct symmetric KMS encryption supports a maximum plaintext size of 4 KiB.
- Envelope encryption is used to protect large volumes of data.
- Data keys encrypt application data, while KMS keys protect data keys.
- Plaintext data keys should not be stored permanently.
- AWS owned keys are not visible or manageable by customers.
- AWS managed keys are automatically rotated approximately every 365 days.
- Customer managed keys provide control over key policies, rotation, and lifecycle.
- Automatic rotation does not change the KMS key ID or ARN.
- Asymmetric keys do not support automatic rotation.
- Aliases simplify manual key rotation.
- Cross-account KMS access requires permissions in both the key owner and consumer accounts.
- Rotating a KMS key does not automatically re-encrypt existing data.
- Deleting a KMS key can make data encrypted with that key permanently inaccessible.

## Best Practices

- Use customer managed keys when granular access control is required.
- Use envelope encryption for large datasets.
- Apply least-privilege permissions to key policies and IAM policies.
- Separate key administration from cryptographic usage.
- Enable automatic rotation for eligible keys according to organizational requirements.
- Use aliases instead of hardcoded key IDs where supported.
- Monitor KMS API activity using AWS CloudTrail.
- Never store plaintext data keys permanently.
- Review cross-account permissions regularly.
- Verify all resource dependencies before scheduling key deletion.

## References

- [AWS Key Management Service](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS KMS Concepts](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)
- [Symmetric and Asymmetric KMS Keys](https://docs.aws.amazon.com/kms/latest/developerguide/symmetric-asymmetric.html)
- [Rotating AWS KMS Keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [AWS KMS Aliases](https://docs.aws.amazon.com/kms/latest/developerguide/kms-alias.html)
- [AWS KMS Key Policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Cross-Account KMS Key Access](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html)
- [Amazon S3 SSE-KMS Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
- [AWS KMS API Reference](https://docs.aws.amazon.com/kms/latest/APIReference/Welcome.html)
- [AWS KMS Pricing](https://aws.amazon.com/kms/pricing/)
