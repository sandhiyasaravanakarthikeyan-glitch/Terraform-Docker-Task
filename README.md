# Task 3 – Infrastructure as Code (IaC) with Terraform

## Objective
Provision a local Docker container using Terraform.

## Tools Used
- Terraform v1.17.3
- Docker v29.10.1
- Nginx

## Project Description
This project demonstrates Infrastructure as Code (IaC) using Terraform. A Docker container running Nginx was created and managed using Terraform.

## Implementation Steps
1. Installed Terraform and Docker.
2. Configured the Docker provider.
3. Created a Docker image using Terraform.
4. Created an Nginx Docker container.
5. Executed `terraform init`.
6. Executed `terraform plan`.
7. Executed `terraform apply`.
8. Verified the container using `docker ps`.
9. Checked Terraform state using `terraform state list`.
10. Destroyed the infrastructure using `terraform destroy`.

## Container Details
- Container Name: terraform-nginx
- Image: nginx:latest
- Local Port: 8080
- Container Port: 80

## Result
Successfully provisioned and managed a local Docker container using Terraform. Verified the container and Terraform state, then destroyed the infrastructure successfully.