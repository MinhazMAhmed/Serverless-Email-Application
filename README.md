A serverless cloud-based email marketing system that allows users to send, schedule, and track bulk emails using AWS services. Built with scalability, automation, and cost-efficiency in mind.

Overview:
This project demonstrates how to build a serverless email marketing solution using AWS.
The system allows marketing teams to:
Upload email lists
Send campaign emails using AWS SES
Track delivery metrics using Amazon SNS and DynamoDB
Automate workflows with AWS Lambda and Step Functions

Features:
Create and manage email campaigns
Send bulk personalized emails via AWS SES
Serverless — no need to manage servers
Store email templates in S3
Event-driven tracking (bounces, opens, clicks)
Secure with AWS IAM roles and API Gateway authorizers
Cost-effective and scalable

Architecture:
AWS Services Used:
Amazon SES – Email sending and tracking
AWS Lambda – Backend functions
Amazon S3 – Store templates and static assets
AWS SNS – Delivery notifications
CloudWatch – Monitoring and logs
