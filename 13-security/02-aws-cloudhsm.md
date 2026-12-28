# AWS CloudHSM

## What is AWS CloudHSM?

AWS CloudHSM (Cloud Hardware Security Module) is a managed AWS service that enables customers to generate, store, manage, and use cryptographic keys within dedicated hardware security modules (HSMs).

Unlike AWS KMS, which uses shared hardware security infrastructure with logical isolation, AWS CloudHSM provides single-tenant hardware security modules dedicated to an individual customer.

CloudHSM is particularly useful for organizations that require greater control over cryptographic operations, key management, and regulatory compliance.

## 1. What is a Hardware Security Module?

A Hardware Security Module (HSM) is a specialized, tamper-resistant hardware device designed to protect cryptographic keys and perform cryptographic operations.

Common HSM operations include:

- Cryptographic key generation.
- Secure key storage.
- Encryption and decryption.
- Digital signing and signature verification.
- Cryptographic key management.
- Cryptographic random number generation.

HSMs protect sensitive key material from unauthorized access and perform cryptographic operations within a secure hardware environment.

## 2. Key Features of AWS CloudHSM

| Feature | Description |
|---------|-------------|
| Dedicated Hardware | Single-tenant hardware security modules dedicated to the customer. |
| Key Ownership | Customers control their cryptographic keys and HSM users. |
| Security and Compliance | Supports stringent security and regulatory requirements. |
| FIPS Validation | Supports FIPS 140 Level 3 validated hardware, depending on the HSM type. |
| Private Connectivity | Applications communicate with HSMs through private network interfaces. |
| Cryptographic Operations | Supports encryption, decryption, digital signing, and other cryptographic operations. |
| Automated Backups | AWS CloudHSM automatically creates encrypted backups. |
| High Availability | Supports multiple HSMs distributed across Availability Zones. |
| Standard Interfaces | Supports industry-standard cryptographic interfaces such as PKCS #11, JCE, and Microsoft CNG. |
| Customer-Controlled Scaling | Customers determine the number of HSMs provisioned in a cluster. |

## 3. AWS CloudHSM Architecture

AWS CloudHSM integrates with a customer's VPC through Elastic Network Interfaces (ENIs).

Applications communicate with the HSM cluster using private IP addresses and the CloudHSM client software or SDK.

```mermaid
flowchart TD
    subgraph VPC["Customer VPC"]
        APP[Application Server]
        SDK[CloudHSM Client SDK]

        subgraph AZ1["Availability Zone 1"]
            ENI1[Elastic Network Interface]
        end

        subgraph AZ2["Availability Zone 2"]
            ENI2[Elastic Network Interface]
        end

        APP --> SDK
        SDK --> ENI1
        SDK --> ENI2
    end

    subgraph Cluster["AWS CloudHSM Cluster"]
        HSM1[Dedicated HSM 1]
        HSM2[Dedicated HSM 2]
        HSM1 <-->|Key Synchronization| HSM2
    end

    ENI1 --> HSM1
    ENI2 --> HSM2
```

### How It Works

1. Create an AWS CloudHSM cluster.
2. Provision HSM instances across the required Availability Zones.
3. CloudHSM creates network interfaces within the selected customer subnets.
4. Initialize and activate the HSM cluster.
5. Configure HSM users and cryptographic permissions.
6. Configure the application with the CloudHSM client SDK.
7. Generate and manage cryptographic keys within the HSM cluster.
8. Perform cryptographic operations through the supported interfaces.

The HSMs are privately accessible through the customer's VPC and are not directly exposed to the public internet.

## 4. Shared Responsibility Model

AWS CloudHSM is a managed service, but customers have greater operational and security responsibilities compared to AWS KMS.

| AWS Responsibility | Customer Responsibility |
|--------------------|-------------------------|
| Physical hardware security | Cryptographic key management |
| Hardware maintenance | HSM user and credential management |
| Hardware infrastructure | Cluster initialization and activation |
| Automated encrypted backups | Backup retention and recovery planning |
| Managed service updates | HSM provisioning and capacity planning |
| Hardware replacement | Application integration |
| Backup infrastructure | Cryptographic access control |

AWS does not have access to customers' plaintext cryptographic keys or HSM user credentials.

Customers must protect their credentials and establish appropriate recovery procedures.

AWS cannot simply recover lost HSM user credentials or permanently lost cryptographic keys on behalf of customers.

## 5. High Availability and Fault Tolerance

For production workloads, AWS recommends provisioning at least two HSMs across different Availability Zones within the same AWS Region.

```mermaid
flowchart TD
    A[Application] --> B[CloudHSM Client SDK]

    subgraph Region["AWS Region"]
        subgraph AZ1["Availability Zone 1"]
            C[HSM 1]
        end

        subgraph AZ2["Availability Zone 2"]
            D[HSM 2]
        end

        C <-->|Key Synchronization| D
    end

    B --> C
    B --> D

    C -.-> E[Encrypted Cluster Backups]
    D -.-> E
```

### Benefits of Multi-AZ Deployment

- Improved availability of cryptographic operations.
- Protection against individual HSM failures.
- Protection against Availability Zone outages.
- Distribution of cryptographic workloads across available HSMs.
- Automatic synchronization of cryptographic keys across cluster members.

If one HSM becomes unavailable, the CloudHSM client can continue performing supported cryptographic operations using the remaining available HSMs.

### Backup and Recovery

AWS CloudHSM automatically creates encrypted backups of cluster data, including cryptographic keys and HSM users.

Customers can restore a cluster from an available backup when required.

Multi-AZ deployment provides high availability, while backups provide recovery capabilities. Both are important for protecting cryptographic workloads.

## 6. Common Use Cases

### Regulatory and Compliance Requirements

CloudHSM is suitable for organizations that require dedicated cryptographic hardware and greater control over sensitive encryption keys.

Examples include:

- Banking and financial services.
- Government organizations.
- Healthcare organizations.
- Enterprises with stringent regulatory requirements.

### SSL/TLS Cryptographic Offloading

CloudHSM can offload supported SSL/TLS cryptographic operations from application and web servers.

Sensitive private keys remain protected within the HSM while cryptographic operations are performed using dedicated hardware.

### Transparent Data Encryption (TDE)

Transparent Data Encryption protects database files by encrypting data before it is written to disk.

For supported database platforms, CloudHSM can protect the master encryption keys used by TDE.

```mermaid
flowchart LR
    A[Application] --> B[Database]
    B --> C[TDE Encryption]
    D[CloudHSM - Master Encryption Key] -. Key Protection .-> C
    C --> E[Encrypted Database Files]
```

This provides an additional layer of protection by separating master encryption key management from database storage.

### Certificate Authority Key Protection

Organizations operating their own Public Key Infrastructure (PKI) can use CloudHSM to protect sensitive Certificate Authority (CA) private keys.

Common use cases include:

- Root Certificate Authority key protection.
- Issuing Certificate Authority key protection.
- Certificate signing.
- Digital signature generation.

The private keys can remain protected within dedicated cryptographic hardware while performing signing operations.

## 7. FIPS Compliance

FIPS stands for Federal Information Processing Standards.

FIPS 140 defines security requirements for cryptographic modules.

| Security Level | Description |
|----------------|-------------|
| Level 1 | Basic cryptographic module security requirements. |
| Level 2 | Additional physical security and tamper-evidence requirements. |
| Level 3 | Stronger physical security, identity-based authentication, and protection of sensitive security parameters. |
| Level 4 | Highest level of physical security protection defined by the standard. |

AWS CloudHSM provides FIPS Level 3 validated hardware options.

AWS KMS also uses FIPS 140-3 Security Level 3 validated HSMs to protect its cryptographic key material.

Therefore, the primary distinction between AWS KMS and AWS CloudHSM is not simply the FIPS security level, but dedicated hardware, customer control, cryptographic interfaces, and operational responsibility.

## 8. AWS KMS vs AWS CloudHSM

| Feature | AWS KMS | AWS CloudHSM |
|---------|---------|--------------|
| Service Type | Managed key management service | Managed hardware security module service |
| Hardware Tenancy | Shared infrastructure with logical isolation | Single-tenant dedicated hardware |
| Key Management | Managed through AWS KMS APIs | Managed directly by customers through HSM interfaces |
| Key Access Control | IAM policies, key policies, and grants | HSM users and cryptographic permissions |
| FIPS Validation | FIPS 140-3 Level 3 validated HSMs | FIPS Level 3 validated hardware options |
| AWS Service Integration | Extensive native integration | Application-level integration and selected AWS integrations |
| Network Access | AWS service endpoints and optional VPC endpoints | Private ENIs within customer VPC subnets |
| Scaling | Managed automatically by AWS | Customers provision additional HSMs |
| High Availability | Managed by AWS | Customers provision HSMs across multiple AZs |
| Backups | Key material durability managed by AWS | Automated encrypted cluster backups |
| Cryptographic Interfaces | AWS KMS APIs and SDKs | PKCS #11, JCE, CNG, and supported tools |
| Operational Responsibility | Lower | Higher |
| Pricing Model | Key storage and API usage charges | Hourly charges per provisioned HSM |
| Typical Use Case | General-purpose AWS data encryption | Dedicated hardware and strict cryptographic requirements |

## 9. AWS KMS Custom Key Store

AWS KMS can integrate with AWS CloudHSM through a CloudHSM custom key store.

This allows organizations to use AWS KMS APIs and supported AWS service integrations while protecting key material within a customer-controlled CloudHSM cluster.

```mermaid
flowchart LR
    A[AWS Service or Application] --> B[AWS KMS]
    B --> C[CloudHSM Custom Key Store]
    C --> D[Customer CloudHSM Cluster]
```

This approach combines:

- AWS KMS key management interfaces.
- Supported native AWS service integrations.
- Dedicated CloudHSM hardware.
- Greater customer control over cryptographic key material.

Customers remain responsible for the availability and management of the associated CloudHSM cluster.

## 10. When to Use AWS KMS vs CloudHSM

### Use AWS KMS When

- Native integration with AWS services is required.
- Encrypting data in Amazon S3, EBS, RDS, or other supported AWS services.
- Centralized key management is required.
- Automatic scaling and managed availability are preferred.
- Lower operational complexity is required.

### Use AWS CloudHSM When

- Dedicated cryptographic hardware is required.
- Regulatory requirements mandate greater customer control over cryptographic keys.
- Applications require standard cryptographic interfaces such as PKCS #11.
- Protecting Certificate Authority private keys.
- Performing supported SSL/TLS cryptographic offloading.
- Protecting database TDE master encryption keys.
- Migrating applications that depend on traditional hardware security modules.

## 11. Key Points for the AWS Certification Exam

- AWS CloudHSM provides dedicated, single-tenant hardware security modules.
- Customers control cryptographic keys and HSM users.
- CloudHSM communicates with applications through private Elastic Network Interfaces.
- Customers are responsible for provisioning and scaling HSM clusters.
- Deploy at least two HSMs across different Availability Zones for production high availability.
- CloudHSM automatically synchronizes keys across HSMs within a cluster.
- AWS CloudHSM provides automated encrypted backups.
- CloudHSM supports industry-standard cryptographic interfaces.
- AWS KMS is generally preferred for native AWS service encryption and simplified key management.
- AWS CloudHSM is preferred when dedicated hardware or specialized cryptographic control is required.
- AWS KMS custom key stores can integrate with CloudHSM clusters.
- CloudHSM generally has higher costs and operational responsibilities than AWS KMS.

## Best Practices

- Deploy multiple HSMs across Availability Zones for production workloads.
- Protect HSM user credentials.
- Separate cryptographic administration and key usage responsibilities.
- Restrict network access to authorized applications.
- Configure appropriate backup retention policies.
- Regularly test backup and recovery procedures.
- Monitor cluster availability and utilization.
- Provision sufficient HSM capacity for cryptographic workloads.
- Use AWS KMS unless specific requirements justify CloudHSM.
- Delete unused HSM instances to avoid unnecessary charges.

## References

- [AWS CloudHSM](https://aws.amazon.com/cloudhsm/)
- [AWS CloudHSM User Guide](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html)
- [AWS CloudHSM Clusters](https://docs.aws.amazon.com/cloudhsm/latest/userguide/clusters.html)
- [AWS CloudHSM Backups](https://docs.aws.amazon.com/cloudhsm/latest/userguide/backups.html)
- [AWS KMS Custom Key Stores](https://docs.aws.amazon.com/kms/latest/developerguide/custom-key-store-overview.html)
- [AWS CloudHSM Pricing](https://aws.amazon.com/cloudhsm/pricing/)
- [AWS KMS Cryptographic Details](https://docs.aws.amazon.com/kms/latest/cryptographic-details/intro.html)
