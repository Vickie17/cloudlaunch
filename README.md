# ☁️ CloudLaunch — AWS Infrastructure Assessment

**CloudLaunch** project — a lightweight AWS-based infrastructure setup created by **Ugochukwu Ebere Victoria**, as part of the **AltSchool of Engineering - Third Semester Cloud Assessment**.

This project demonstrates fundamental AWS concepts including:
- Hosting static websites using **Amazon S3**
- Enforcing secure access controls via **IAM**
- Designing secure and scalable **VPC** network layouts
---

##  Task Overview

This assessment consists of **two major tasks**:

1. **Static Website Hosting using S3 & IAM**
2. **Virtual Private Cloud (VPC) Network Design**

---

##  Task 1: Static Website Hosting Using S3 + IAM

- Created an S3 bucket named `cloudlaunch-mysite-bucket`

![S3-buckets screenshot](/images/S3-buckets.PNG)
- Disabled Block Public Access to allow public reads
- Enabled static website hosting in the bucket

![static-webhosting-enabled screenshot](/images/static-webhosting-enable.PNG)
- Uploaded HTML/CSS/JS files for my static website

![static files uploaded screenshot](/images/static-files.PNG)
- Configured bucket policy to allow public access for static site hosting


### Bucket Policy
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cloudlaunch-mysite-bucket/*"
    }
  ]
}

```

- Configured **Cloudfront** for content distribution

### Static Site URL

> http://cloudlaunch-mysite-bucket.s3-website.eu-west-2.amazonaws.com

### CloudFront Distribution URL

> https://d33apujvquu51j.cloudfront.net

---

## Task 2: VPC Design for CloudLaunch

###  Objectives

- Create a secure and segmented VPC structure
- Plan for future scalability
- Restrict internet access to private subnets

### VPC Configuration
- **VPC Name** : `cloudlaunch-vpc`
- **CIDR Block** : `10.0.0.0/16`
 
![VPC screenshot](/images/vpc.PNG)
- **Internet Gateway** : `cloudlaunch-igw`
 
![Internet Gateway screenshot](/images/internet-gateway.PNG)


###  Subnets
- **Public Subnet** : `10.0.1.0/24` (for load balancers or future public-facing services)
- **Application Subnet** : `10.0.2.0/24` (for private app users)
- **Database Subnet** : `10.0.3.0/28` (for private RDS/database services)

![Subnets screenshot](/images/subnets.PNG)

###  Route Tables
- **Public Route Table** (`cloudlaunch-public-rt`):
    - Associated with `cloudlaunch-public-subnet`
    - Default route `0.0.0.0/0` points to `cloudlaunch-igw`
- **Private Route Tables** (`cloudlaunch-public-rt`):
    - `cloudlaunch-app-rt`: associated with with App subnet (no internet access)
    - `cloudlaunch-db-rt`: associated with with DB subnet (no internet access)

![Route Tables screenshot](/images/route-tables.PNG)
    

###  Security Groups
- **cloudlaunch-app-sg**
    - Allows **HTTP(80)** traffic within the VPC only
- **cloudlaunch-db-sg**
    - Allows **MySQL(3306)** traffic within only from App Subnet

![Security Groups screenshot](/images/security-groups.PNG)

---

## IAM Policy Document

Attached below is the JSON policy assigned to the IAM user `cloudlaunch-mysite-user1`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListAllBuckets",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": [
        "arn:aws:s3:::cloudlaunch-mysite-bucket",
        "arn:aws:s3:::cloudlaunch-mysite-private-bucket",
        "arn:aws:s3:::cloudlaunch-mysite-visible-only-bucket"
      ]
    },
    {
      "Sid": "ReadSiteBucket",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cloudlaunch-mysite-bucket/*"
    },
    {
      "Sid": "ReadWritePrivateBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::cloudlaunch-mysite-private-bucket/*"
    },
    {
      "Sid": "DescribeVPCResources",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeVpcs",
        "ec2:DescribeSubnets",
        "ec2:DescribeRouteTables",
        "ec2:DescribeInternetGateways",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    }
  ]
}

```

## NOTES
  - No paid AWS resources were provisioned (EC2, NAT, RDS, etc.)
  - All configurations adhere to AWS Free Tier
  - Cloudfront distribution was properly configured
  - S3 endpoint is guaranteed to serve the static website
  - VPC setup is documented and functional

## 👤 Author

- **Ugochukwu Ebere Victoria**
- Cloud Engineering Student @ Altschool Africa (Tinyuka 2024)
- GitHub: [https://github.com/Vickie17](https://github.com/Vickie17)
