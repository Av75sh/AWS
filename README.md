# AWS Static Website Hosting using S3 and CloudFront

## Project Overview

This project demonstrates how to deploy a static website on AWS using Amazon S3 for storage and CloudFront as a global Content Delivery Network (CDN).
The website files (HTML, CSS, JavaScript) are hosted in an S3 bucket and distributed globally through CloudFront for improved performance, caching, and low latency.

This setup represents a common cloud architecture used in production environments for hosting static web applications.

---

## Architecture

User Request
↓
CloudFront CDN
↓
S3 Bucket (Static Website Hosting)
↓
HTML / CSS / JavaScript Files

---

## AWS Services Used

* Amazon S3 – Static website hosting
* Amazon CloudFront – Global CDN for content delivery
* AWS IAM – Access and security management

---

## Project Structure

```
aws-s3-cloudfront-static-website/
│
├── website/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── screenshots/
│   ├── s3-bucket.png
│   ├── cloudfront-distribution.png
│   └── website-live.png
│
└── README.md
```

---

## Deployment Steps

### 1. Create an S3 Bucket

1. Open AWS Console
2. Navigate to Amazon S3
3. Create a new bucket
4. Disable "Block all public access"
5. Upload website files

---

### 2. Enable Static Website Hosting

Go to bucket properties and enable static website hosting.

Configuration:

```
Index document: index.html
Error document: index.html
```

---

### 3. Configure Bucket Policy

Apply the following bucket policy to allow public read access.

```
{
 "Version":"2012-10-17",
 "Statement":[{
   "Effect":"Allow",
   "Principal":"*",
   "Action":["s3:GetObject"],
   "Resource":["arn:aws:s3:::YOUR_BUCKET_NAME/*"]
 }]
}
```

---

### 4. Create CloudFront Distribution

1. Open CloudFront in AWS Console
2. Create a new distribution
3. Select the S3 bucket as the origin
4. Set the default root object:

```
index.html
```

CloudFront will generate a domain such as:

```
https://dxxxxx.cloudfront.net
```

---

## Screenshots

Screenshots demonstrating the deployment process are available in the `screenshots` folder.

Examples:

* S3 Bucket configuration
* Static website hosting enabled
* CloudFront distribution setup
* Live website preview

---

## Skills Demonstrated

* Cloud deployment using AWS
* Static website hosting
* Content Delivery Networks (CDN)
* AWS infrastructure configuration
* Cloud architecture design

---

## Possible Improvements

Future enhancements for this project:

* Add a custom domain using Route 53
* Enable HTTPS with SSL certificate
* Implement CI/CD deployment pipeline
* Add caching optimization and versioning

---

## Author

Avinash
Full Stack Developer

---

## License

This project is for educational and demonstration purposes.
