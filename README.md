AWS High Availability Moodle Learning Management System

A highly available and scalable Moodle 4.5 deployment on AWS, built as a class project.

![Architecture](docs/architecture.png)

## Services used
VPC, EC2, Application Load Balancer, Auto Scaling, RDS MySQL, EFS, ElastiCache (Redis), Route 53, ACM

## How it works
- Users reach the Application Load Balancer in public subnets
- Moodle servers run in private subnets across 2 Availability Zones, managed by Auto Scaling (minimum 2 servers)
- EFS stores shared files, RDS stores the database, and Redis stores user sessions
- Security groups allow traffic only from the previous layer, so the database and servers are not reachable from the internet
- Route 53 and an ACM certificate provide the custom domain with HTTPS

## Build steps
1. Created a VPC with 2 public and 4 private subnets across 2 Availability Zones, plus an Internet Gateway and a NAT Gateway
2. Created 5 security groups: ALB, app, EFS, Redis and database
3. Created an RDS MySQL database in the private data subnets
4. Created an EFS file system with mount targets in both Availability Zones
5. Created an ElastiCache Redis cache in the private data subnets
6. Installed Moodle 4.5 on an EC2 server (Ubuntu 24.04, PHP 8.3), mounted EFS and connected RDS
7. Moved user sessions to Redis
8. Created an AMI, a launch template, a target group, an Application Load Balancer and an Auto Scaling group (minimum 2 servers)
9. Added a custom domain with Route 53, an ACM certificate and an HTTPS listener

## Failover test
Terminated one server while using the site. The site stayed up, the login session stayed active because of Redis, and Auto Scaling launched a replacement server.

## Problems I faced and fixes
- Ubuntu 26.04 comes with PHP 8.5, which Moodle 4.5 does not support. I used Ubuntu 24.04 (PHP 8.3).
- CloudFront was blocked by AWS new-account verification, so the load balancer is the entry point.
- Moodle generated `http://` links behind HTTPS. Setting the base URL correctly in `config.php` is a known improvement.

## Differences from the reference design
- RDS MySQL instead of Aurora, to reduce cost
- A single NAT Gateway, to reduce cost
- CloudFront was not used

## Future improvements
CloudFront with WAF, Terraform, Aurora, CI/CD

## Repository structure
- `docs/` architecture diagram
- `screenshots/` proof of each step
- `scripts/` commands used to set up the servers (no passwords)
