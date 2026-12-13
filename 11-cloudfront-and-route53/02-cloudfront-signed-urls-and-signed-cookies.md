# Amazon CloudFront – Signed URLs and Signed Cookies

Amazon CloudFront provides signed URLs and signed cookies to restrict access to private content and ensure that only authorized users can retrieve it.

## Signed URLs

A signed URL is a specially generated URL containing cryptographic signature and policy information that allows authorized users to access restricted content.

Signed URLs are suitable for:

- Restricting access to individual files.
- Providing temporary access to downloadable content.
- Distributing paid or premium content.
- Supporting HTTP clients that do not support cookies.

Access restrictions can include:

- Expiration date and time.
- Start date and time (custom policy).
- Allowed client IP address range (custom policy).

### How Signed URLs Work

```
Client
   |
   | 1. Authenticate and request access
   v
Application
   |
   | 2. Generate and return signed URL
   v
Client
   |
   | 3. Request content using signed URL
   v
CloudFront
   |
   | 4. Validate signature and policy
   |
   | 5. Retrieve content if not cached
   v
Origin (Amazon S3)
```

CloudFront validates the signed URL before delivering the requested content. If the signature is invalid or the policy conditions are not satisfied, access is denied.

## Signed Cookies

Signed cookies allow authorized users to access multiple restricted files without modifying their original URLs.

Signed cookies are suitable for:

- Providing access to multiple restricted files.
- Restricting access to subscriber-only website sections.
- Delivering protected video streaming content.
- Preserving existing URL structures.

The client must support cookies.

### How Signed Cookies Work

1. The user authenticates with the application.
2. The application verifies the user's authorization.
3. The application generates and returns signed cookies.
4. The browser includes the cookies in subsequent CloudFront requests.
5. CloudFront validates the cookies before delivering restricted content.

## Signed URLs vs Signed Cookies

| Feature | Signed URLs | Signed Cookies |
|---|---|---|
| Typical use | Individual files | Multiple restricted files |
| URL modification | Required | Not required |
| Cookie support | Not required | Required |
| Access expiration | Supported | Supported |
| IP restrictions | Supported with custom policy | Supported with custom policy |
| Example | Downloading a private PDF | Accessing a premium website |

## Signed URL Precedence

When both signed URLs and signed cookies are configured to protect the same content:

- If a request contains a signed URL, CloudFront evaluates the signed URL.
- CloudFront ignores signed cookies for that request.
- An invalid signed URL results in access denial, even if the signed cookies are valid.

## Security Considerations

- Use trusted key groups to configure the public keys CloudFront uses to validate signatures.
- The application uses the corresponding private key to generate signatures.
- Use Origin Access Control (OAC) with a private S3 bucket to prevent users from bypassing CloudFront.
- Use appropriate expiration times to limit unauthorized sharing.

## Exam Essentials

| Requirement | Solution |
|---|---|
| Temporary access to an individual private file | Signed URL |
| Access to multiple restricted files | Signed cookies |
| Client does not support cookies | Signed URL |
| Preserve existing URLs | Signed cookies |
| Prevent direct access to a private S3 origin | Origin Access Control (OAC) |
| Request contains both signed URL and signed cookies | Signed URL takes precedence |

## References

- [Serving Private Content with Signed URLs and Signed Cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html)
- [Choosing Between Signed URLs and Signed Cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-choosing-signed-urls-cookies.html)
