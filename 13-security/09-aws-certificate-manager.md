# AWS Certificate Manager (ACM)

## What is AWS Certificate Manager?

AWS Certificate Manager (ACM) is a managed service that simplifies the provisioning, management, deployment, and renewal of SSL/TLS X.509 certificates.

These certificates enable secure communication between clients and servers using TLS, providing encryption in transit.

ACM integrates with several AWS services, allowing organizations to secure public-facing applications and internal workloads without manually managing the entire certificate lifecycle.

## 1. Encryption in Transit

Encryption in transit protects data while it is being transmitted between systems over a network.

Examples include:

- Communication between a web browser and a web application.
- Communication between an Application Load Balancer and application servers.
- Communication between microservices.
- Communication between applications across private networks.
- Communication between clients and APIs.

TLS provides three important security capabilities:

| Capability | Description |
|------------|-------------|
| Confidentiality | Prevents unauthorized parties from reading transmitted data. |
| Integrity | Helps prevent unauthorized modification of transmitted data. |
| Authentication | Verifies the identity of the communicating server and, optionally, the client. |

HTTPS uses TLS to secure HTTP communication.

Although SSL/TLS is a commonly used term, TLS is the modern protocol that replaces SSL.

## 2. X.509 Certificates

An X.509 certificate is a digital certificate that associates an identity, such as a domain name, with a public key.

It is digitally signed by a Certificate Authority (CA).

### Certificate Components

| Component | Description |
|-----------|-------------|
| Subject | Identifies the entity associated with the certificate. |
| Public Key | Public cryptographic key associated with the certificate. |
| Issuer | Certificate Authority that issued the certificate. |
| Validity Period | Defines when the certificate is valid. |
| Subject Alternative Names (SANs) | Additional domain names covered by the certificate. |
| Digital Signature | Verifies the authenticity and integrity of the certificate. |
| Serial Number | Unique identifier assigned by the issuing CA. |

The corresponding private key must be securely protected and must never be distributed to clients.

## 3. AWS Certificate Manager Key Features

| Feature | Description |
|---------|-------------|
| Certificate Provisioning | Request SSL/TLS certificates for supported domain names. |
| Certificate Management | Centrally manage certificates and their lifecycle. |
| Managed Renewal | Automatically renew eligible ACM-issued certificates. |
| Domain Validation | Verifies control over requested public domain names. |
| Wildcard Certificates | Supports certificates covering multiple subdomains at a single level. |
| Multi-Domain Certificates | Supports multiple domain names within a single certificate. |
| AWS Service Integration | Deploy certificates to supported AWS services. |
| Certificate Import | Import externally issued SSL/TLS certificates. |
| Private Certificates | Request private certificates through AWS Private CA. |

## 4. Supported AWS Services

AWS Certificate Manager integrates with multiple AWS services.

| AWS Service | Purpose |
|-------------|---------|
| Application Load Balancer | Enables HTTPS listeners for web applications. |
| Network Load Balancer | Enables TLS listeners. |
| Amazon CloudFront | Enables HTTPS for custom domain names. |
| Amazon API Gateway | Secures custom API domain names. |
| AWS Elastic Beanstalk | Enables HTTPS through supported load balancer configurations. |
| AWS App Runner | Supports managed HTTPS for custom domains. |

ACM simplifies certificate deployment by integrating directly with supported AWS services.

## 5. ACM Architecture with Application Load Balancer

Consider a web application running on EC2 instances behind an internet-facing Application Load Balancer.

```mermaid
flowchart TD
    A[Internet Users] -->|HTTP Port 80| B[Application Load Balancer]
    A -->|HTTPS Port 443| B

    C[AWS Certificate Manager] -. TLS Certificate .-> B

    B -->|HTTP or HTTPS| D[EC2 Instance 1]
    B -->|HTTP or HTTPS| E[EC2 Instance 2]

    D --> F[Application Database]
    E --> F
```

### Request Flow

1. A user accesses the application using its domain name.
2. DNS resolves the domain name to the Application Load Balancer.
3. The client establishes a TLS connection with the load balancer.
4. The load balancer presents its ACM certificate.
5. The client validates the certificate and its trust chain.
6. Encrypted HTTPS communication is established.
7. The load balancer forwards the request to a healthy backend target.

### HTTP to HTTPS Redirection

An Application Load Balancer can be configured with two listeners.

| Listener | Port | Action |
|----------|------|--------|
| HTTP | 80 | Redirect requests to HTTPS port 443. |
| HTTPS | 443 | Terminate TLS using an ACM certificate and forward requests to the target group. |

This configuration ensures that users initiating HTTP requests are redirected to the secure HTTPS endpoint.

The initial HTTP request itself is not encrypted.

### TLS Termination

When TLS terminates at the Application Load Balancer, the load balancer decrypts incoming HTTPS requests.

Communication between the load balancer and backend targets depends on the target group protocol.

| Target Group Protocol | Backend Communication |
|-----------------------|-----------------------|
| HTTP | Unencrypted communication between the ALB and targets. |
| HTTPS | Encrypted communication between the ALB and targets. |

An ACM certificate on the load balancer does not automatically provide end-to-end encryption.

## 6. Supported Certificate Domain Types

ACM supports single-domain, multi-domain, and wildcard certificates.

### Single-Domain Certificate

Secures one specific domain name.

Example:

```text
www.example.com
```

### Multi-Domain Certificate

Secures multiple explicitly specified domain names using Subject Alternative Names (SANs).

Example:

```text
example.com
www.example.com
portal.example.com
admin.example.com
```

### Wildcard Certificate

Secures multiple subdomains at a single domain level.

Example:

```text
*.example.com
```

The wildcard certificate covers:

| Domain Name | Covered |
|-------------|---------|
| www.example.com | Yes |
| portal.example.com | Yes |
| admin.example.com | Yes |
| example.com | No |
| api.dev.example.com | No |

To secure both the root domain and its first-level subdomains, include both names in the certificate.

```text
example.com
*.example.com
```

A wildcard certificate does not automatically cover multiple levels of subdomains.

## 7. Public ACM Certificates

Public ACM certificates are issued through AWS Certificate Manager and are trusted by compatible browsers, operating systems, and client applications.

Public certificates are commonly used to secure internet-facing applications.

### Key Characteristics

- Issued by a publicly trusted Certificate Authority.
- Trusted by compatible browsers and operating systems.
- Requires validation of domain ownership or control.
- Supports single-domain, multi-domain, and wildcard certificates.
- Supports managed renewal for eligible certificates.
- Integrates with supported AWS services.

### Common Use Cases

- Public websites.
- E-commerce applications.
- Internet-facing Application Load Balancers.
- CloudFront distributions.
- Public APIs with custom domain names.
- Customer-facing application portals.

### Public Certificate Trust

```mermaid
flowchart TD
    A[Public Root Certificate Authority] --> B[Intermediate Certificate Authority]
    B --> C[Public ACM Certificate]
    C --> D[Application Load Balancer]

    E[Client Browser] -->|HTTPS| D
    F[Trusted Root CA Store] -. Certificate Validation .-> E
```

Client devices generally contain trusted public root CA certificates.

When a server presents its certificate, the client validates the certificate chain against its trusted root CA store.

Clients do not need to manually install each application's public certificate.

## 8. Public Certificate Domain Validation

Before issuing a public certificate, ACM must verify that the requester controls the specified domain names.

ACM supports two primary domain validation methods.

### DNS Validation

ACM provides a DNS CNAME record that must be added to the domain's DNS configuration.

```mermaid
flowchart LR
    A[Request ACM Certificate] --> B[ACM Generates CNAME Record]
    B --> C[Create DNS Validation Record]
    C --> D[ACM Verifies Domain Control]
    D --> E[Certificate Issued]
```

DNS validation is generally recommended because it simplifies managed certificate renewal.

The validation record should remain in DNS to support future renewal.

DNS validation works with Amazon Route 53 and supported external DNS providers.

### Email Validation

ACM sends validation emails to applicable domain-associated email addresses.

An authorized recipient must approve the certificate request.

Email-validated certificates may require additional manual action during renewal.

### DNS Validation vs Email Validation

| Feature | DNS Validation | Email Validation |
|---------|----------------|------------------|
| Validation Mechanism | DNS CNAME record | Email approval |
| Initial Configuration | DNS record required | Email approval required |
| Renewal | Supports automated validation | May require manual approval |
| Recommended for Automation | Yes | Less suitable |
| Route 53 Required | No | No |

## 9. AWS Private Certificate Authority (AWS Private CA)

AWS Private CA is a managed service that allows organizations to create and operate private Certificate Authorities.

It enables organizations to establish their own internal Public Key Infrastructure (PKI).

Private certificates can be used to secure communication within private networks and organizational environments.

### Common Use Cases

- Internal web applications.
- Service-to-service encryption.
- Microservices communication.
- Internal APIs.
- Device authentication.
- Mutual TLS (mTLS).
- Communication between workloads across AWS accounts and VPCs.

### Private CA Architecture

```mermaid
flowchart TD
    A[Private Root CA] --> B[Private Subordinate CA]

    B --> C[Private Certificate - Application A]
    B --> D[Private Certificate - Application B]

    C --> E[Internal Application A]
    D --> F[Internal Application B]

    E <-->|Encrypted TLS Communication| F

    G[Trusted Private CA Certificates] -. Trust Configuration .-> E
    G -. Trust Configuration .-> F
```

### Private Certificate Trust

Private certificates are not automatically trusted by public browsers and client devices.

Organizations must distribute the appropriate private CA trust certificates to client systems.

The client must trust the issuing CA chain to successfully validate the private server certificate.

The server's private key must remain securely protected and must not be installed on client systems.

AWS Private CA is a separate service with its own pricing.

## 10. Public Certificates vs Private Certificates

| Feature | Public Certificates | Private Certificates |
|---------|---------------------|----------------------|
| Issuing Authority | Publicly trusted CA | Organization's private CA |
| Browser Trust | Automatically trusted by compatible clients | Requires private CA trust configuration |
| Primary Use Case | Internet-facing applications | Internal applications and workloads |
| Domain Validation | Required | Governed by private CA issuance policies |
| Certificate Management | AWS Certificate Manager | ACM and AWS Private CA |
| Internal Service Authentication | Possible | Common use case |
| Mutual TLS | Possible | Common use case |
| Pricing | Non-exportable public ACM certificates have no additional certificate charge | AWS Private CA and certificate issuance charges apply |

Exportable public ACM certificates have separate pricing.

## 11. Certificate Lifecycle Management

AWS Certificate Manager simplifies the certificate lifecycle.

```mermaid
flowchart LR
    A[Request Certificate] --> B[Validate Domain]
    B --> C[Certificate Issued]
    C --> D[Associate with AWS Service]
    D --> E[Monitor Certificate]
    E --> F[Managed Renewal]
    F --> E
```

### Managed Certificate Renewal

ACM automatically renews eligible ACM-issued certificates.

Renewal eligibility depends on the certificate type, validation method, and deployment or usage conditions.

For DNS-validated public certificates, ensure that the required DNS validation records remain available.

### Imported Certificates

ACM also allows customers to import certificates issued by external Certificate Authorities.

Importing a certificate generally requires:

- Certificate body.
- Corresponding private key.
- Certificate chain, where applicable.

ACM does not automatically renew imported certificates.

Customers are responsible for renewing and reimporting these certificates before expiration.

## 12. ACM Regional Considerations

AWS Certificate Manager is a regional service.

Certificates must generally be provisioned or imported in the same AWS Region as the AWS resource using them.

### Application Load Balancer

If an Application Load Balancer is deployed in London (`eu-west-2`), its ACM certificate must also be available in London.

### Amazon CloudFront

Amazon CloudFront is a global service.

To use an ACM certificate for a CloudFront viewer-facing custom domain, the certificate must be provisioned or imported in US East (N. Virginia) (`us-east-1`).

### Regional Requirements

| AWS Resource | ACM Certificate Region |
|--------------|------------------------|
| Application Load Balancer | Same Region as the load balancer |
| Network Load Balancer | Same Region as the load balancer |
| CloudFront Viewer Certificate | us-east-1 |
| API Gateway Regional Custom Domain | Same Region as the API |
| API Gateway Edge-Optimized Custom Domain | us-east-1 |

Certificates are not automatically replicated across AWS Regions.

## 13. Encryption in Transit vs Encryption at Rest

| Feature | Encryption in Transit | Encryption at Rest |
|---------|-----------------------|--------------------|
| Purpose | Protect data during transmission | Protect stored data |
| Example | HTTPS communication | Encrypted S3 objects or EBS volumes |
| Common Technology | TLS | Symmetric encryption such as AES |
| Relevant AWS Service | AWS Certificate Manager | AWS KMS |
| Dedicated Cryptographic Hardware | Can be used for specialized cryptographic requirements | AWS CloudHSM can support specialized key management requirements |
| Security Objective | Protect network communication | Protect stored information |

### Example – Secure AWS Web Application

```mermaid
flowchart TD
    A[Client Browser] -->|HTTPS - Encryption in Transit| B[Application Load Balancer]

    C[AWS Certificate Manager] -. TLS Certificate .-> B

    B -->|HTTPS| D[Application Servers]

    D -->|TLS| E[Amazon RDS]
    D -->|HTTPS| F[Amazon S3]

    G[AWS KMS] -. Encryption Key .-> E
    G -. Encryption Key .-> F
```

In this architecture:

- ACM manages the certificate used for HTTPS communication at the load balancer.
- Backend HTTPS and database TLS protect communication between application components.
- AWS KMS manages encryption keys used by configured AWS storage services.
- Amazon RDS and Amazon S3 provide encryption at rest through their respective encryption capabilities.

Encryption in transit and encryption at rest complement each other.

## 14. AWS ACM vs AWS Private CA vs AWS KMS vs AWS CloudHSM

| AWS Service | Primary Purpose |
|-------------|-----------------|
| AWS Certificate Manager | Provision and manage SSL/TLS certificates. |
| AWS Private CA | Create and manage private Certificate Authorities. |
| AWS KMS | Create and manage cryptographic keys. |
| AWS CloudHSM | Provide dedicated hardware security modules for cryptographic operations. |
| AWS Secrets Manager | Securely store and manage application secrets. |

### Example Security Requirements

| Requirement | AWS Service |
|-------------|-------------|
| Enable HTTPS on an Application Load Balancer | AWS Certificate Manager |
| Secure a CloudFront custom domain | AWS Certificate Manager in us-east-1 |
| Establish an internal Public Key Infrastructure | AWS Private CA |
| Issue private certificates for internal applications | AWS Private CA and ACM |
| Encrypt Amazon EBS volumes | AWS KMS |
| Manage encryption keys for Amazon S3 | AWS KMS |
| Use dedicated hardware security modules | AWS CloudHSM |
| Store database credentials securely | AWS Secrets Manager |

## Key Points for the AWS Certification Exam

- AWS Certificate Manager provisions and manages SSL/TLS X.509 certificates.
- TLS provides encryption in transit, integrity, and authentication.
- ACM supports single-domain, multi-domain, and wildcard certificates.
- Wildcard certificates cover only one level of subdomains.
- Public certificates require domain validation.
- ACM supports DNS and email validation.
- DNS validation is generally preferred for automated certificate renewal.
- Public certificates are trusted by compatible browsers and operating systems.
- AWS Private CA enables organizations to establish private PKI infrastructure.
- Private certificates require clients to trust the issuing private CA chain.
- ACM supports managed renewal for eligible ACM-issued certificates.
- Imported certificates require customer-managed renewal.
- Regional AWS resources generally require certificates in the same Region.
- CloudFront viewer certificates must be available in us-east-1.
- An HTTPS listener on an ALB does not automatically encrypt backend communication.
- ACM manages certificates, while KMS manages cryptographic keys.

## Best Practices

- Use HTTPS for public-facing applications.
- Redirect HTTP traffic to HTTPS where appropriate.
- Use DNS validation for public ACM certificates.
- Retain DNS validation records to support certificate renewal.
- Use modern TLS security policies.
- Monitor certificate expiration and renewal status.
- Configure backend TLS when end-to-end encryption is required.
- Protect private keys from unauthorized access.
- Use AWS Private CA for internal PKI requirements where appropriate.
- Distribute private CA trust certificates securely.
- Monitor AWS Private CA and exportable certificate costs.
- Use encryption in transit and encryption at rest as complementary security controls.

## References

- [AWS Certificate Manager](https://aws.amazon.com/certificate-manager/)
- [AWS Certificate Manager User Guide](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
- [ACM DNS Validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [ACM Managed Certificate Renewal](https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html)
- [Importing Certificates into ACM](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate.html)
- [AWS Private Certificate Authority](https://aws.amazon.com/private-ca/)
- [AWS Certificate Manager Pricing](https://aws.amazon.com/certificate-manager/pricing/)
- [AWS Private CA Pricing](https://aws.amazon.com/private-ca/pricing/)
- [Application Load Balancer HTTPS Listeners](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html)
- [CloudFront HTTPS Certificate Requirements](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)
