☁️ CloudFolio – AWS Serverless Portfolio Website

A personal portfolio website hosted on Amazon S3, secured with Amazon CloudFront HTTPS, and integrated with a serverless contact form using AWS Lambda, API Gateway, and DynamoDB.

🌐 Live Website

CloudFront HTTPS URL:
https://d1lmxgo9xopzp4.cloudfront.net

GitHub Repository:
https://github.com/Priya162005/CloudFolio

---

👩‍💻 Developer

Name: Priyadharshini D
Internship: SkillMe – Cloud Internship Program
Domain: Cloud Computing

🎯 Project Objective

The objective of this project is to gain practical experience in cloud computing by developing and deploying a personal portfolio website using AWS services.

The project demonstrates static website hosting, serverless backend development, database integration, secure access management, HTTPS configuration, and automated deployment using GitHub Actions.

🛠️ Technologies and AWS Services

- Amazon S3: Static website hosting and storage.
- Amazon CloudFront: Content delivery and HTTPS access.
- Amazon API Gateway: HTTP API endpoint for the contact form.
- AWS Lambda: Serverless backend processing.
- Amazon DynamoDB: Stores contact form submissions.
- AWS IAM: Access control and least-privilege permissions.
- Amazon CloudWatch: Lambda execution monitoring and logs.
- GitHub: Source code management.
- GitHub Actions: Automated website deployment.
- HTML, CSS and JavaScript: Frontend development.
- Python: Lambda backend development.

---

📅 Project Implementation – Four Weeks

Week 1 – Static Website Hosting with Amazon S3

- Created an Amazon S3 bucket.
- Configured static website hosting.
- Uploaded the portfolio website files.
- Configured the website's index document.
- Enabled website access.
- Created an AWS monthly budget alert.
- Published the project source code on GitHub.

Week 2 – Contact Form API with Lambda and API Gateway

- Created an AWS Lambda function.
- Created an API Gateway HTTP API.
- Configured the "POST /contact" route.
- Connected API Gateway with Lambda.
- Configured CORS.
- Integrated the contact form with the backend.
- Tested the API and verified successful responses.

Week 3 – DynamoDB Integration and IAM Security

- Created a DynamoDB table named "contact-messages".
- Configured Lambda to store contact form submissions.
- Added unique IDs and timestamps to submitted messages.
- Implemented input validation.
- Added email format validation.
- Configured error handling.
- Created an IAM least-privilege policy.
- Tested successful and invalid requests.
- Monitored Lambda execution using CloudWatch.

Week 4 – HTTPS, CloudFront and Automated Deployment

- Created an Amazon CloudFront distribution.
- Connected CloudFront to the S3 bucket using Origin Access Control.
- Configured the default root object as "index.html".
- Enabled HTTPS access through the CloudFront domain.
- Updated API Gateway CORS to allow the CloudFront website origin.
- Tested the contact form through the HTTPS website.
- Created a restricted IAM deployment user.
- Configured GitHub repository Actions secrets.
- Created a GitHub Actions workflow.
- Automated S3 synchronization and CloudFront cache invalidation.
- Verified successful deployment through GitHub Actions.

---

🏗️ AWS Architecture

flowchart TD
    A[User / Browser] --> B[Amazon CloudFront - HTTPS]
    B --> C[Amazon S3 - Static Website]

    A --> D[Amazon API Gateway - HTTP API]
    D --> E[AWS Lambda]
    E --> F[Amazon DynamoDB]

    G[GitHub Repository] --> H[GitHub Actions]
    H --> C
    H --> B

Architecture Explanation

1. Users access the portfolio through Amazon CloudFront using HTTPS.
2. CloudFront delivers the static website content stored in Amazon S3.
3. The contact form sends requests to Amazon API Gateway.
4. API Gateway invokes the AWS Lambda function.
5. Lambda validates the submitted information and stores valid messages in DynamoDB.
6. GitHub Actions automatically deploys website updates to S3 and invalidates the CloudFront cache whenever changes are pushed to the "main" branch.

---

📂 Project Structure

CloudFolio/
│
├── index.html
├── README.md
│
└── .github/
    └── workflows/
        └── deploy.yml

🚀 Automated Deployment

GitHub Actions is configured to deploy the website automatically.

Deployment process:

1. Make changes to the project files.
2. Commit and push the changes to the "main" branch.
3. GitHub Actions starts the deployment workflow.
4. AWS credentials are configured using GitHub repository secrets.
5. Website files are synchronized with the S3 bucket.
6. CloudFront cache invalidation is performed.
7. Updated content becomes available through the HTTPS website.

Required GitHub Actions secrets:

- "AWS_ACCESS_KEY_ID"
- "AWS_SECRET_ACCESS_KEY"
- "AWS_REGION"
- "S3_BUCKET"
- "CLOUDFRONT_DISTRIBUTION_ID"

Sensitive credentials are stored in GitHub Actions secrets and are not included in the source code.

🔐 Security and Access Management

- Configured IAM permissions following the least-privilege principle.
- Used a restricted IAM deployment user for automated deployment.
- Used CloudFront Origin Access Control for S3 access.
- Enabled HTTPS through CloudFront.
- Configured API Gateway CORS.
- Kept AWS credentials out of the GitHub repository.

📚 Learning Outcomes

- Understanding cloud computing fundamentals.
- Hosting static websites using Amazon S3.
- Configuring Amazon CloudFront and HTTPS.
- Developing serverless applications using AWS Lambda.
- Creating HTTP APIs using API Gateway.
- Integrating DynamoDB with Lambda.
- Implementing IAM least-privilege permissions.
- Validating user input and handling errors.
- Monitoring applications using CloudWatch.
- Automating deployments using GitHub Actions.
- Managing source code using GitHub.

🧹 Cleanup and Resource Management

After completing the internship and when the resources are no longer required, carefully clean up the AWS resources to avoid unexpected charges.

Resources to review and delete when safe:

- CloudFront distribution.
- API Gateway HTTP API.
- AWS Lambda function.
- DynamoDB table.
- Amazon S3 bucket and objects.
- IAM deployment user and access keys.
- Related IAM policies and roles, if no longer needed.

Check AWS Billing and Cost Management after cleanup.

Note: Do not delete active project resources before completing the internship requirements and submission.

---

⭐ Acknowledgement

This project was developed as part of the SkillMe Cloud Internship Program to gain hands-on experience with Amazon Web Services and serverless cloud architecture.

Thank you for visiting my CloudFolio project! ☁️
