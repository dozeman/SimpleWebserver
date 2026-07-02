Main.tf Description

Project Overview

This Terraform configuration provisions a complete AWS infrastructure for hosting a simple Apache web server. It automates the creation of the networking components, security settings, public IP address, and EC2 instance, ensuring the server is accessible over the internet using Infrastructure as Code (IaC).

1. Configure the AWS Provider
provider "aws" {
  region     = "us-east-1"
  access_key = "..."
  secret_key = "..."
}
Description

The provider block tells Terraform which cloud provider it should communicate with.

Since this project uses AWS, the AWS provider is specified along with the region where all resources will be created.

Key Concepts

Provider

A provider acts as the bridge between Terraform and a cloud platform. It exposes the APIs Terraform uses to create, modify, and delete cloud resources.

Region

AWS divides its infrastructure into geographic regions. Here the project uses us-east-1 (Northern Virginia), meaning every resource will be deployed there unless specified otherwise.

Best Practice: Never hardcode AWS credentials inside Terraform files. Store them securely using AWS CLI profiles, IAM Roles, or environment variables.

2. Create a Virtual Private Cloud (VPC)
resource "aws_vpc" "prod-vpc"
Description

A Virtual Private Cloud (VPC) is the private network where all AWS resources will reside.

Think of the VPC as your own isolated section of AWS where you control networking, IP addresses, routing, and security.

The CIDR block:

10.0.0.0/16

creates a network capable of supporting over 65,000 IP addresses.

3. Create an Internet Gateway
resource "aws_internet_gateway" "gw"
Description

An Internet Gateway allows resources inside the VPC to communicate with the public internet.

Without an Internet Gateway:

users cannot access the web server
the EC2 instance cannot download software updates
outbound internet traffic would fail

The gateway is attached directly to the VPC.

4. Create a Route Table
resource "aws_route_table"
Description

A route table determines where network traffic should be sent.

Two routes are created:

IPv4 Route
0.0.0.0/0

This represents all IPv4 addresses on the internet.

Traffic destined anywhere outside the VPC is forwarded to the Internet Gateway.

IPv6 Route
::/0

This represents all IPv6 addresses and performs the same function for IPv6 traffic.

5. Create a Subnet
resource "aws_subnet"
Description

A subnet is a smaller network carved out from the VPC.

The subnet uses:

10.0.1.0/24

which provides approximately 256 IP addresses (251 usable by AWS customers).

The subnet is created in the Availability Zone:

us-east-1a

An Availability Zone is an isolated data center within an AWS Region.

6. Associate the Subnet with the Route Table
resource "aws_route_table_association"
Description

Simply creating a route table isn't enough.

Terraform associates the subnet with the custom route table so that any resource inside this subnet follows those routing rules.

Without this association, the EC2 instance would use the VPC's default routing configuration instead.

7. Create a Security Group
resource "aws_security_group"
Description

A Security Group acts as a virtual firewall for AWS resources.

It controls:

what traffic is allowed into the server (Ingress)
what traffic is allowed out (Egress)

Unlike traditional firewalls, Security Groups are stateful, meaning if inbound traffic is allowed, the response traffic is automatically permitted.

Inbound Rules
HTTPS (Port 443)
from_port = 443
to_port   = 443

Allows secure encrypted web traffic.

HTTP (Port 80)
from_port = 80
to_port   = 80

Allows normal web traffic.

This enables users to visit the Apache website.

SSH (Port 22)
from_port = 22
to_port   = 22

Allows administrators to remotely connect to the Linux server using SSH.

Outbound Rules
ip_protocol = "-1"

The value -1 means all protocols.

The EC2 instance can communicate freely with the internet for software downloads, updates, and external services.

8. Create a Network Interface (Elastic Network Interface)
resource "aws_network_interface"
Description

A Network Interface (ENI) is the virtual network card attached to an EC2 instance.

Instead of letting AWS automatically create one, this project creates it manually.

Benefits include:

assigning a fixed private IP
attaching Security Groups
reusing the interface if needed

The interface receives the private IP:

10.0.1.50
9. Allocate an Elastic IP
resource "aws_eip"
Description

An Elastic IP is a static public IPv4 address.

Normally, when an EC2 instance stops and starts, AWS assigns a new public IP.

An Elastic IP remains constant until it is manually released.

The Elastic IP is associated with the network interface rather than directly with the EC2 instance, making it easier to move between instances if required.

10. Output the Public IP Address
output "server_public_ip"
Description

Outputs display useful information after Terraform finishes deploying infrastructure.

Here, Terraform prints the Elastic IP assigned to the web server, allowing you to quickly access the website without opening the AWS Console.

11. Create the EC2 Instance
resource "aws_instance"
Description

This resource launches the virtual machine that hosts the Apache web server.

Key configuration includes:

AMI
ami-0b6d9d3d33ba97d99

The Amazon Machine Image (AMI) acts as the operating system template used to launch the EC2 instance. In this case, it is an Ubuntu image.

Instance Type
t3.micro

Defines the CPU and memory allocated to the server.

The t3.micro instance is a burstable, low-cost option suitable for development, testing, and small web applications.

Key Pair
Main-Key

Provides the SSH key used to securely connect to the EC2 instance.

Primary Network Interface

Rather than allowing AWS to create a new network interface automatically, the instance attaches to the custom ENI created earlier. This ensures it uses the predefined private IP address and security group.

12. User Data Script
#!/bin/bash
Description

User Data is a startup script that runs automatically the first time the EC2 instance boots.

This script:

Updates the Ubuntu package repository.
Installs Apache2.
Starts the Apache web server.
Replaces the default web page with a custom message:
your very first web server

This automation eliminates the need to manually log in and configure the server after deployment.

Overall Workflow

This Terraform configuration follows a logical sequence to build a functional web server environment:

Configure the AWS provider.
Create a VPC to isolate the network.
Attach an Internet Gateway for internet access.
Create a custom route table and define internet routes.
Create a subnet within the VPC.
Associate the subnet with the route table.
Create a Security Group to control network traffic.
Create a Network Interface with a fixed private IP address.
Allocate and associate an Elastic IP for a permanent public address.
Launch an Ubuntu EC2 instance using the custom network interface.
Automatically install and start Apache using a User Data script.
Output the server's public IP so the web server can be accessed from a browser.
.gitignore Description
Purpose

The .gitignore file tells Git which files and directories should not be tracked or uploaded to a Git repository. This helps keep the repository clean, prevents sensitive information from being exposed, and avoids committing files that can be regenerated automatically.

Ignore the Terraform Working Directory
.terraform/

The .terraform directory is created automatically when you run terraform init.

It contains downloaded provider plugins, module dependencies, and cached files required by Terraform. Since these files can be recreated at any time, they should not be committed to version control.

Ignore Terraform State Files
*.tfstate
*.tfstate.*

Terraform state files record the current state of your infrastructure, including resource IDs, metadata, and configuration details.

Because state files may contain sensitive information such as resource attributes or secrets, they should be excluded from Git. Each environment can generate its own state file when Terraform is executed.

Ignore Crash Log Files
crash.log
crash.*.log

If Terraform encounters an unexpected error or crashes during execution, it generates crash log files containing diagnostic information.

These logs are intended for troubleshooting and are not needed in source control.

Ignore Variable Files
*.tfvars
*.tfvars.json

Terraform variable files (.tfvars) store values that are passed into Terraform configurations, such as AWS credentials, database passwords, API keys, or environment-specific settings.

Since these files often contain sensitive or environment-specific data, they should never be committed to a public or shared repository. Ignoring them helps protect secrets and allows each environment (development, testing, or production) to maintain its own configuration independently.