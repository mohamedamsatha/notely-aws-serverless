# Notely – AWS Serverless Notes Application

A serverless personal notes application built using AWS services. Notely allows users to securely sign in, create notes, view saved notes, update existing notes, and delete notes.

## Architecture Diagram

```mermaid
flowchart TB
    U["User / Browser"]

    subgraph Frontend["Frontend Hosting"]
        CF["Amazon CloudFront"]
        S3["Amazon S3<br/>Static Website Hosting"]
    end

    subgraph Auth["Authentication"]
        C["Amazon Cognito<br/>User Pool & Hosted UI"]
        JWT["JWT Tokens"]
    end

    subgraph Backend["Backend Services"]
        APIG["Amazon API Gateway<br/>REST API"]
        L["AWS Lambda<br/>Python"]
    end

    DB[("Amazon DynamoDB<br/>Notes Table")]

    subgraph Monitoring["Monitoring & Tracing"]
        CW["Amazon CloudWatch<br/>Logs & Metrics"]
        XR["AWS X-Ray<br/>Distributed Tracing"]
    end

    U --> CF
    CF --> S3
    U --> C
    C --> JWT
    JWT --> APIG
    U -->|"HTTPS API Requests"| APIG
    APIG -->|"Cognito Authorization"| APIG
    APIG --> L
    L --> DB

    APIG -.-> CW
    L -.-> CW
    APIG -.-> XR
    L -.-> XR
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores the frontend static files |
| Amazon CloudFront | Delivers the frontend over HTTPS |
| Amazon Cognito | User authentication and login |
| Amazon API Gateway | Exposes REST API endpoints |
| AWS Lambda | Executes backend Python logic |
| Amazon DynamoDB | Stores users' notes |
| Amazon CloudWatch | Application logs and monitoring |
| AWS X-Ray | Request tracing and service map |

## Application Features

- Secure user authentication using Amazon Cognito.
- Authorization Code Flow with PKCE.
- JWT-based API authorization.
- Create, read, update, and delete notes.
- Serverless backend using AWS Lambda.
- No server management required.
- Private S3 bucket with CloudFront Origin Access Control.
- Monitoring through CloudWatch.
- Distributed tracing through AWS X-Ray.

## Authentication Flow

1. User opens the Notely application.
2. Amazon Cognito Hosted UI handles user login.
3. Cognito redirects the user with an authorization code.
4. Frontend exchanges the authorization code using PKCE.
5. Cognito returns JWT tokens.
6. Frontend sends the required token with API requests.
7. API Gateway Cognito Authorizer validates the token.

## Backend Request Flow

1. User performs a notes operation.
2. API Gateway receives the HTTPS request.
3. Cognito Authorizer verifies authentication.
4. API Gateway invokes the Lambda function.
5. Lambda processes the request.
6. DynamoDB stores or retrieves the note.
7. Lambda returns the response through API Gateway.
8. Frontend displays the result.

## Project Structure

```text
notely-aws-serverless/
│
├── README.md
│
├── frontend/
│   └── index.html
│
├── backend/
│   └── lambda_function.py
│
├── docs/
│   ├── architecture.md
│   ├── authentication-flow.md
│   ├── api-documentation.md
│   └── monitoring.md
│
└── screenshots/
    └── README.md
```

## Monitoring and Observability

**Amazon CloudWatch**
- Lambda execution logs.
- API Gateway execution logs.
- Application monitoring.

**AWS X-Ray**
- Service map.
- Request tracing.
- Latency monitoring.
- Fault visibility.

## Security

- Amazon Cognito handles user authentication.
- API Gateway Cognito Authorizer protects API endpoints.
- PKCE protects the authorization code exchange.
- S3 Block Public Access is retained.
- CloudFront OAC provides controlled access to the S3 origin.
- No AWS secret access keys or private credentials should be stored in the frontend or GitHub repository.

## Screenshots and Evidence

Refer to the [`screenshots`](screenshots/README.md) folder for actual AWS console and application screenshots.

## Technologies

- HTML
- CSS
- JavaScript
- Python
- AWS Lambda
- Amazon API Gateway
- Amazon Cognito
- Amazon DynamoDB
- Amazon S3
- Amazon CloudFront
- Amazon CloudWatch
- AWS X-Ray

## Learning Outcomes

Through this project, I gained hands-on experience with:

- Building a serverless application using AWS.
- Implementing Cognito authentication and JWT authorization.
- Understanding Authorization Code Flow with PKCE.
- Configuring API Gateway REST APIs and Lambda Proxy Integration.
- Designing DynamoDB data storage.
- Hosting a private static website using S3 and CloudFront OAC.
- Monitoring and tracing application requests.

---

**Built as a hands-on AWS serverless learning project.**
