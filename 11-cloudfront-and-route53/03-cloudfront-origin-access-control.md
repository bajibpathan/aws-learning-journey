# Amazon CloudFront – Origin Access Control (OAC)

## Overview

Origin Access Control (OAC) is a CloudFront security feature that allows CloudFront to securely access a private S3 bucket and prevents unauthorized users from accessing the content directly through S3.

## Why Origin Access Control?

When an S3 bucket is configured for static website hosting with public access, users can bypass CloudFront and access the S3 website endpoint directly.

This introduces several concerns:

- Bypasses CloudFront caching and performance benefits.
- Bypasses CloudFront signed URLs and signed cookies.
- Bypasses security controls such as AWS WAF associated with CloudFront.
- Exposes content directly to the public internet.

OAC addresses these concerns by allowing the S3 bucket to remain private while CloudFront securely retrieves its content.

## Architecture with OAC

```
                 End Users
                     |
                     v
             Amazon CloudFront
                     |
           Origin Access Control
                     |
                     v
              Private S3 Bucket

End Users ---- Direct Access ----> S3
                    DENIED
```

CloudFront signs origin requests using AWS Signature Version 4 (SigV4). The S3 bucket policy authorizes requests from the designated CloudFront distribution.

## OAC with Signed URLs and Signed Cookies

Consider an e-commerce application that sells digital products.

1. The customer authenticates with the application.
2. The customer purchases a digital product.
3. The application validates the payment transaction.
4. The application generates a CloudFront signed URL or signed cookies.
5. The customer requests the content through CloudFront.
6. CloudFront validates the signed URL or signed cookies.
7. CloudFront securely retrieves the content from S3 using OAC if it is not already cached.

| Security feature | Purpose |
|---|---|
| Signed URLs | Authorize users to access restricted content |
| Signed Cookies | Authorize users to access multiple restricted files |
| OAC | Authorize CloudFront to access the private S3 origin |
| AWS WAF | Protect the distribution against malicious web requests |

## OAC Configuration Requirements

- Use the regular S3 bucket endpoint as the CloudFront origin.
- Do not use the S3 static website endpoint.
- Enable S3 Block Public Access.
- Configure Origin Access Control for the CloudFront origin.
- Configure CloudFront to always sign origin requests.
- Update the S3 bucket policy to authorize the CloudFront service principal.
- Restrict the bucket policy to the specific CloudFront distribution.

## S3 Bucket Policy

The following policy grants a specific CloudFront distribution read access to objects in a private S3 bucket.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowCloudFrontServicePrincipal",
            "Effect": "Allow",
            "Principal": {
                "Service": "cloudfront.amazonaws.com"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::BUCKET_NAME/*",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"
                }
            }
        }
    ]
}
```

The `AWS:SourceArn` condition restricts access to the specified CloudFront distribution.

## Key Features of OAC

- Supports S3 buckets in all AWS Regions.
- Supports server-side encryption with AWS KMS (SSE-KMS).
- Supports dynamic requests such as `PUT` and `DELETE`, when the required permissions and HTTP methods are configured.
- Uses AWS Signature Version 4 for signing origin requests.
- Provides enhanced security compared to the legacy Origin Access Identity (OAI).

For SSE-KMS encrypted objects, the KMS key policy must also grant the necessary permissions to CloudFront.

## OAC vs OAI

| Feature | OAC | OAI |
|---|---|---|
| AWS recommended approach | Yes | Legacy |
| SSE-KMS support | Yes | No native support |
| Dynamic requests | Supported | Limited |
| S3 website endpoint | Not supported | Not supported |
| Access mechanism | CloudFront service principal | Origin Access Identity |

## Exam Essentials

| Requirement | Solution |
|---|---|
| Prevent direct public access to S3 content | OAC with a private S3 bucket |
| Restrict access to paying customers | CloudFront signed URLs or signed cookies |
| Secure access to SSE-KMS encrypted S3 objects | OAC with appropriate KMS key permissions |
| Secure PUT and DELETE requests to S3 through CloudFront | OAC with appropriate permissions |
| Choose between OAC and OAI | OAC is recommended |

## References

- [Restrict Access to an Amazon S3 Origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Serving Private Content with CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html)
