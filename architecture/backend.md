# Notely – Backend Architecture

## Overview

Notely uses a serverless backend architecture built using Amazon API Gateway and AWS Lambda.

The backend is responsible for processing user requests, handling notes operations, and communicating with Amazon DynamoDB.

Python is used to implement the backend logic.

## AWS Services Used

- Amazon API Gateway (REST API)
- Amazon Cognito Authorizer
- AWS Lambda
- Amazon DynamoDB
- Amazon CloudWatch
- AWS X-Ray

## Backend Architecture

The backend follows a serverless request-processing model.

1. Frontend sends an HTTPS request to Amazon API Gateway.
2. API Gateway receives the REST API request.
3. Cognito Authorizer validates the configured authentication token.
4. Authorized requests are forwarded to the Lambda function.
5. Lambda processes the incoming request.
6. Lambda communicates with DynamoDB to perform the requested operation.
7. Lambda returns the response to API Gateway.
8. API Gateway sends the response back to the frontend.

## API Gateway Configuration

Amazon API Gateway is used to expose REST API endpoints.

**Resource:**
- `/notes`

**HTTP Methods:**
- GET – Retrieve notes.
- POST – Create a new note.
- PUT – Update an existing note.
- DELETE – Delete a note.
- OPTIONS – Handle CORS preflight requests.

**Integration:**
- AWS Lambda Proxy Integration.

**Authorization:**
- Amazon Cognito User Pool Authorizer.
- Configured protected methods require authentication.
- OPTIONS preflight method does not require Cognito authorization.

## AWS Lambda Backend

AWS Lambda executes the Python backend code without requiring server management.

The Lambda function handles:

- Processing API Gateway events.
- Identifying the HTTP method.
- Extracting authenticated user information.
- Validating incoming request data.
- Performing DynamoDB operations.
- Returning HTTP responses.

**Lambda Function:** `note`

**Runtime:** Python

## Lambda Proxy Integration

Lambda Proxy Integration forwards the API Gateway request information to Lambda through the event object.

The Lambda function receives request details such as:

- HTTP method.
- Request headers.
- Request body.
- Path parameters.
- Authorizer claims.

Lambda returns a structured response containing:

- `statusCode`
- `headers`
- `body`

## DynamoDB Integration

AWS Lambda communicates with the DynamoDB `notes` table.

The backend uses the authenticated user's identifier to associate notes with the correct user.

Supported operations:

- Create notes.
- Retrieve notes.
- Update notes.
- Delete notes.

## CORS Configuration

Cross-Origin Resource Sharing (CORS) allows the browser frontend to communicate with the API from a different origin.

The API Gateway OPTIONS method handles browser preflight requests.

Configured CORS headers include:

- `Access-Control-Allow-Origin`
- `Access-Control-Allow-Methods`
- `Access-Control-Allow-Headers`

CORS is a browser access policy and is separate from Cognito authentication.

## Monitoring

- Amazon CloudWatch collects Lambda and API Gateway logs.
- AWS X-Ray provides request tracing and service-map visibility.

## Security Considerations

- Protected API methods use Cognito authorization.
- Lambda accesses DynamoDB through its IAM execution role.
- User-specific operations use authenticated user identity.
- Request validation is handled in the backend.
- HTTPS is used for API communication.

