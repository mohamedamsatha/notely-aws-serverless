# Notely – Database Architecture

## Overview

Notely uses Amazon DynamoDB as its primary NoSQL database to store and manage user notes.

DynamoDB is a fully managed, serverless database that provides flexible data storage without requiring database server management.

## AWS Service Used

- Amazon DynamoDB
- AWS Lambda
- AWS IAM

## DynamoDB Table Configuration

**Table Name:** `notes`

**Partition Key:** `userId` (String)

**Sort Key:** `noteId` (String)

The table uses a composite primary key consisting of `userId` and `noteId`.

## Data Organization

Each user's notes are stored using their authenticated Cognito user identifier.

- `userId` identifies the owner of the notes.
- `noteId` uniquely identifies an individual note within a user's partition.

This structure allows the backend to retrieve notes belonging to a particular user efficiently.

## Database Operations

The Lambda backend communicates with DynamoDB to perform the following operations:

| Operation | Purpose |
|---|---|
| PutItem | Creates or saves a note |
| Query | Retrieves notes belonging to a user |
| UpdateItem | Updates an existing note |
| DeleteItem | Deletes a note |

## Database Request Flow

1. User performs a notes operation through the frontend.
2. API Gateway forwards the authorized request to Lambda.
3. Lambda extracts the authenticated user's identifier.
4. Lambda prepares the required DynamoDB operation.
5. DynamoDB processes the request.
6. Lambda receives the database response.
7. The result is returned to the frontend through API Gateway.

## Data Isolation

Notely associates notes with the authenticated user's Cognito identifier.

The backend uses this identifier when accessing the DynamoDB table so that notes are retrieved and managed within the appropriate user's partition.

## Security Considerations

- DynamoDB is accessed through the Lambda execution role.
- Database access is not exposed directly to the frontend.
- User identity is obtained from the authenticated API request.
- IAM permissions control Lambda access to DynamoDB.

## Benefits of DynamoDB

- Fully managed NoSQL database.
- Serverless database infrastructure.
- Flexible data model.
- High scalability.
- Integration with AWS Lambda.
- No database server administration required.

