AWS EC2–S3 Integration with IAM Role & Lifecycle Policy

📌 Project Overview

This project demonstrates how to securely integrate an Amazon EC2 instance with Amazon S3 using IAM Roles, without hard-coding AWS credentials. It also includes implementing an S3 Lifecycle Policy to optimize storage costs.
The project follows AWS best practices for security, scalability, and cost management.

------------------------------------------------------------------------------

🏗️ Architecture Used

VPC with public and private subnets

EC2 Instance (Amazon Linux 2023)

IAM Role & Policy for secure access

Amazon S3 Bucket

S3 Lifecycle Policy

--------------------------------------------------------------------------------

🛠️ Services Used

Amazon EC2

Amazon S3

AWS IAM

Amazon VPC

AWS CLI

-----------------------------------------------------------------------------

⚙️ Project Implementation Steps

1️⃣ VPC Setup

Created a custom VPC

Configured public and private subnets

Associated route tables and internet gateway

2️⃣ EC2 Instance Launch

Launched an EC2 instance using Amazon Linux 2023

Placed instance in a public subnet

Configured Security Group for SSH access

Connected to EC2 via SSH

3️⃣ S3 Bucket Creation

Created an S3 bucket

Uploaded sample objects for testing

4️⃣ S3 Lifecycle Policy

Implemented lifecycle rules to:

Transition objects to lower-cost storage

Automatically expire old objects

Applied policy to all objects in the bucket

5️⃣ IAM Role & Policy

Created an IAM Role for EC2

Attached AmazonS3ReadOnlyAccess policy

Assigned IAM Role to EC2 instance

6️⃣ EC2 → S3 Access Verification

Installed and used AWS CLI

Verified access using:

aws s3 ls 

Confirmed access via IAM Role (no access keys used)

--------------------------------------------------------------

✅ Project Validation

The project is considered complete because:
✔ EC2 instance successfully connected
✔ IAM Role attached to EC2
✔ EC2 accessed S3 securely without credentials
✔ S3 lifecycle policy implemented
✔ AWS CLI verified access

---------------------------------------------------------------

🔐 Security Best Practices Followed

No AWS access keys stored on EC2

Used IAM Role with least-privilege access

Followed AWS recommended authentication (IMDS)

---------------------------------------------------------------

🧠 Key Learning Outcomes

Secure service-to-service communication in AWS

IAM Role usage instead of access keys

Cost optimization using S3 lifecycle policies

Real-world EC2 and S3 integration

------------------------------------------------------------------

📌 Future Enhancements

Upload/download files from EC2 to S3

Enable S3 versioning

Integrate Amazon RDS

Add CloudFront distribution

Implement Auto Scaling

-----------------------------------------------------------------
👤 Author

Dharani Boominathan
AWS Cloud Projects – Learning & Hands-On Practice
