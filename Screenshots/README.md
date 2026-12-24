# Notely – Screenshots & Evidence

This folder contains screenshots captured during the development, AWS configuration, deployment, and testing of the Notely Serverless Notes Application.

## Application Screenshots

### 1. Website Login Page
Shows the Notely application's frontend login interface.

![Website Login](website-login.png)

### 2. Amazon Cognito Hosted UI
Shows the Cognito Hosted UI login page used for user authentication.

![Cognito Login](cognito-login.png)

### 3. Notes Created
Shows the application after successfully creating notes.

![Notes Created](notes-created.png)

## AWS Infrastructure Screenshots

### 4. Amazon S3 Static Hosting
Shows the S3 bucket containing the frontend application.

![S3 Static Hosting](s3-static-hosting.png)

### 5. Amazon CloudFront Distribution
Shows the CloudFront distribution used to deliver the frontend securely.

![CloudFront Distribution](cloudfront-distribution.png)

## Amazon Cognito Configuration

### 6. Cognito App Client
Shows the Cognito User Pool App Client configuration used by the application.

![Cognito App Client](cognito-app-client.png)

### 7. Cognito Domain
Shows the Cognito domain configuration used for the Hosted UI authentication flow.

![Cognito Domain](cognito-domain.png)

## Backend Configuration

### 8. Amazon API Gateway
Shows the REST API configuration for the Notely backend.

![API Gateway](api-gateway.png)

### 9. API Gateway Authorization
Shows the Cognito Authorizer configuration used to protect API endpoints.

![API Gateway Authorization](api-gateway-authorization.png)

### 10. AWS Lambda
Shows the Python-based `note` Lambda function responsible for backend operations.

![Lambda Function](lambda-function.png)

### 11. Amazon DynamoDB
Shows the `notes` table configuration and its key structure.

![DynamoDB Table](dynamodb-table.png)

## Monitoring and Observability

### 12. Amazon CloudWatch Logs
Shows application execution logs used for monitoring and troubleshooting.

![CloudWatch Logs](cloudwatch-logs.png)

### 13. AWS X-Ray Service Map
Shows the service map visualizing interactions between the application components.

![X-Ray Service Map](xray-service-map.png)

---

**Note:** These screenshots provide visual evidence of the application's AWS architecture, configuration, deployment, and monitoring.
