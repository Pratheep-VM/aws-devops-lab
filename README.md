# AWS DevOps Lab: Secure Multi-AZ VPC

This project contains Infrastructure as Code (IaC) using AWS CloudFormation to deploy a highly available, secure network architecture.

## Architecture
- **VPC:** 10.192.0.0/16
- **Subnets:** 2 Public (Lobby), 2 Private (Vault)
- **High Availability:** Spans 2 Availability Zones
- **Security:** NAT Gateways for private outbound internet access, IGW for public inbound.

## How to Deploy
1. Ensure AWS CLI is configured.
2. Run the deployment command:
   `aws cloudformation create-stack --stack-name my-devops-vpc-stack --template-body file://vpc-lab.yaml ...`