
🌐 CloudFolio – Personal Portfolio Website

📌 About the Project

CloudFolio is a personal portfolio website developed as part of the SkillMe Cloud Internship Program.

This website showcases my profile, technical skills, projects, education, and contact information.

The website is hosted using Amazon Web Services (AWS) S3 Static Website Hosting and includes a serverless contact form backend.

🚀 Technologies Used

- HTML5
- CSS3
- JavaScript
- Python
- Amazon Web Services (AWS)

✨ Features

- Modern and clean user interface
- Responsive website design
- Home section
- About Me section
- Technical Skills section
- Projects section
- Education section
- Contact section
- Serverless contact form integration
- Contact message storage using DynamoDB
- Input validation and error handling

☁️ AWS Services Used

- Amazon S3: Static website hosting
- AWS Budgets: Monthly cost monitoring and email alerts
- Amazon API Gateway: Receives contact form submissions through an HTTP API
- AWS Lambda: Processes contact form data using Python
- Amazon DynamoDB: Stores contact form messages
- AWS IAM: Provides least-privilege permissions for Lambda
- Amazon CloudWatch: Monitors Lambda execution logs

📬 Serverless Contact Form

The contact form is connected to AWS Lambda through Amazon API Gateway.

🔄 Data Flow

1. User submits the contact form on the portfolio website.
2. API Gateway receives the POST request.
3. AWS Lambda processes and validates the submitted data.
4. Valid messages are stored in the DynamoDB table named "contact-messages".
5. Lambda returns a success or error response to the website.

🗄️ DynamoDB Integration

Each contact message is stored with the following attributes:

- "id" – Unique message ID
- "name" – Sender's name
- "email" – Sender's email address
- "message" – Contact message
- "createdAt" – Message submission timestamp

🔐 IAM Least-Privilege Access

Configured an IAM policy that allows the Lambda execution role to perform only the "dynamodb:PutItem" action on the "contact-messages" table.

🧪 Validation and Error Handling

- All fields are required.
- Email format is validated.
- Messages longer than 1000 characters are rejected.
- Invalid input returns HTTP 400.
- Database or request failures return a friendly HTTP 500 response.

✅ Testing Results

- Valid submission – HTTP 200
- Invalid email – HTTP 400
- Empty required fields – HTTP 400
- Database permission failure – HTTP 500

🔗 Live Website

🌍 "Visit My Portfolio" (http://priya-static-website-2026-81800.s3-website.eu-north-1.amazonaws.com/)

📂 Project Structure

CloudFolio/
│
├── index.html
└── README.md

👩‍💻 Developer

Priyadharshini D

🎓 Internship Program

SkillMe – Cloud Internship Program

Domain: Cloud Computing

🎯 Project Objective

The objective of this project is to understand cloud computing fundamentals and gain practical experience in building and deploying a personal portfolio website using AWS services and serverless architecture.

📚 Learning Outcomes

- Understanding AWS S3 static website hosting
- Creating and configuring an S3 bucket
- Hosting a static website
- Configuring public read access
- Setting up AWS Budget alerts
- Building a serverless backend using AWS Lambda
- Creating an HTTP API using API Gateway
- Storing contact messages in DynamoDB
- Implementing IAM least-privilege access
- Validating user input and handling errors
- Monitoring Lambda execution using CloudWatch
- Managing project files using GitHub

---

⭐ Thank you for visiting my CloudFolio project!
