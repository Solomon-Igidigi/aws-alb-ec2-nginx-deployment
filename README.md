# aws-alb-ec2-nginx-deployment
Load Balancing EC2 Instances with Application Load Balancer

# AWS Application Load Balancer with EC2 and Nginx

## Overview

This project was completed as part of KodeKloud's 100 Days of AWS Challenge.

The objective was to deploy an Ubuntu EC2 instance running Nginx and make it accessible through an AWS Application Load Balancer (ALB).

## Architecture

Internet → Application Load Balancer → Target Group → EC2 Instance (Nginx)

## Services Used

* Amazon EC2
* Application Load Balancer (ALB)
* Target Groups
* Security Groups
* Ubuntu Linux
* Nginx

## Implementation Steps

### 1. Created Security Group

Created a security group named `nautilus-sg` and configured inbound HTTP access from the ALB security group.

### 2. Launched EC2 Instance

Created an Ubuntu EC2 instance named `nautilus-ec2`.

### 3. Automated Nginx Installation

Configured EC2 User Data to:

* Install Nginx
* Enable Nginx service
* Start Nginx automatically

### 4. Created Target Group

Created a target group named `nautilus-tg` and registered the EC2 instance.

### 5. Created Application Load Balancer

Created an internet-facing ALB named `nautilus-alb` and associated it with the target group.

### 6. Configured Security

* Allowed HTTP traffic from the internet to the ALB.
* Allowed traffic from the ALB to the EC2 instance on port 80.

### 7. Validation

Verified that:

* Target group health checks passed.
* Nginx was running successfully.
* Application was accessible through the ALB DNS endpoint.

## Skills Demonstrated

* AWS EC2
* Application Load Balancer
* Target Groups
* Security Groups
* Linux Administration
* Nginx
* Infrastructure Automation
* Cloud Networking
* Troubleshooting
