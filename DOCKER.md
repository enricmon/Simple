# Docker Instructions for Simple Node.js HTTP Server

## Overview
This document provides instructions for building, running, and deploying the containerized Node.js HTTP server application.

## Prerequisites
- Docker installed on your system
- AWS CLI configured (for ECR deployment)

## Building the Docker Image

To build the Docker image locally:

```bash
docker build -t simple-nodejs-app .
```

## Running the Container Locally

To run the container on your local machine:

```bash
docker run -p 3000:3000 simple-nodejs-app
```

The application will be accessible at `http://localhost:3000`

### Running in Detached Mode

To run the container in the background:

```bash
docker run -d -p 3000:3000 --name simple-nodejs simple-nodejs-app
```

### Viewing Container Logs

```bash
docker logs simple-nodejs
```

### Stopping the Container

```bash
docker stop simple-nodejs
docker rm simple-nodejs
```

## Application Details

- **Port:** 3000
- **Base Image:** Amazon Linux 2023
- **Node.js Version:** 18.x
- **Entry Point:** index.js
- **User:** Non-root user (appuser)

## Testing the Application

Once the container is running, test it with:

```bash
curl http://localhost:3000
```

Expected response:
```
Hello World!
```

## Container Configuration

The Dockerfile includes the following optimizations:
- Uses Amazon Linux 2023 as the base image
- Installs Node.js 18
- Runs as a non-root user (appuser) for security
- Exposes port 3000
- Minimal image size with cleaned package cache

## Deploying to AWS ECS

### CloudFormation Deployment

CloudFormation templates have been generated in the `cloudformation-templates/` directory.

#### Prerequisites
- AWS CLI configured with appropriate credentials
- Existing VPC with private subnets
- Container image pushed to ECR
- Route table IDs for VPC endpoints

#### Deploy Command

```bash
# Deploy with parameter overrides
aws cloudformation deploy \
  --template-file cloudformation-templates/simple-nodejs-app-ecs-infrastructure.json \
  --stack-name simple-nodejs-app-ecs \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AppName=simple-nodejs-app \
    ImageUri=161958135253.dkr.ecr.us-east-1.amazonaws.com/atx-container-repo \
    ImageTag=aws_transform_1be3c \
    VpcId=vpc-xxxxxxxxx \
    PrivateSubnetIds=subnet-xxx,subnet-yyy \
    RouteTableIds=rtb-xxx,rtb-yyy \
    ContainerPort=3000 \
    TaskCpu=256 \
    TaskMemory=512 \
    DesiredCount=1
```

#### Parameter Selection Guide

**Required Parameters:**
- `VpcId`: Your VPC ID (find in VPC console)
- `PrivateSubnetIds`: Comma-separated list of private subnet IDs
- `RouteTableIds`: Route table IDs associated with your private subnets (required for ECR access)
- `ImageUri`: Your ECR repository URI (161958135253.dkr.ecr.us-east-1.amazonaws.com/atx-container-repo)
- `ImageTag`: Image tag (aws_transform_1be3c)

**Optional Parameters:**
- `TaskCpu`: 256 (0.25 vCPU) - Recommended for this lightweight application
- `TaskMemory`: 512 MB - Sufficient for Node.js HTTP server
- `CreateALB`: Set to `true` if you want a load balancer
- `EnableALBPublicAccess`: Set to `true` for internet-facing ALB (requires CreateALB=true)
- `PublicSubnetIds`: Required if EnableALBPublicAccess=true

#### Monitor Deployment

```bash
aws cloudformation describe-stacks --stack-name simple-nodejs-app-ecs
```

#### Access the Application

For private deployment (default):
- Access via VPC resources or VPN/Direct Connect

For public deployment (if ALB enabled):
```bash
aws cloudformation describe-stacks \
  --stack-name simple-nodejs-app-ecs \
  --query 'Stacks[0].Outputs[?OutputKey==`LoadBalancerDNS`].OutputValue' \
  --output text
```

### Terraform Deployment

Terraform templates have been generated in the `terraform/` directory. See `terraform/README.md` for detailed instructions.

## Troubleshooting

### Port Already in Use
If you see an error about port 3000 being in use:
```bash
docker run -p 8080:3000 simple-nodejs-app
```
Then access the application at `http://localhost:8080`

### Container Won't Start
Check the container logs:
```bash
docker logs <container-id>
```

### Rebuilding After Code Changes
```bash
docker build --no-cache -t simple-nodejs-app .
```
