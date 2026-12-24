# Notely – AWS Serverless Notes Application

A secure and serverless personal notes application built using Amazon Cognito, API Gateway, AWS Lambda, DynamoDB, Amazon S3, and Amazon CloudFront.

## Project Overview

Notely is an AWS-based serverless notes application designed to demonstrate how multiple AWS services work together to build a secure and scalable cloud application.

The application allows users to securely sign in and manage their personal notes through Create, Read, Update, and Delete (CRUD) operations.

The project includes user authentication, JWT-based API authorization, serverless backend processing, NoSQL database storage, private frontend hosting, and application monitoring using Amazon CloudWatch and AWS X-Ray.

## Development Approach

The Notely application was developed with the assistance of AI tools for frontend and backend implementation.

- **Frontend Development:** AI-assisted development of the user interface using HTML, CSS and JavaScript.
- **Backend Development:** AI-assisted implementation of Python-based backend logic using AWS Lambda.
- **Cloud Deployment:** Personally configured, deployed and integrated the frontend and backend using AWS services.
- **AWS Integration:** Connected Amazon Cognito, API Gateway, Lambda and DynamoDB to build a functional serverless application.
- **Testing & Validation:** Tested user authentication and notes management operations after deployment.

**Note:** AI tools were used as development assistance, while AWS infrastructure configuration, cloud deployment, service integration and project testing were performed hands-on.



## AWS Architecture Diagram

```mermaid
flowchart TB
    User["User / Web Browser"]

    subgraph Frontend["Frontend Hosting"]
        CF["Amazon CloudFront<br/>HTTPS Delivery"]
        OAC["Origin Access Control"]
        S3["Amazon S3<br/>Private Frontend Bucket"]
        User --> CF
        CF --> OAC
        OAC --> S3
    end

    subgraph Authentication["Authentication Layer"]
        Cognito["Amazon Cognito<br/>User Pool & Hosted UI"]
        PKCE["Authorization Code Flow<br/>with PKCE"]
        JWT["JWT Tokens"]
        User -->|"Login"| Cognito
        Cognito --> PKCE
        PKCE --> JWT
    end

    subgraph Backend["Backend Layer"]
        API["Amazon API Gateway<br/>REST API"]
        Authorizer["Cognito Authorizer"]
        Lambda["AWS Lambda<br/>Python Backend"]
        User -->|"HTTPS API Request"| API
        JWT -->|"Authorization Token"| API
        API --> Authorizer
        Authorizer -->|"Authorized Request"| Lambda
    end

    subgraph Database["Database Layer"]
        DynamoDB[("Amazon DynamoDB<br/>Notes Table")]
        Lambda <-->|"CRUD Operations"| DynamoDB
    end

    subgraph Monitoring["Monitoring & Tracing"]
        CW["Amazon CloudWatch<br/>Logs & Metrics"]
        XR["AWS X-Ray<br/>Tracing & Service Map"]
        API -.-> CW
        Lambda -.-> CW
        API -.-> XR
        Lambda -.-> XR
    end
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores frontend HTML, CSS and JavaScript files |
| Amazon CloudFront | Delivers the frontend through HTTPS |
| Origin Access Control (OAC) | Provides secure CloudFront access to the private S3 origin |
| Amazon Cognito | Handles user authentication through a User Pool and Hosted UI |
| Authorization Code Flow with PKCE | Secures the authorization code exchange |
| JWT | Carries authenticated user claims |
| Amazon API Gateway | Exposes REST API endpoints |
| Cognito Authorizer | Validates Cognito authentication tokens |
| AWS Lambda | Executes Python backend logic |
| Amazon DynamoDB | Stores and retrieves users' notes |
| Amazon CloudWatch | Provides execution logs and monitoring metrics |
| AWS X-Ray | Provides distributed tracing and service maps |

## Application Workflow

1. User opens the Notely application through Amazon CloudFront.
2. CloudFront securely retrieves frontend files from the private S3 bucket using Origin Access Control.
3. User selects the login option.
4. Amazon Cognito Hosted UI handles user authentication.
5. Cognito uses Authorization Code Flow with PKCE.
6. After successful authentication, the frontend receives JWT tokens.
7. The frontend sends API requests with the configured authorization token.
8. API Gateway Cognito Authorizer validates the token.
9. API Gateway invokes the Python Lambda function.
10. Lambda performs the requested operation on the DynamoDB notes table.
11. DynamoDB returns the requested data or confirms the database operation.
12. Lambda sends the response back through API Gateway.
13. The frontend displays the result to the user.
14. CloudWatch collects logs and metrics, while X-Ray provides request tracing.

## Application Features

- User authentication using Amazon Cognito.
- Cognito Hosted UI login.
- Authorization Code Flow with PKCE.
- JWT-based API authorization.
- Create new personal notes.
- Retrieve saved notes.
- Update existing notes.
- Delete notes.
- Serverless backend using AWS Lambda.
- NoSQL database storage using DynamoDB.
- Private S3 frontend hosting.
- HTTPS delivery using CloudFront.
- CloudWatch logging and monitoring.
- AWS X-Ray distributed tracing.

## Architecture Documentation

Detailed architecture documentation is maintained separately.

| Documentation | Description |
|---|---|
| [Frontend Architecture](architecture/frontend.md) | Frontend hosting using S3 and CloudFront |
| [Authentication Architecture](architecture/authentication.md) | Cognito, JWT and PKCE authentication flow |
| [Backend Architecture](architecture/backend.md) | API Gateway, Cognito Authorizer and Lambda |
| [Monitoring Architecture](architecture/monitoring.md) | CloudWatch and X-Ray monitoring |

## Project Screenshots & Evidence

The `Screenshots/` folder contains actual screenshots documenting the application interface, AWS service configurations and project implementation.

Refer to [Screenshots & Evidence](Screenshots/README.md) for the complete screenshot documentation.

## Implementation Status

### Implemented and Verified

- Frontend application using HTML, CSS and JavaScript.
- Amazon Cognito User Pool authentication.
- Cognito Hosted UI login.
- Authorization Code Flow with PKCE.
- API Gateway REST API.
- Cognito Authorizer configuration.
- Lambda Proxy Integration.
- Python Lambda backend.
- DynamoDB notes table.
- Create, Read, Update and Delete notes operations.
- Private S3 frontend hosting.
- CloudFront distribution with Origin Access Control.
- CloudWatch execution logging.
- AWS X-Ray tracing configuration.
- Successful user login and notes operations.

### Future Enhancements

| Service / Feature | Status |
|---|---|
| Amazon WAF | Not implemented |
| Redis Caching | Not implemented |
| Additional CloudWatch Alarms | Future enhancement |
| Advanced Performance Testing | Future enhancement |

## Security Considerations

- Amazon Cognito manages user authentication.
- Authorization Code Flow with PKCE protects the authorization code exchange.
- API Gateway Cognito Authorizer protects the configured API methods.
- User-specific notes are associated with the authenticated user's identifier.
- DynamoDB access is handled through the Lambda execution role.
- S3 Block Public Access is retained.
- CloudFront Origin Access Control provides controlled access to the S3 origin.
- HTTPS is used for application delivery and API communication.
- AWS credentials, private keys and sensitive configuration values must never be committed to the public repository.

## Cost Optimization Considerations

- Used serverless services to avoid managing continuously running backend servers.
- Used DynamoDB for managed NoSQL storage.
- Used S3 and CloudFront for static frontend delivery.
- Evaluated AWS service costs before enabling additional services.
- Avoided unnecessary paid services and infrastructure.
- Reviewed resource usage and monitoring configurations during implementation.

## Future Improvements

- Add enhanced CloudWatch alarms and dashboards.
- Implement additional application security controls.
- Improve error handling and API validation.
- Add automated testing for API endpoints.
- Perform load and performance testing.
- Explore additional AWS serverless services.
- Improve application usability and frontend design.

## Technologies Used

**Frontend**
- HTML
- CSS
- JavaScript

**Backend**
- Python
- AWS Lambda

**AWS Cloud Services**
- Amazon Cognito
- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- Amazon S3
- Amazon CloudFront
- Amazon CloudWatch
- AWS X-Ray

## Learning Outcomes

Through this project, I gained practical experience in:

- Designing a serverless AWS application architecture.
- Hosting static applications using private S3 and CloudFront OAC.
- Implementing Cognito authentication.
- Understanding JWT and Authorization Code Flow with PKCE.
- Configuring API Gateway REST APIs and Cognito Authorizers.
- Working with Lambda Proxy Integration.
- Performing CRUD operations using DynamoDB.
- Understanding CORS and API request handling.
- Monitoring application execution using CloudWatch.
- Tracing application requests using AWS X-Ray.

## Conclusion

Notely demonstrates how AWS serverless services can be integrated to build a secure and scalable personal notes application.

The project showcases practical experience with cloud-based authentication, REST API development, serverless computing, NoSQL database integration, secure frontend hosting, monitoring and distributed tracing.

**Project: Notely – AWS Serverless Notes Application**
