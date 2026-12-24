# Notely – Testing & Validation

## Overview

This document describes the testing and validation performed on the Notely AWS serverless notes application.

The application was tested to verify authentication, API communication, database operations, and AWS service integration.

## 1. Frontend Testing

- Verified that the application loads through the CloudFront URL.
- Checked the login interface.
- Verified notes management interface.
- Tested frontend and backend communication.

## 2. Authentication Testing – Amazon Cognito

- Verified Cognito Hosted UI login.
- Tested Authorization Code Flow with PKCE.
- Verified callback redirection after successful login.
- Checked JWT token handling in the frontend.
- Verified access to protected API methods.

## 3. API Gateway Testing

Tested the `/notes` REST API resource.

| HTTP Method | Operation | Expected Result |
|---|---|---|
| GET | Retrieve notes | Notes returned successfully |
| POST | Create note | Note saved successfully |
| PUT | Update note | Existing note updated |
| DELETE | Delete note | Note deleted successfully |
| OPTIONS | CORS preflight | CORS response returned |

## 4. AWS Lambda Testing

- Verified successful Lambda execution.
- Checked API Gateway Lambda Proxy Integration.
- Reviewed incoming request event details.
- Verified HTTP response structure.
- Checked Lambda execution logs.

## 5. DynamoDB Testing

- Verified the `notes` table configuration.
- Checked `userId` partition key.
- Checked `noteId` sort key.
- Verified notes are stored in DynamoDB.
- Tested notes retrieval and modification through the application.

## 6. CloudWatch Testing

- Reviewed Lambda execution logs.
- Reviewed API Gateway execution logs.
- Checked Lambda invocation and duration metrics.
- Reviewed API Gateway latency and error metrics.

## 7. AWS X-Ray Validation

- Verified API Gateway tracing configuration.
- Verified Lambda active tracing configuration.
- Reviewed the X-Ray service map.
- Checked request latency and fault information.

## 8. End-to-End Application Testing

The following application workflow was tested:

1. Opened the Notely application.
2. Logged in using Cognito Hosted UI.
3. Returned to the application after authentication.
4. Created a new note.
5. Verified the note was saved in DynamoDB.
6. Retrieved the saved notes.
7. Updated an existing note.
8. Deleted a note.

## 9. Testing Summary

| Component | Validation |
|---|---|
| Frontend | Application interface tested |
| Cognito | Login flow tested |
| API Gateway | REST API methods tested |
| Lambda | Backend execution tested |
| DynamoDB | Notes storage verified |
| CloudWatch | Logs and metrics reviewed |
| X-Ray | Service map and tracing reviewed |
| CloudFront | Frontend delivery tested |

## Conclusion

Testing and validation confirmed the integration of the major AWS services used in Notely.

The project provided practical experience in authentication, REST API communication, serverless backend processing, database operations, cloud deployment and application monitoring.

