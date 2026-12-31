# terraform-aws-web-platform
Building and automating AWS web infrastructure using Terraform, EC2, VPC, Linux, and Nginx. A hands-on Cloud &amp; DevOps engineering project.


# Terraform AWS Web Platform

A hands-on Cloud & DevOps project focused on building and automating web infrastructure on AWS using Terraform (Infrastructure as Code).

## Project Goal

Deploy a Linux-based web server on AWS, configure network infrastructure, and publish a web application accessible over the internet.

## Technologies

- **Terraform:** Infrastructure as Code
- **AWS:** Cloud infrastructure
- **EC2:** Virtual server
- **VPC:** Network infrastructure
- **Linux:** Server administration
- **Nginx:** Web server
- **Git & GitHub:** Version control

## Architecture

The planned infrastructure includes:

- Custom AWS VPC
- Public Subnet
- Internet Gateway
- Route Table
- Security Groups
- Amazon EC2 Instance
- Nginx Web Server

## Project Roadmap

- [ ] Configure Terraform AWS provider
- [ ] Create VPC and networking resources
- [ ] Configure Security Groups
- [ ] Provision EC2 instance
- [ ] Connect to EC2 using SSH
- [ ] Install and configure Nginx
- [ ] Deploy a sample web page
- [ ] Enable public HTTP access
- [ ] Configure Application Load Balancer
- [ ] Implement Auto Scaling
- [ ] Integrate Prometheus and Grafana monitoring

## Terraform Commands

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Destroy infrastructure:

```bash
terraform destroy
```

## Learning Objectives

- AWS infrastructure provisioning
- Terraform fundamentals and advanced concepts
- Cloud networking
- Linux server management
- Web server deployment
- Infrastructure automation
- Cloud & DevOps engineering practices

## Author

**Abdulkadir Tutar**

Cloud | DevOps | AWS | Terraform | Linux

---

*This project is continuously developed as part of my Cloud & DevOps engineering journey.*
