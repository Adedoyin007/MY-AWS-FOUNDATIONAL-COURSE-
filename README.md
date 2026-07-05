# MY-AWS-FOUNDATIONAL-COURSE-
At HautHub in Epe Lagos, Nigeria, I went through a rigorous training and this is my capstone project results 


🚀 CloudLaunch AWS Foundations Capstone Project

From Ubuntu Linux Administration to Highly Available AWS Infrastructure

<div align="center">

☁️ My AWS Cloud Learning Journey

CloudLaunch Mini Capstone Project Portfolio

By Emmanuel Adedoyin

</div>

⸻

📖 Introduction

This repository documents my practical journey through AWS Cloud Foundations, beginning with Ubuntu Linux administration and progressing to the deployment of a highly available, scalable, and secure AWS infrastructure.

Throughout this learning journey, I gained hands-on experience with Linux server administration, AWS security, networking, storage, databases, load balancing, and high availability architectures.

The primary objective of this capstone project was to transform a traditional single-server web application into a modern cloud-native architecture capable of handling failures, scaling automatically, and maintaining high availability.

⸻

🎓 AWS Training & Certification

AWS Cloud Practitioner Essentials

Provider: AWS Training & Certification

Completed: May 25, 2026

Awarded To: Emmanuel Adedoyin

This certification introduced me to:

* Cloud Computing Fundamentals
* AWS Global Infrastructure
* Shared Responsibility Model
* AWS Security Best Practices
* AWS Pricing and Billing
* Cloud Architecture Principles
* High Availability Concepts
* AWS Core Services

⸻

🐧 Phase 1: Learning Ubuntu Linux Fundamentals

My cloud journey began by learning Linux administration using Ubuntu Linux.

Skills Acquired

Linux Navigation

pwd
ls
cd
mkdir
rm
cp
mv
touch
cat
find

User and Permission Management

sudo
chmod
chown
useradd
usermod
passwd
groupadd

Package Management

sudo apt update
sudo apt upgrade
sudo apt install
apt list --installed

Process and Service Management

ps
top
systemctl
service
journalctl

Networking Commands

ping
curl
wget
ip addr
ss
netstat

⸻

☁️ Phase 2: Understanding Cloud Computing

Before deploying infrastructure, I studied the core principles of cloud computing.

Concepts Learned

* Infrastructure as a Service (IaaS)
* Platform as a Service (PaaS)
* Software as a Service (SaaS)
* AWS Regions
* Availability Zones
* Edge Locations
* High Availability
* Fault Tolerance
* Scalability
* Elasticity
* Shared Responsibility Model

⸻

🖥️ Phase 3: Linux Server Administration on AWS EC2

After learning Linux fundamentals, I deployed Ubuntu servers using Amazon EC2.

Tasks Completed

EC2 Deployment

* Launched Ubuntu EC2 instances
* Configured SSH access
* Managed security groups
* Configured storage volumes

Linux Administration

I created:

* User: developer
* Group: webadmins

I also configured:

/opt/cloudlaunch

directory permissions and ownership.

Web Server Deployment

I installed and configured Nginx:

sudo apt update
sudo apt install nginx
sudo systemctl start nginx
sudo systemctl enable nginx

Website Deployment

I successfully:

* Configured the web server
* Hosted a custom web page
* Managed Linux services
* Tested browser accessibility

⸻

🔐 Phase 4: AWS Identity and Access Management (IAM)

Security became one of the most important aspects of my cloud journey.

Implemented Features

IAM Users

* Created IAM users
* Managed user credentials

IAM Groups

* Created IAM groups
* Assigned permissions

IAM Policies

* Created upload-only Amazon S3 policies
* Applied permission restrictions

Principle of Least Privilege

I learned how to provide users with only the permissions required to perform their assigned tasks, reducing potential security risks.

⸻

📦 Phase 5: Amazon Simple Storage Service (S3)

I learned how AWS provides scalable object storage using Amazon S3.

Tasks Completed

S3 Bucket Creation

I created S3 buckets and configured:

* Bucket naming
* Permissions
* Security settings

File Uploads

I uploaded:

* Profile images
* PDF documents
* Company logos
* Website assets

Versioning

I enabled S3 versioning to:

* Protect against accidental deletion
* Maintain file history
* Improve data durability

⸻

🌐 Phase 6: AWS Networking and Virtual Private Cloud (VPC)

Networking was one of the most challenging and rewarding sections of my learning journey.

Custom VPC Architecture

I designed and configured:

Virtual Private Cloud

* Custom VPC

Subnets

* 2 Public Subnets
* 2 Private Subnets

Internet Connectivity

* Internet Gateway

Routing

* Route Tables
* Subnet Associations

Security

* Security Groups
* Network ACLs

⸻

🏗️ Cloud Architecture Overview

                    Internet
                        │
                ┌───────────────┐
                │ Load Balancer │
                └──────┬────────┘
                       │
         ┌─────────────┴─────────────┐
         │                           │
   ┌──────────────┐           ┌──────────────┐
   │   EC2 (AZ1)  │           │   EC2 (AZ2)  │
   └──────┬───────┘           └──────┬───────┘
          │                           │
          └─────────────┬─────────────┘
                        │
                ┌──────────────┐
                │     RDS      │
                │ (Private DB) │
                └──────────────┘
                ┌──────────────┐
                │      S3      │
                └──────────────┘

⸻

⚖️ Phase 7: High Availability with Load Balancer and Auto Scaling

This phase introduced concepts of scalability and fault tolerance.

Application Load Balancer

I successfully configured:

* Application Load Balancer
* Listeners
* Target Groups
* Health Checks

Result

Traffic was automatically distributed across multiple EC2 instances.

⸻

Auto Scaling Groups

I configured:

Launch Template

* AMI
* Instance Type
* Security Group
* User Data

Auto Scaling Configuration

Setting	Value
Minimum Capacity	2
Desired Capacity	2
Maximum Capacity	4

Benefits

* Automatic scaling
* High availability
* Fault tolerance
* Improved performance

⸻

🗄️ Phase 8: Amazon Relational Database Service (RDS)

My final foundational project involved deploying managed databases.

Amazon RDS Deployment

I successfully:

* Created a MySQL RDS instance
* Configured database storage
* Created database credentials
* Connected using MySQL client

Security Implementation

* RDS deployed inside private subnet
* Public access disabled
* Security Groups restricted access
* Database accessible only from EC2 instances

⸻

🔐 Security Best Practices Implemented

Throughout this project, I implemented several cloud security principles:

✅ Principle of Least Privilege

✅ Private Database Deployment

✅ Security Group Restrictions

✅ Network Isolation

✅ IAM Access Control

✅ Restricted Database Access

✅ Sensitive Services Hidden From Public Internet

⸻

📊 CloudLaunch Mini Capstone Assessment Results

Category	Score
Linux Administration	15/15
IAM	9/10
Amazon S3	10/10
VPC & Networking	9/15
ALB + Auto Scaling	29/30
Amazon RDS	6/10
Documentation	10/10
ALB Verification	20/20

⸻

🏆 Final Result

Total Score

108 / 120

Percentage

90%

Grade

A

⸻

📚 Challenges Encountered

During this project, I encountered several challenges:

* Understanding Linux administration
* Configuring IAM permissions
* Designing VPC architectures
* Understanding CIDR notation
* Configuring route tables
* Implementing private subnets
* Troubleshooting security groups
* Configuring Auto Scaling
* Deploying secure RDS databases

Each challenge significantly improved my troubleshooting and cloud engineering skills.

⸻

💡 Key Lessons Learned

This project taught me that:

* Linux administration forms the foundation of cloud engineering.
* Security should always follow the Principle of Least Privilege.
* Networking architecture is critical for cloud security.
* High availability improves application reliability.
* Auto Scaling improves both performance and cost efficiency.
* Databases should be isolated inside private networks.
* Documentation is an essential engineering skill.

⸻

🛠️ Technologies Used

* Ubuntu Linux
* AWS EC2
* AWS IAM
* Amazon S3
* AWS VPC
* Security Groups
* Network ACLs
* Route Tables
* Internet Gateway
* Application Load Balancer
* Auto Scaling Groups
* Launch Templates
* Amazon RDS
* MySQL
* Nginx
* SSH

⸻

🚀 Future Learning Goals

My next objectives include:

* AWS Certified Cloud Practitioner
* AWS Solutions Architect Associate
* Docker
* Kubernetes
* Terraform
* Infrastructure as Code (IaC)
* GitHub Actions
* CI/CD Pipelines
* Serverless Computing
* Cloud Security Engineering

⸻

🙏 Final Reflection

My AWS Cloud Foundations journey transformed my understanding of cloud computing. I progressed from learning basic Ubuntu Linux commands to designing and deploying secure, scalable, and highly available cloud infrastructure using AWS services.

Achieving a 90% score (Grade A) demonstrates not only technical competence but also persistence, problem-solving ability, and a commitment to continuous learning.

This repository represents the foundation of my journey toward becoming a professional cloud engineer.

⸻

<div align="center">

⭐ Thank You For Visiting My Cloud Portfolio

“Cloud engineering is not just about deploying resources—it’s about designing secure, scalable, and reliable systems.”

</div>
