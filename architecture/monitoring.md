# Notely – Monitoring & Observability Architecture

## Overview

Notely uses Amazon CloudWatch and AWS X-Ray to monitor application execution, collect logs, and trace requests across AWS services.

These services help identify application errors, understand request latency, and observe backend communication.

## AWS Services Used

- Amazon CloudWatch
- CloudWatch Logs
- CloudWatch Metrics
- AWS X-Ray
- Amazon API Gateway
- AWS Lambda

## Amazon CloudWatch

Amazon CloudWatch provides monitoring and logging capabilities for the Notely application.

### CloudWatch Logs

CloudWatch Logs collects execution logs from the backend services.

**Lambda Logs:**
- Function execution details.
- Application log messages.
- Runtime errors and exceptions.
- Request processing information.

**API Gateway Logs:**
- API request execution details.
- Request and response processing information.
- Integration errors.
- Authorization and execution details where logged.

### CloudWatch Metrics

CloudWatch metrics help monitor application performance.

Important metrics include:

- Lambda invocation count.
- Lambda duration.
- Lambda errors.
- API Gateway request count.
- API Gateway latency.
- API Gateway 4XX and 5XX errors.

## AWS X-Ray

AWS X-Ray provides distributed tracing to understand how requests move through supported application components.

X-Ray was enabled for API Gateway and Lambda to observe backend request processing.

### X-Ray Service Map

The service map provides a visual representation of connected application components.

It helps identify:

- Services involved in request processing.
- Request traffic.
- Average latency.
- Faults and errors.

### X-Ray Tracing

X-Ray tracing helps analyze request execution and understand latency across supported services.

It provides visibility into backend request processing and helps investigate performance issues.

## Monitoring Architecture

1. User sends a request to the application.
2. API Gateway receives and processes the request.
3. Lambda executes the backend logic.
4. DynamoDB performs the requested database operation.
5. CloudWatch collects configured logs and metrics.
6. X-Ray provides tracing information for supported instrumented components.
7. Developers use the monitoring information to investigate errors and performance.

## Benefits of Monitoring

- Helps identify backend errors.
- Provides visibility into API requests.
- Tracks Lambda execution duration.
- Helps investigate latency.
- Provides service dependency visibility.
- Supports application troubleshooting.

## Conclusion

Amazon CloudWatch and AWS X-Ray improve the observability of Notely by providing logging, metrics and distributed tracing capabilities.

These services help developers understand application behavior and troubleshoot backend issues.

