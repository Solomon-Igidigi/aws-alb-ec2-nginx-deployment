# AWS Application Load Balancer with EC2 and Nginx

A hands-on AWS project demonstrating how to publish a web server running on an Ubuntu EC2 instance through an internet-facing Application Load Balancer (ALB), using a target group and security-group-based traffic controls.

> Completed as part of the KodeKloud 100 Days of AWS Challenge.

## Project objectives

- Launch an Ubuntu EC2 instance and run Nginx.
- Configure an Application Load Balancer to receive HTTP requests.
- Register the EC2 instance in an ALB target group.
- Restrict instance-level HTTP access to traffic originating from the ALB security group.
- Verify target health and reach the web server through the ALB DNS name.

## Architecture

```mermaid
flowchart LR
    U[Internet client] -->|HTTP :80| ALB[Internet-facing Application Load Balancer]
    ALB --> TG[Target group]
    TG -->|HTTP :80| EC2[Ubuntu EC2 instance]
    EC2 --> N[Nginx web server]
```

The ALB is the public entry point. It forwards requests to registered, healthy targets in its target group. The EC2 instance runs Nginx and receives application traffic from the ALB.

## AWS services and components

| Component | Purpose |
|---|---|
| Amazon EC2 | Hosts the Ubuntu web server |
| Application Load Balancer | Accepts and distributes incoming HTTP requests |
| Target group | Registers the EC2 instance and monitors its health |
| Security groups | Control inbound traffic to the ALB and EC2 instance |
| Ubuntu Linux | Operating system on the EC2 instance |
| Nginx | Serves the web page |

## Implementation

### 1. Configure security groups

The configuration uses separate security boundaries for the public load balancer and the web server:

- **ALB security group:** allows inbound HTTP traffic on port 80 from the internet.
- **EC2 security group (`nautilus-sg`):** allows inbound HTTP traffic on port 80 from the ALB security group.

Referencing the ALB security group as the source on the EC2 rule limits direct web traffic to requests coming through the load balancer.

### 2. Launch and configure the EC2 instance

Launched an Ubuntu EC2 instance named `nautilus-ec2`.

The instance User Data script installs Nginx, enables it to start at boot, and starts the service:

```bash
#!/bin/bash

apt update -y
apt install nginx -y

systemctl enable nginx
systemctl start nginx
```

The script is also available in [user-data.sh](user-data.sh).

### 3. Create and register the target group

Created the target group `nautilus-tg`, configured it to route HTTP traffic to the instance on port 80, and registered the EC2 instance.

The target group's health checks allow the load balancer to determine whether the registered web server is ready to receive traffic.

### 4. Create the Application Load Balancer

Created an internet-facing Application Load Balancer named `nautilus-alb` and associated it with the target group.

Configured an HTTP listener on port 80 to forward incoming requests to the target group.

### 5. Validate the deployment

Validation included:

- Confirming that the target group reported the EC2 instance as healthy.
- Confirming that Nginx was running on the EC2 instance.
- Opening the ALB DNS endpoint in a browser and confirming that the Nginx page was served.

## Evidence

### EC2 instance
![EC2 instance](ec2-instance.png)

### Healthy target group
![Target group health](target-group-healthy.png)

### Nginx page accessed through the ALB
![Nginx page through ALB](nginx-via-alb.png)

## Useful troubleshooting checks

If the target is unhealthy or the page cannot be reached, check the following:

1. **Target health:** inspect the target group's health status and reason.
2. **Security groups:** confirm that the ALB accepts inbound HTTP on port 80 and that the EC2 security group allows port 80 from the ALB security group.
3. **Nginx service:** connect to the instance and run:

   ```bash
   sudo systemctl status nginx
   ```

4. **User Data output:** inspect cloud-init logs if the installation did not complete:

   ```bash
   sudo tail -n 100 /var/log/cloud-init-output.log
   ```

5. **Listener and target group:** verify that the ALB listener forwards to the intended target group and that the registered instance uses the expected port.

## Security considerations and possible improvements

This exercise exposes the ALB over HTTP to demonstrate the routing path. For a production deployment, consider:

- Add an HTTPS listener using an AWS Certificate Manager (ACM) certificate.
- Redirect HTTP requests to HTTPS.
- Keep the EC2 instance private where the architecture permits, with controlled outbound access for updates.
- Use an Auto Scaling group with multiple instances across Availability Zones for resilience.
- Use CloudWatch metrics and alarms to monitor ALB and target health.
- Manage infrastructure with Terraform or AWS CloudFormation to make deployments repeatable.

## Skills demonstrated

- AWS EC2 and load balancing
- Application Load Balancer listeners and target groups
- Security-group traffic control
- Ubuntu Linux administration
- Nginx installation and service management
- EC2 User Data and basic bootstrap automation
- Health checks and deployment troubleshooting

## What I learned

This project helped me understand the request path from a public load balancer to a backend EC2 web server, how target groups use health checks, and why security groups should allow only the required traffic between infrastructure components.
