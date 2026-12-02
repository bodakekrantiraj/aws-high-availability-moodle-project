# Scalable Moodle LMS on AWS

A highly available and scalable Moodle 4.5 deployment on AWS, built as a class project.

![Architecture](docs/architecture.png)

## Services used
VPC, EC2, Application Load Balancer, Auto Scaling, RDS MySQL, EFS, ElastiCache (Redis), Route 53, ACM

## How it works
- Users reach the Application Load Balancer (public subnets)
- Moodle servers run in private subnets across 2 Availability Zones with Auto Scaling
- EFS stores shared files, RDS stores the database, Redis stores sessions
- Security groups allow traffic only from the previous layer

## Build steps
### 1. Network
![VPC](screenshots/01-vpc.png)

### 2. Security groups
![Security groups](screenshots/02-security-groups.png)

(continue the same way: RDS, EFS, Redis, AMI, ALB, Auto Scaling, failover test, domain and HTTPS)

## Failover test
Terminated one server while using the site. The site stayed up and Auto Scaling launched a replacement.

## Problems I faced and fixes
- Ubuntu 26.04 had PHP 8.5, which Moodle 4.5 does not support, so I used Ubuntu 24.04
- CloudFront was blocked by AWS account verification, so the ALB is the entry point
- Moodle used http links behind HTTPS, which is a known improvement for later

## Future improvements
CloudFront + WAF, Terraform, Aurora, CI/CD
