## Prerequisites

Before deploying the Autostrada infrastructure, ensure you have:

1. **AWS Account** with administrator access
2. **AWS CLI** installed and configured
3. **Node.js** (version 16 or later)
4. **AWS CDK CLI** installed globally (`npm install -g aws-cdk`)
5. **Git** for version control

## Initial Setup

### 1. Clone the Repository

```bash
git clone https://github.com/gaulatti/autostrada.git
cd autostrada/infrastructure
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the infrastructure directory with the following variables:

```bash
# AWS Configuration
AWS_REGION=us-east-1                           # Your preferred AWS region
AWS_ACCOUNT_ID=123456789012                    # Your AWS account ID

# DNS Configuration
HOSTED_ZONE_ID=Z0123456789ABCDEFGHIJ           # Route 53 hosted zone ID
HOSTED_ZONE_NAME=yourdomain.com                # Root domain name
HOSTED_ZONE_CERTIFICATE=arn:aws:acm:...        # ARN of the SSL certificate

# Service Configuration
SERVICE_ROLE_ARN=arn:aws:iam::...              # ARN of the service role
```

### 4. Bootstrap CDK (First-time Only)

If you've never used CDK in this AWS account/region before:

```bash
cdk bootstrap aws://<AWS_ACCOUNT_ID>/<AWS_REGION>
```

## Deployment Process

### 1. Synthesize CloudFormation Template

Generate the CloudFormation template to verify your infrastructure code:

```bash
npm run cdk:synth
```

This will create a `cdk.out` directory with the synthesized CloudFormation template.

### 2. Review Changes

Before deploying, review the changes that will be made:

```bash
npm run cdk:diff
```

This will show you all resources that will be created, modified, or deleted.

### 3. Deploy the Stack

Deploy the infrastructure stack:

```bash
npm run deploy
```

This will:
- Build the TypeScript code
- Deploy the CloudFormation stack
- Create all necessary AWS resources
- Output important resource information

## Post-Deployment Configuration

After deployment, you'll need to configure other components to work with the infrastructure:

### 1. Update GitHub Actions Secrets

The deployment outputs include IAM access keys for GitHub Actions. Add these as secrets in your GitHub repository:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `AWS_ACCOUNT_ID`

### 2. Configure Frontend Deployment

Update the frontend deployment workflow (`.github/workflows/deploy.yml`) with:

- S3 bucket name for frontend assets
- CloudFront distribution ID for cache invalidation

### 3. Configure Backend Service

Update the service deployment workflow with:

- ECR repository URL
- CloudWatch log group name
- Other environment-specific variables

## Updating Infrastructure

When you need to make changes to the infrastructure:

1. Modify the CDK code as needed
2. Run `npm run cdk:diff` to review changes
3. Run `npm run deploy` to apply changes

## Destroying Infrastructure

If you need to remove all resources created by this stack:

```bash
cdk destroy
```

**WARNING**: This will delete ALL resources created by the stack. Make sure you have backups of any important data.

## Infrastructure Validation

After deployment, verify that all components are working correctly:

### 1. CloudFront Distribution

Verify the CloudFront distribution is working by accessing it in a browser:
```
https://autostrada.yourdomain.com
```

### 2. ECR Repositories

Verify the ECR repositories were created:
```bash
aws ecr describe-repositories --query "repositories[?contains(repositoryName,'autostrada')]"
```

### 3. S3 Buckets

Verify the S3 buckets were created:
```bash
aws s3 ls | grep autostrada
```

### 4. CloudWatch Log Groups

Verify the log groups were created:
```bash
aws logs describe-log-groups --query "logGroups[?contains(logGroupName,'autostrada')]"
```

## Common Issues and Troubleshooting

### Deployment Failures

**Issue**: CloudFormation stack creation fails
**Solution**: Check the CloudFormation events in the AWS Console for specific error messages. Common issues include permission problems or resource constraints.

### DNS Configuration

**Issue**: Domain doesn't resolve to CloudFront
**Solution**: Verify the CNAME record was created in Route 53 and that DNS propagation has completed (can take up to 48 hours).

### Certificate Validation

**Issue**: SSL certificate isn't valid
**Solution**: Ensure the certificate ARN is correct and that the certificate covers the required domain name.

### GitHub Actions Deployment

**Issue**: GitHub Actions workflow fails to deploy
**Solution**: Verify the IAM user has the necessary permissions and that the secrets are correctly configured in GitHub.

## Monitoring and Maintenance

### CloudWatch Dashboards

Consider creating a CloudWatch dashboard to monitor key metrics:

```bash
aws cloudwatch put-dashboard --dashboard-name Autostrada --dashboard-body '{
  "widgets": [
    {
      "type": "metric",
      "x": 0,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "metrics": [
          [ "AWS/CloudFront", "Requests", "DistributionId", "YOUR_DISTRIBUTION_ID" ]
        ],
        "period": 300,
        "stat": "Sum",
        "region": "us-east-1",
        "title": "CloudFront Requests"
      }
    }
  ]
}'
```

### Backup Strategy

1. **S3 Buckets**: Consider enabling versioning for the S3 buckets
2. **ECR Images**: Implement a retention policy for container images
3. **Configuration**: Keep the `.env` file backed up securely

## Security Considerations

1. **IAM Permissions**: Review and minimize IAM permissions regularly
2. **CloudFront Settings**: Ensure proper security headers are configured
3. **S3 Bucket Policies**: Verify buckets are not publicly accessible
4. **CloudWatch Logs**: Monitor for unusual activity
5. **Secret Management**: Consider using AWS Secrets Manager for sensitive values
