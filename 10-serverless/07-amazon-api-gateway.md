# Amazon API Gateway

Amazon API Gateway is a fully managed service that allows developers to create, publish, maintain, monitor, and secure APIs at scale.

It acts as the front door for applications to communicate with backend services, including AWS Lambda, EC2, ECS, other AWS services, and on-premises applications.

## 1. API Gateway Architecture

Consider the Ritual Roast recipe application using a serverless architecture.

```text
           User
             |
             v
     Web Application
      (Hosted on S3)
             |
             | HTTPS Request
             v
      Amazon API Gateway
             |
             v
        AWS Lambda
             |
             v
          Database
```

API Gateway exposes backend operations through API endpoints.

| HTTP Method | Resource | Operation |
|---|---|---|
| GET | /recipes | Retrieve recipes |
| POST | /recipes | Create a recipe |
| PUT | /recipes/{id} | Update a recipe |
| DELETE | /recipes/{id} | Delete a recipe |

### Key Features

- API creation and lifecycle management.
- Authentication and authorization.
- Request throttling.
- Response caching.
- Request and response transformations.
- Cross-Origin Resource Sharing (CORS).
- Monitoring through Amazon CloudWatch.

Feature availability depends on the API type.

## 2. API Gateway Types

API Gateway supports three types of APIs.

| Feature | HTTP API | REST API | WebSocket API |
|---|---|---|---|
| Primary Purpose | Lightweight HTTP endpoints | Full-featured API management | Real-time communication |
| Communication | Request-response | Request-response | Bidirectional |
| Cost | Lower | Higher than HTTP API | Usage-based |
| API Keys and Usage Plans | No | Yes | Supported |
| Built-in Response Caching | No | Yes | No |
| Request Transformation | Limited | Advanced | Supported |
| Typical Use Case | Microservices, Lambda endpoints | Enterprise APIs | Chat, live dashboards, gaming |

### When to Use Each API

- **HTTP API:** Cost-effective, low-latency APIs with standard routing and JWT authorization.
- **REST API:** Advanced API management requiring caching, usage plans, request validation, and transformations.
- **WebSocket API:** Persistent, bidirectional communication for real-time applications.

## 3. Exposing Lambda Functions Through HTTPS

There are three common approaches to expose Lambda functions through HTTP endpoints.

| Feature | Lambda Function URL | Application Load Balancer | API Gateway |
|---|---|---|---|
| Primary Purpose | Direct Lambda access | Route traffic across backend targets | API management |
| Backend Support | Single Lambda function | Lambda, EC2, ECS | Multiple backend integrations |
| Authentication | IAM or NONE | Cognito, OIDC | IAM, Cognito, Lambda authorizers, JWT depending on API type |
| API-Level Throttling | No | No | Yes |
| Built-in Response Caching | No | No | REST API |
| Request/Response Transformation | No advanced mapping | Limited | Supported, depending on API type |

### Selection Criteria

- **Lambda Function URL:** Simple, direct HTTPS access to a single Lambda function.
- **Application Load Balancer:** Route traffic between Lambda and other compute services.
- **API Gateway:** Advanced API management, authentication, throttling, caching, and transformations.

API Gateway also supports importing REST API definitions using Swagger/OpenAPI in JSON or YAML format.

## 4. REST API Request and Response Workflow

A REST API request passes through several processing stages.

```text
Client
  |
  v
Method Request
  |
  v
Integration Request
  |
  v
Backend Endpoint (Lambda / HTTP Service)
  |
  v
Integration Response
  |
  v
Method Response
  |
  v
Client
```

| Component | Purpose |
|---|---|
| Method Request | Defines HTTP methods, parameters, authorization, and request requirements |
| Integration Request | Maps and forwards the request to the backend |
| Backend Endpoint | Processes the request |
| Integration Response | Maps the backend response |
| Method Response | Defines the HTTP response returned to the client |

Custom integration response and method response mappings primarily apply to non-proxy integrations.

### Integration Types

| Integration Type | Description |
|---|---|
| HTTP | Connects to an HTTP backend with custom request and response mappings |
| HTTP Proxy | Passes requests and responses between the client and HTTP backend with minimal transformation |
| Lambda (AWS Integration) | Invokes Lambda with custom request and response mappings |
| Lambda Proxy (AWS_PROXY) | Passes the request to Lambda as an event object |
| Mock | Returns a response directly from API Gateway without invoking a backend |

### Request and Response Transformation

Transformations are useful when the frontend and backend expect different data formats.

```text
Client Request ($5)
        |
        v
Request Mapping (500 cents)
        |
        v
Backend Processing
        |
        v
Response Mapping ($5)
        |
        v
Client Response
```

Use proxy integrations when custom transformations are unnecessary.

**Exam Point:** Mock integration returns a response without invoking a backend and is useful for API testing.

## 5. Authentication and Security

API Gateway supports multiple mechanisms to control access to APIs.

| Mechanism | Purpose |
|---|---|
| IAM Authorization | Authorize requests using AWS credentials and Signature Version 4 |
| Amazon Cognito User Pools | Authenticate and authorize web and mobile application users |
| Lambda Authorizer | Implement custom authorization logic |
| JWT Authorizer | Validate JWT tokens in HTTP APIs |
| Resource Policy | Allow or deny access based on principals, source IPs, VPCs, or VPC endpoints |
| Interface VPC Endpoint | Privately access private REST APIs |

### Amazon Cognito Authentication

```text
User
  |
  v
Amazon Cognito User Pool
  |
  | Authentication Token
  v
Client Application
  |
  | API Request + Token
  v
API Gateway (Token Validation)
  |
  v
Backend Lambda Function
```

Cognito User Pools provide user authentication and issue tokens that API Gateway validates before allowing access.

### Lambda Authorizer

```text
Client Request + Token
          |
          v
     API Gateway
          |
          v
    Lambda Authorizer
          |
          | Authorization Decision
          v
     API Gateway
          |
          +-- Allowed --> Backend Integration
          |
          +-- Denied ---> HTTP 403
```

Lambda authorizers allow custom authorization logic and integration with third-party identity providers.

For REST APIs, the authorizer returns an IAM policy and principal identifier.

**Important:** API keys identify API consumers and support usage plans. They should not be used as a standalone authentication mechanism.

## 6. API Gateway Endpoint Types

REST APIs support three endpoint types.

| Endpoint Type | Description | Use Case |
|---|---|---|
| Edge-Optimized | Routes requests through the nearest CloudFront edge location | Globally distributed clients |
| Regional | Exposes the API directly within an AWS Region | Regional workloads or custom CloudFront distributions |
| Private | Accessible privately through an interface VPC endpoint | Internal applications |

### Endpoint Architecture

```text
Edge-Optimized:
Client --> CloudFront Edge --> Regional API Gateway

Regional:
Client --> Regional API Gateway

Private:
VPC Client --> Interface VPC Endpoint --> Private API
```

HTTP APIs and WebSocket APIs use Regional endpoints.

## 7. API Deployment and Stages

A stage is a named reference to an API deployment, representing a particular application lifecycle environment.

Common stages include:

- `dev`
- `test`
- `prod`
- `v2`

Example endpoint URLs:

```text
https://<api-id>.execute-api.<region>.amazonaws.com/dev/recipes

https://<api-id>.execute-api.<region>.amazonaws.com/prod/recipes
```

REST API changes must be deployed to a stage before they take effect.

HTTP APIs can also support automatic deployments.

### Canary Deployments

REST API canary deployments allow a small percentage of production traffic to access a new API deployment while the remaining traffic continues using the existing deployment.

```text
Incoming API Traffic
          |
          v
   Production Stage
          |
          +-- 90% --> Version 1 (Production)
          |
          +-- 10% --> Version 2 (Canary)
```

Once the new deployment is validated, the canary deployment can be promoted to production.

Benefits:

- Reduced deployment risk.
- Production validation with limited traffic.
- Ability to roll back problematic changes.

## 8. API Gateway Caching

REST API caching stores backend responses to reduce repeated requests to backend services.

```text
Client Request
      |
      v
 API Gateway
      |
      +-- Cache Hit ----> Return Cached Response
      |
      +-- Cache Miss ---> Backend Integration
                               |
                               v
                         Cache Response
```

| Configuration | Value |
|---|---|
| Default Cache TTL | 300 seconds |
| Maximum Cache TTL | 3,600 seconds |
| TTL = 0 | Caching disabled |

Caching reduces backend load, improves response times, and can reduce backend processing costs.

API Gateway cache capacity incurs additional charges.

## 9. API Gateway Throttling

Throttling protects APIs and backend services from excessive incoming requests.

API Gateway uses a token bucket algorithm to manage request rates.

| Parameter | Description |
|---|---|
| Rate Limit | Steady-state requests per second |
| Burst Limit | Capacity for temporary traffic spikes |

When requests exceed applicable throttling limits, API Gateway returns:

`HTTP 429 Too Many Requests`

Throttling can be configured at different levels, depending on the API type:

- Account and Region.
- API stage.
- Method or route.
- Individual clients through REST API usage plans.

Throttling limits are best-effort targets rather than guaranteed hard limits.

## 10. AWS Exam Cheat Sheet

| Requirement | Solution |
|---|---|
| Low-cost, lightweight HTTP endpoints | HTTP API |
| Advanced API management and caching | REST API |
| Real-time bidirectional communication | WebSocket API |
| Direct HTTPS access to a single Lambda function | Lambda Function URL |
| Return a response without calling a backend | Mock Integration |
| Forward requests directly to Lambda | Lambda Proxy Integration |
| Authenticate web and mobile application users | Amazon Cognito User Pools |
| Custom authorization logic | Lambda Authorizer |
| Globally distributed REST API clients | Edge-Optimized Endpoint |
| Private REST API access | Interface VPC Endpoint |
| Test a new API deployment with limited production traffic | Canary Deployment |
| Reduce repeated backend requests | API Gateway Caching |
| Protect backend services from excessive requests | Throttling |
| Throttling error response | HTTP 429 |
| Default REST API cache TTL | 300 seconds |
| Publish REST API configuration changes | Deploy to a Stage |

## AWS Documentation

- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [HTTP APIs vs. REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [API Gateway Integration Types](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-integration-types.html)
- [API Gateway Endpoint Types](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-endpoint-types.html)
- [API Gateway Caching](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html)
- [API Gateway Throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
