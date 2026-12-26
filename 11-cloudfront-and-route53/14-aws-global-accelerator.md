# AWS Global Accelerator

AWS Global Accelerator is a networking service that improves the availability, performance, and reliability of globally distributed applications by routing traffic through the AWS global backbone network.

Instead of travelling entirely through the public internet, user traffic enters the AWS network through an optimal edge location.

## How Global Accelerator Works

Without Global Accelerator, user traffic travels through multiple internet service providers (ISPs) and routers before reaching the application, potentially resulting in inconsistent latency and network performance.

With Global Accelerator:

1. Users connect to one of the accelerator's static Anycast IP addresses.
2. Traffic enters the AWS network through an optimal edge location.
3. Traffic travels across the AWS global backbone network.
4. Global Accelerator directs traffic to an appropriate healthy application endpoint.

```text
            Global Users
                 |
       Static Anycast IP Addresses
                 |
        AWS Edge Locations
                 |
      AWS Global Backbone Network
                 |
        +--------+--------+
        |                 |
    US Region        Europe Region
        |                 |
       ALB               ALB
        |                 |
   Application       Application
```

## Anycast IP Addresses

Anycast is a networking technique in which the same IP address is advertised from multiple geographic locations.

Global Accelerator provides two static Anycast IPv4 addresses for an IPv4 accelerator.

Benefits:

- Provides fixed application entry points.
- Routes users to an optimal AWS edge location.
- Supports multiple regional application endpoints.
- Simplifies IP-based firewall allowlisting.
- Maintains consistent IP addresses when backend endpoints change.

## Global Accelerator Components

| Component | Description |
|---|---|
| Accelerator | Provides static IP addresses and global network acceleration |
| Listener | Processes incoming traffic based on TCP or UDP ports |
| Endpoint Group | Groups application endpoints within an AWS Region |
| Endpoint | Destination resource that serves application traffic |

## Supported Endpoints

A standard accelerator supports:

- Application Load Balancers (ALB).
- Network Load Balancers (NLB).
- EC2 instances.
- Elastic IP addresses.

Global Accelerator monitors endpoint health and directs traffic towards healthy endpoints under normal operating conditions.

## Key Features

- Uses the AWS global backbone network.
- Supports TCP and UDP traffic.
- Provides static Anycast IP addresses.
- Supports multi-Region applications.
- Provides health-based routing and automatic failover.
- Does not cache application content.

## Global Accelerator vs CloudFront

| Feature | Global Accelerator | CloudFront |
|---|---|---|
| Service type | Network acceleration | Content Delivery Network (CDN) |
| Primary objective | Optimize network traffic | Accelerate content delivery |
| Protocols | TCP and UDP | HTTP and HTTPS |
| Content caching | No | Yes |
| AWS backbone network | Yes | Yes |
| Edge locations | Yes | Yes |
| Static Anycast IPs | Provided by default | Not provided by default |
| Typical use cases | Gaming, VoIP, global APIs | Websites, images, videos, web applications |

CloudFront can also accelerate dynamic content that is not cached.

## Use Cases

- Globally distributed applications.
- Online gaming applications.
- Voice over IP (VoIP).
- Applications requiring static public IP addresses.
- Multi-Region disaster recovery.
- Latency-sensitive TCP and UDP applications.

## Exam Essentials

- **CloudFront:** Accelerates HTTP/HTTPS content delivery, with caching where appropriate.
- **Global Accelerator:** Brings users onto the AWS global network through edge locations.
- Global Accelerator does not perform content caching.
- Use Global Accelerator when static Anycast IP addresses or TCP/UDP network acceleration are required.
- Global Accelerator supports regional failover without requiring clients to change destination IP addresses.

## References

- [What is AWS Global Accelerator?](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)
- [AWS Global Accelerator Components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html)
- [AWS Global Accelerator FAQs](https://aws.amazon.com/global-accelerator/faqs/)
