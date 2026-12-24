# Notely – Frontend Architecture

## Overview

The Notely frontend is a lightweight web application developed using HTML, CSS and JavaScript.

It provides the user interface for authentication and personal notes management. The frontend communicates with AWS backend services through HTTPS REST API requests.

## Technologies Used

- HTML – Application structure.
- CSS – User interface styling.
- JavaScript – Application logic and API communication.
- Amazon S3 – Frontend file storage.
- Amazon CloudFront – Secure content delivery.
- CloudFront Origin Access Control (OAC) – Private S3 origin access.

## Frontend Architecture

The frontend follows a static web application architecture.

1. The application files are stored in an Amazon S3 bucket.
2. The S3 bucket is configured to prevent public access.
3. CloudFront distribution delivers the frontend content.
4. Origin Access Control allows CloudFront to securely access the S3 origin.
5. Users access the application through the CloudFront HTTPS URL.

## Authentication Integration

- Users initiate login through the frontend.
- Amazon Cognito Hosted UI handles authentication.
- Authorization Code Flow with PKCE is used.
- After successful authentication, the frontend receives JWT tokens.
- The configured token is included in API requests.

## Backend Communication

The frontend communicates with Amazon API Gateway using JavaScript Fetch API.

Supported notes operations:

- Create a note.
- Retrieve notes.
- Update a note.
- Delete a note.

API requests include the configured authorization token.

## Deployment

The frontend is deployed using:

- Amazon S3
- Amazon CloudFront
- Origin Access Control

The application is delivered through CloudFront over HTTPS without exposing the S3 bucket publicly.

