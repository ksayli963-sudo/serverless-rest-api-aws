# Serverless REST API Architecture using AWS and Python 

## Project Overview

This project demonstrates the development of a scalable and serverless REST API architecture on AWS using Python and core AWS serverless services.

The application was designed to handle CRUD (Create, Read, Update, Delete) operations efficiently while minimizing server management overhead through AWS Lambda and API Gateway integration.

The architecture follows modern cloud-native practices with secure IAM-based access control and highly scalable NoSQL database integration using DynamoDB.

---

# AWS Services Used

| Service     | Purpose                                     |
| ----------- | ------------------------------------------- |
| AWS Lambda  | Serverless compute for API logic            |
| API Gateway | REST API creation and management            |
| DynamoDB    | NoSQL database for storing application data |
| IAM         | Secure access and permission management     |
| CloudWatch  | Monitoring and logging                      |

---

# Key Features

 Fully serverless architecture
 REST API implementation
 CRUD operations using Python
 Scalable NoSQL database integration
 Minimal infrastructure management
 Secure IAM-based permissions
 Event-driven cloud-native design

---

# Architecture Overview

```text
            Client Request
                  │
                  ▼
            API Gateway
                  │
                  ▼
             AWS Lambda
             (Python API)
                  │
                  ▼
              DynamoDB
```

---

# Technologies Used

## Backend

* Python

## Cloud Services

* AWS Lambda
* API Gateway
* DynamoDB
* IAM
* CloudWatch

---

# Implementation Steps

## 1. API Gateway Setup

* Created REST API endpoints
* Configured HTTP methods
* Integrated API Gateway with Lambda

---

## 2. Lambda Function Development

* Developed Python-based Lambda functions
* Implemented CRUD operations
* Handled request and response processing

---

## 3. DynamoDB Integration

* Created DynamoDB tables
* Stored and managed application data
* Integrated Lambda with DynamoDB

---

## 4. IAM Configuration

* Created IAM roles and policies
* Enabled secure service-to-service communication
* Assigned least-privilege permissions

---

# CRUD Operations Implemented

| Operation | Description             |
| --------- | ----------------------- |
| Create    | Add new records         |
| Read      | Retrieve records        |
| Update    | Modify existing records |
| Delete    | Remove records          |

---

# Security Best Practices

* IAM-based permission management
* Least privilege access control
* Secure API integration
* Controlled Lambda execution permissions

---

# Learning Outcomes

Through this project, I learned:

* Serverless architecture concepts
* REST API development on AWS
* AWS Lambda function deployment
* API Gateway integration
* DynamoDB database operations
* IAM role and policy management

---

# Future Improvements

* Add JWT authentication
* Implement API throttling
* Add CloudWatch alarms and monitoring
* Deploy using Infrastructure as Code (Terraform)
* Integrate CI/CD pipeline

---

# Conclusion

This project provided hands-on experience in building scalable and serverless cloud-native applications using AWS services. It strengthened understanding of event-driven architecture, API development, and secure serverless deployments.

---

# Author

**Sayali Sanjay Kambale**
AWS & Cloud Enthusiast 
