# Farmer Market Information System

This is a cloud-based system designed to provide farmers with real-time market prices for different crops. The system is built to support both web users (administrators) and SMS users (farmers in remote areas), ensuring accessibility even in low-connectivity environments.

---

## 📌 Project Overview

The Farmer Market Information System (FMSI) enables:

- Farmers to query crop prices via SMS
- Administrators to manage and update prices through a web dashboard
- Real-time data retrieval from a centralized database

The system leverages AWS serverless services to ensure scalability, high availability, and cost efficiency.

---

## 🎯 Objectives

- Provide **accessible market information** to farmers
- Support **low-bandwidth communication (SMS)**
- Ensure **secure admin access**
- Build a **scalable and cost-effective cloud solution**

---

## 🏗️ System Architecture

The system is composed of two main access channels:

### 1. Web Access (Admin Dashboard)
- Hosted on Amazon S3
- Delivered via CloudFront
- Secured using Amazon Cognito

### 2. SMS Access (Farmers)
- Farmers send SMS requests via Twilio
- Requests are processed through API Gateway and AWS Lambda
- Data is retrieved from DynamoDB and sent back via SMS

---

## ⚙️ How the System Works

### Web Flow (Admin)

1. Admin logs in via Cognito authentication
2. Accesses the dashboard hosted on S3
3. Submits crop price updates
4. API Gateway sends request to Lambda
5. Lambda stores data in DynamoDB

---

### SMS Flow (Farmer)

1. Farmer sends SMS (e.g. "maize")
2. Twilio forwards request to API Gateway
3. Lambda processes the request
4. DynamoDB is queried for latest prices
5. Response is sent back via Twilio SMS

---

## 🛠️ Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Authentication:** Amazon Cognito
- **Hosting:** Amazon S3 + CloudFront
- **API Layer:** API Gateway
- **Compute:** AWS Lambda
- **Database:** DynamoDB
- **Messaging:** Twilio SMS
- **DNS:** Route 53
- **Infrastructure:** Terraform

---

## 🔐 Security Design

- S3 bucket is private (Block Public Access enabled)
- CloudFront uses Origin Access Control (OAC)
- Admin authentication via JWT (Cognito)
- API Gateway acts as a secure interface to backend services

---

## 🚀 Deployment Summary

The system is deployed using:

1. **S3** for static frontend hosting  
2. **CloudFront** for content delivery  
3. **Route 53** for domain management  
4. **API Gateway + Lambda** for backend processing  
5. **DynamoDB** for data storage  

Infrastructure can be provisioned using Terraform.

---

## 🐛 Key Challenges & Solutions

### Issue: S3 Access Denied
- Cause: Bucket made private
- Solution: Configured CloudFront with OAC

---

### Issue: CloudFront Access Denied
- Cause: Origin set to Public
- Solution: Switched to Origin Access Control

---

### Issue: Wrong S3 Endpoint
- Cause: Using website endpoint
- Solution: Switched to S3 REST endpoint

---

### Issue: Default Page Not Loading
- Cause: Missing default root object
- Solution: Set `index.html` in CloudFront

---

### Issue: Lambda Dependency Errors
- Cause: Missing Twilio package
- Solution: Removed dependency or packaged correctly

---

## 📈 Future Enhancements

- Add AWS WAF for enhanced security
- Implement analytics dashboard
- Add multilingual SMS support
- Improve frontend UI/UX

---

## 👤 Author

Tanaka  
Aspiring AWS Solutions Architect

---

## 📖 Summary

This project demonstrates the design and implementation of a **serverless, multi-channel system** that integrates web and SMS communication using AWS services. It highlights real-world problem-solving, cloud security practices, and scalable architecture design.
