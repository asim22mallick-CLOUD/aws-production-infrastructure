# Production-Style AWS Infrastructure Deployment

## Overview

Designed and deployed a production-style AWS infrastructure from scratch, focusing on security, scalability, high availability, and reliable application delivery.

## Architecture

![AWS Architecture Diagram](architecture-diagram.png)

## AWS Services

VPC • EC2 • IAM • ALB • Auto Scaling • RDS • Route 53 • CloudWatch • SNS

## What I Built

- Designed a custom VPC with public and private subnets, route tables, Internet Gateway, NAT Gateway, and Security Groups.
- Deployed EC2-based application infrastructure behind an Application Load Balancer with Auto Scaling.
- Provisioned Amazon RDS in private subnets and configured secure application-to-database communication.
- Configured Route 53 for DNS management and CloudWatch/SNS for monitoring and notifications.
- Manually validated connectivity, load balancing, Auto Scaling, security controls, and failure recovery.

## Testing

- Verified ALB health checks and traffic distribution.
- Tested EC2 instance replacement through Auto Scaling.
- Validated network isolation and monitoring/notification workflows.

## Screenshots

Selected AWS Console screenshots demonstrating the infrastructure and testing.
