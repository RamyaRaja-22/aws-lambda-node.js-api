# Serverless AWS Lambda Project

A production-ready serverless backend application built using AWS Lambda.  
This project demonstrates how to build scalable, event-driven APIs without managing servers.

---

## Tech Stack

- AWS Lambda
- API Gateway
- Node.js
- CloudWatch
- AWS CLI
- Serverless Architecture

---

## Project Overview

This project implements a serverless API using AWS Lambda to process incoming requests.  
The Lambda function is triggered through API Gateway and logs are monitored via CloudWatch.

The system automatically scales based on traffic and eliminates infrastructure management.

---

##  Architecture

Client Request  
⬇  
API Gateway  
⬇  
AWS Lambda  
⬇  
CloudWatch Logs

---

## Project Structure
lambda-serverless-project/
│
├── src/
│ └── handler.js # Lambda function
│
├── package.json # Dependencies
├── template.yaml # Infrastructure configuration
├── .env # Environment variables
└── README.md
