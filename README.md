# AWS Cloud Migration and WordPress Deployment

## Project Overview

This hands-on cloud migration project simulates the migration
of an on-premises MySQL database to AWS and the deployment
of a WordPress application using Infrastructure as Code
and configuration management.

## Technologies Used

- Amazon Web Services (AWS)
- Terraform
- Ansible
- Amazon EC2
- Amazon RDS (MySQL)
- Amazon S3
- Amazon VPC
- AWS IAM
- Amazon CloudWatch
- Apache, PHP and WordPress
- Linux, WSL and AWS CLI
- Git and GitHub

## Architecture

```mermaid
flowchart TD
    A[Local Workstation] --> B[Amazon S3]
    B --> C[Amazon EC2]
    C --> D[Amazon RDS MySQL]
    E[Terraform] --> F[AWS Infrastructure]
    G[Ansible] --> C
    H[Website Visitors] --> C
    I[IAM Role] -.-> C
    C --> J[CloudWatch]
    D --> J
```

## Project Implementation

1. Provisioned AWS infrastructure using Terraform.
2. Configured VPC, subnets, routing and security groups.
3. Configured IAM permissions for EC2 access to S3.
4. Uploaded the supplied MySQL backup to Amazon S3.
5. Downloaded the database backup to the EC2 instance.
6. Imported the SQL backup into Amazon RDS.
7. Configured the EC2 instance using Ansible.
8. Installed Apache, PHP and WordPress.
9. Connected WordPress to Amazon RDS.
10. Validated the application and database connectivity.

## Repository Structure

```text
AWS-WordPress-Migration/
├── terraform/
│   ├── provider.tf
│   ├── variables.tf
│   ├── networking.tf
│   ├── security.tf
│   ├── s3.tf
│   ├── iam.tf
│   ├── ec2.tf
│   ├── rds.tf
│   ├── cloudwatch.tf
│   └── outputs.tf
├── ansible/
│   ├── playbook.yml
│   └── wp-config.php.j2
├── .gitignore
└── README.md
```

## Project Results

- Successfully provisioned AWS infrastructure.
- Successfully imported 15 employee records into Amazon RDS.
- Completed Ansible deployment with zero failed tasks.
- Successfully deployed and accessed WordPress.
- Configured CloudWatch monitoring.
- Validated database and application connectivity.

## Security Considerations

- Blocked public access to the S3 bucket.
- Used an EC2 IAM role for S3 access.
- Restricted RDS connectivity through security groups.
- Excluded credentials, private keys, Terraform state and
  sensitive configuration files from version control.

Account-specific configuration files must be supplied locally
before reproducing this deployment.

## Future Improvements

- Implement HTTPS and custom DNS.
- Use AWS Secrets Manager for database credentials.
- Introduce an Application Load Balancer and Auto Scaling.
- Implement automated backups and disaster recovery.
- Introduce CI/CD automation.

## Author

Samuel Irubor

AWS Cloud and DevOps Engineering Portfolio

Completed: December 2026

## Project Scope

Guided hands-on training project demonstrating cloud migration,
infrastructure provisioning, database restoration and
configuration management.

## Project Documentation

[Comprehensive Technical Project Report (PDF)](docs/AWS_Migration_Portfolio_Report.pdf)

The report includes infrastructure architecture, system
architecture, implementation details, troubleshooting
records, security considerations and deployment screenshots.