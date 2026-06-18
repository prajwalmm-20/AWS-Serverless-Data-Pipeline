# AWS Serverless Data Pipeline

## Project Overview

This project demonstrates a serverless data processing pipeline using AWS services. When a file is uploaded to Amazon S3, an AWS Lambda function is automatically triggered. The Lambda function extracts metadata from the uploaded file and stores it in a DynamoDB table. CloudWatch Logs are used to monitor execution and troubleshoot issues.

## AWS Services Used

- Amazon S3
- AWS Lambda
- Amazon DynamoDB
- Amazon CloudWatch
- AWS IAM

## Architecture

![Architecture](architecture.png)

## Workflow

1. Upload a file to S3.
2. S3 triggers the Lambda function.
3. Lambda extracts metadata:
   - File Name
   - File Size
   - Bucket Name
   - Upload Time
4. Metadata is stored in DynamoDB.
5. Execution logs are recorded in CloudWatch.

## Screenshots

### S3 Bucket

![S3-Bucket](screenshots/01-S3-Bucket.png)

### Lambda Function

![Lambda-Function](screenshots/02-Lambda-Function.png)

### Lambda Code

![Lambda-Code](screenshots/03-Lambda-Code.png)

### Lambda Trigger

![Lambda-Trigger](screenshots/04-Lambda-Trigger.png)

### CloudWatch Logs

![CloudWatch-Logs](screenshots/05-CloudWatch-Logs.png)

### DynamoDB Output

![DynamoDB-Output](screenshots/06-DynamoDB-Output.png)

## Results

The serverless data pipeline successfully processed uploaded files. AWS Lambda automatically extracted file metadata and stored it in DynamoDB. CloudWatch logs confirmed successful execution, demonstrating an event-driven serverless architecture.

## Author

Prajwal MM