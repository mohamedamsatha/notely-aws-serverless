# Notely – AWS Deployment Guide

## Overview

This document describes the deployment process of the Notely serverless notes application using AWS services.

The frontend and backend are deployed independently and integrated through AWS cloud services in the Mumbai region (`ap-south-1`).

## AWS Region

- Region: Asia Pacific (Mumbai)
- Region Code: `ap-south-1`

## 1. Frontend Deployment – Amazon S3

1. Created an Amazon S3 bucket for frontend files.
2. Uploaded the application `index.html`.
3. Kept S3 Block Public Access enabled.
4. Configured the bucket policy for CloudFront Origin Access Control.

## 2. CloudFront Configuration

1. Created a CloudFront distribution.
2. Configured the S3 bucket as the origin.
3. Configured Origin Access Control (OAC).
4. Enabled HTTPS delivery.
5. Configured the default root object as `index.html`.
6. Accessed the frontend using the CloudFront distribution URL.

## 3. Authentication – Amazon Cognito

1. Created an Amazon Cognito User Pool.
2. Configured an application client for the frontend.
3. Configured the Cognito Hosted UI domain.
4. Enabled Authorization Code Grant.
5. Configured PKCE for the authentication flow.
6. Added the required callback and sign-out URLs.
7. Configured the required authentication scopes.

## 4. Backend Deployment – AWS Lambda

1. Created a Python-based Lambda function.
2. Implemented the notes management logic.
3. Configured the Lambda execution role.
4. Added the DynamoDB table name as an environment variable.
5. Configured the frontend origin for CORS handling.
6. Tested Lambda execution.

**Lambda Function:** `note`

## 5. Database Configuration – DynamoDB

1. Created the DynamoDB table named `notes`.
2. Configured `userId` as the partition key.
3. Configured `noteId` as the sort key.
4. Configured Lambda permissions to access the table.

## 6. API Deployment – Amazon API Gateway

1. Created an API Gateway REST API.
2. Created the `/notes` resource.
3. Configured GET, POST, PUT and DELETE methods.
4. Integrated the methods with the Lambda function using Lambda Proxy Integration.
5. Configured the Cognito User Pool Authorizer.
6. Configured the OPTIONS method for CORS preflight requests.
7. Deployed the API to the `prod` stage.

## 7. Monitoring Configuration

**Amazon CloudWatch**
- Enabled API Gateway execution logging.
- Reviewed Lambda execution logs.
- Monitored API Gateway and Lambda metrics.

**AWS X-Ray**
- Enabled tracing for API Gateway.
- Enabled active tracing for Lambda.
- Reviewed the service map and latency information.

## 8. Frontend and Backend Integration

1. Configured the Cognito authentication details in the frontend.
2. Configured the API Gateway endpoint in JavaScript.
3. Configured the CloudFront URL as an allowed Cognito callback URL.
4. Sent authenticated API requests from the frontend.
5. Verified notes operations through the deployed application.

## 9. Deployment Validation

The deployed application was tested for:

- User login through Cognito Hosted UI.
- Successful authentication and callback redirection.
- Notes creation.
- Notes retrieval.
- Notes update.
- Notes deletion.
- DynamoDB data storage.
- CloudWatch logging.
- X-Ray tracing visibility.

## Conclusion

Notely was deployed by integrating AWS managed services for frontend hosting, authentication, backend processing, database storage and application monitoring.

