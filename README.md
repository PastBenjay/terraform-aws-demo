# Terraform AWS Infrastructure Automation

This project demonstrates Infrastructure as Code (IaC) using Terraform to automate the provisioning of AWS cloud infrastructure resources.

The infrastructure includes:
- AWS EC2 Instance
- AWS S3 Bucket

The goal of this project is to understand how Terraform can be used to create repeatable, scalable, and automated cloud infrastructure deployments.

---

## Technologies Used

- Terraform
- AWS EC2
- AWS S3
- AWS CLI

---

## Project Structure

```bash
.
├── main.tf
├── README.md
```

---

## Infrastructure Provisioned

### EC2 Instance
A lightweight EC2 instance was provisioned automatically using Terraform.

### S3 Bucket
An S3 bucket was created for cloud storage and infrastructure testing purposes.

---

## Terraform Configuration

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "benjamin-cloud-demo-001"
}

resource "aws_instance" "my_ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t3.micro"

  tags = {
    Name = "TerraformEC2"
  }
}
```

---

## Prerequisites

Before running this project, ensure the following are installed:

- Terraform
- AWS CLI
- AWS account with configured credentials

---

## Configure AWS Credentials

```bash
aws configure
```

---

## Terraform Commands

### Initialize Terraform

```bash
terraform init
```

### Preview Infrastructure Changes

```bash
terraform plan
```

### Apply Infrastructure

```bash
terraform apply
```

### Destroy Infrastructure

```bash
terraform destroy
```

---

## Learning Outcomes

Through this project, I learned:

- Infrastructure as Code concepts
- Terraform workflows
- AWS resource provisioning
- AWS authentication using AWS CLI
- Automated infrastructure deployment
- Cloud infrastructure management

---

## Future Improvements

- Add custom VPC configuration
- Provision security groups
- Automate networking setup
- Add Terraform variables and outputs
- Integrate CI/CD automation

---

## Author

Benjamin Chukwudi