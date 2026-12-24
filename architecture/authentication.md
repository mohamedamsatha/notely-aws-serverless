# Notely – Authentication Architecture

## Overview

Notely uses Amazon Cognito User Pool to provide secure user authentication.

Users authenticate through the Cognito Hosted UI, and the frontend obtains JWT tokens to access protected backend APIs.

## AWS Services Used

- Amazon Cognito User Pool
- Cognito Hosted UI
- Authorization Code Grant
- Proof Key for Code Exchange (PKCE)
- Amazon API Gateway Cognito Authorizer

## Authentication Flow

1. User opens the Notely application.
2. User clicks the login option.
3. Frontend redirects the user to Amazon Cognito Hosted UI.
4. Cognito authenticates the user.
5. Cognito redirects the browser back to the configured callback URL with an authorization code.
6. Frontend exchanges the authorization code along with the PKCE code verifier at the Cognito token endpoint.
7. Cognito validates the PKCE challenge and returns the configured JWT tokens.
8. Frontend uses the configured token in API requests.
9. API Gateway Cognito Authorizer validates the token before allowing access to protected API methods.

## Authorization Code Flow with PKCE

PKCE protects the authorization code exchange in a public frontend application.

**PKCE Process:**

1. Frontend generates a random `code_verifier`.
2. Frontend derives a SHA-256 `code_challenge` from the verifier.
3. The authorization request sends the code challenge to Cognito.
4. Cognito returns an authorization code after successful login.
5. Frontend sends the authorization code and original code verifier to the token endpoint.
6. Cognito verifies the code verifier against the original challenge.
7. If valid, Cognito returns the configured tokens.

## JSON Web Token (JWT)

JWT is used to carry authentication information.

A JWT consists of three parts:

- Header – Contains token metadata and signing algorithm.
- Payload – Contains claims such as user ID, issuer and expiration.
- Signature – Helps verify that the token has not been modified and was signed by the expected issuer.

JWT format:

`HEADER.PAYLOAD.SIGNATURE`

JWT payloads are encoded, not encrypted. Sensitive information should not be stored in token claims.

## API Authorization

Amazon API Gateway uses a Cognito Authorizer to protect configured API methods.

- Frontend sends the configured Cognito token in the Authorization header.
- API Gateway validates the token.
- Unauthorized requests are rejected.
- Authorized requests are forwarded to AWS Lambda.

## Security Considerations

- Cognito manages user authentication.
- PKCE protects authorization code exchange.
- JWT expiration limits token validity.
- API Gateway protects configured endpoints using Cognito authorization.
- No Cognito client secret is embedded in the public frontend.

