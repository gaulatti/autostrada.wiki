## Overview

The Autostrada infrastructure is built using AWS Cloud Development Kit (CDK), which provides infrastructure as code capabilities for deploying and managing AWS resources. The infrastructure code defines the cloud resources required to run the Autostrada platform, including networking, storage, compute, and security components.

## Infrastructure Components

### CloudFormation Stack

The main infrastructure is defined as a CloudFormation stack called `AutostradaStack`, which serves as the container for all AWS resources. The stack is defined in `lib/index.ts` and created in `bin/autostrada.ts`.

### Network Resources

The network infrastructure includes:

1. **Hosted Zone**
   - A Route 53 hosted zone for DNS management
   - Configured from environment variables:
     - `HOSTED_ZONE_ID`
     - `HOSTED_ZONE_NAME`

2. **SSL Certificate**
   - An AWS Certificate Manager (ACM) certificate for HTTPS
   - Referenced from the environment variable `HOSTED_ZONE_CERTIFICATE`

3. **CloudFront Distribution**
   - Content delivery network for the frontend
   - Uses custom cache policies for optimal performance
   - Configured with HTTPS and TLS 1.2
   - Custom error responses for SPA routing

4. **DNS Records**
   - CNAME record for `autostrada.${HOSTED_ZONE_NAME}`
   - Points to the CloudFront distribution

### Storage Resources

1. **S3 Buckets**
   - Frontend bucket: Hosts the static website files
   - Assets bucket: Stores performance reports and other assets

### Compute Resources

1. **ECR Repositories**
   - Main repository: For the Autostrada service container
   - Plugin repository: For the Autostrada plugin container

### Monitoring Resources

1. **CloudWatch Log Groups**
   - Service logs: `/services/autostrada`
   - Plugin logs: `/wiphala/plugin/autostrada`
   - Both configured with a one-week retention period

### IAM Resources

1. **GitHub Actions User**
   - IAM user for CI/CD automation
   - Permissions to push/pull from ECR and update S3 buckets
   - Access keys output as CloudFormation outputs

2. **Service Role**
   - Role assumed by the service for AWS resource access

## Deployment Pipeline

The infrastructure deployment process uses:

1. **CDK CLI**
   - Commands defined in `package.json`
   - `npm run deploy`: Deploys the stack with no manual approval
   - `npm run cdk:diff`: Shows resource changes before deployment
   - `npm run cdk:synth`: Generates CloudFormation template

2. **Environment Variables**
   - Loaded from `.env` file using dotenv
   - Provides configuration for domain names, resource IDs, etc.

3. **GitHub Actions**
   - Separate workflows for deploying the service and plugin
   - Builds Docker images and pushes to ECR
   - Deploys containers to EC2 instances

## Resource Creation Flow

When deploying the infrastructure, resources are created in this order:

1. Hosted zone and DNS configuration
2. SSL certificate
3. S3 buckets
4. IAM roles and permissions
5. ECR repositories
6. CloudWatch log groups
7. CloudFront distribution
8. DNS records pointing to the distribution

## Security Features

The infrastructure includes several security features:

1. **HTTPS Enforcement**
   - All traffic to the CloudFront distribution uses HTTPS
   - TLS 1.2 minimum security policy

2. **Origin Access Identity**
   - CloudFront uses OAI to access S3 buckets
   - S3 bucket policies restrict access to CloudFront only

3. **IAM Least Privilege**
   - Services run with minimal required permissions
   - GitHub Actions user has scoped permissions

4. **Resource Isolation**
   - Separate resources for different components
   - Logging configured for all services

## Customization and Configuration

The infrastructure can be customized through:

1. **Environment Variables**
   - Set in the `.env` file
   - Required variables include:
     - `HOSTED_ZONE_ID`
     - `HOSTED_ZONE_NAME`
     - `HOSTED_ZONE_CERTIFICATE`
     - `SERVICE_ROLE_ARN`

2. **CDK Context**
   - Set in `cdk.json`
   - Controls AWS CDK behaviors and features

## Deployment Guides

### Initial Deployment

To deploy the infrastructure for the first time:

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file with the required variables

3. Bootstrap CDK (if not already done):
   ```bash
   cdk bootstrap
   ```

4. Deploy the stack:
   ```bash
   npm run deploy
   ```

### Making Changes

To update the infrastructure:

1. Make changes to the CDK code
2. Review the changes:
   ```bash
   npm run cdk:diff
   ```
3. Deploy the updates:
   ```bash
   npm run deploy
   ```

## Component Integration

The infrastructure integrates with other components:

1. **Frontend**
   - Static assets served via CloudFront
   - CI/CD pushes builds to S3

2. **Backend Service**
   - Container images stored in ECR
   - Deployed to EC2 via GitHub Actions

3. **Plugin**
   - Container images stored in ECR
   - Deployed to EC2 via GitHub Actions

## Monitoring and Maintenance

For ongoing maintenance:

1. **CloudWatch Logs**
   - Monitor `/services/autostrada` for service logs
   - Monitor `/wiphala/plugin/autostrada` for plugin logs

2. **Resource Cleanup**
   - Use `cdk destroy` to remove resources when needed
   - Be cautious as this will delete all resources in the stack

3. **Backup Strategy**
   - Database backups (handled by RDS if used)
   - S3 versioning for asset preservation

## Troubleshooting

Common infrastructure issues and solutions:

1. **Deployment Failures**
   - Check CloudFormation events in AWS Console
   - Verify IAM permissions for deployment user

2. **DNS Issues**
   - Verify Route 53 configuration
   - Check for proper CNAME records

3. **Certificate Validation**
   - Ensure the ACM certificate is valid and properly referenced
   - Check domain validation records

4. **CloudFront Distribution**
   - Invalidate cache after deploying new frontend versions
   - Verify origin settings for correct S3 bucket access
