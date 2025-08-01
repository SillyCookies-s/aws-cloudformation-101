# S3 Bucket CloudFormation Template

A CloudFormation template to create an S3 bucket with configurable bucket policy and optional website hosting.

## Overview

This template creates:
- **S3 Bucket** with customizable name
- **Bucket Policy** with IAM role-based access control
- **Optional features** (versioning, website configuration)

## Parameters

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `MyBucketName` | Name of the S3 bucket | `s3-cloudformation-iii` |
| `Principal` | IAM role ARN for bucket access | `arn:aws:iam::ACCOUNT-ID:role/ROLE-NAME` |

## Resources Created

### S3 Bucket (`MyS3Bucket`)
- Basic S3 bucket with specified name
- Optional versioning (commented out)
- Optional website configuration (commented out)

### Bucket Policy (`s3BucketPolicy`)
- Grants specified IAM role access to:
  - `s3:GetObject` - Read objects
  - `s3:ListBucket` - List bucket contents

## Deployment

### Prerequisites
- AWS CLI configured
- **Create IAM role first** (see IAM Role Setup below)
- Appropriate permissions to create S3 resources

### IAM Role Setup

**⚠️ Important**: The default IAM role ARN in the template is for demonstration only. You must create your own IAM role.

1. **Create IAM Role via AWS Console:**
   - Go to IAM → Roles → Create Role
   - Select "AWS Service" → Choose service that will use this role (e.g., Lambda, EC2)
   - Attach policies: `AmazonS3FullAccess` or create custom policy
   - Name your role (e.g., `MyS3AccessRole`)
   - Copy the role ARN: `arn:aws:iam::YOUR-ACCOUNT-ID:role/MyS3AccessRole`

2. **Or create via AWS CLI:**
   ```bash
   # Create role
   aws iam create-role --role-name MyS3AccessRole --assume-role-policy-document file://trust-policy.json
   
   # Attach S3 policy
   aws iam attach-role-policy --role-name MyS3AccessRole --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
   ```

3. **Use your role ARN in deployment** (replace the default value)

### Deploy with AWS CLI
```bash
aws cloudformation deploy \
  --template-file s3.yaml \
  --stack-name my-s3-stack \
  --parameter-overrides \
    MyBucketName=my-custom-bucket \
    Principal=arn:aws:iam::YOUR-ACCOUNT-ID:role/MyS3AccessRole
```

### Deploy with AWS Console
1. Upload `s3.yaml` to CloudFormation console
2. Specify stack name
3. Update parameters as needed
4. Review and create stack

## Optional Features

### Enable Versioning
Uncomment the versioning section:
```yaml
VersioningConfiguration:
  Status: Enabled
```

### Enable Website Hosting
Uncomment the website configuration:
```yaml
websiteConfiguration:
  IndexDocument: index.html
```

## Outputs

- **MyS3BucketName**: Returns the name of the created S3 bucket

## Security Notes

- **Replace the default IAM role ARN** with your own before deployment
- The bucket policy grants access only to the specified IAM role
- No public access is configured by default
- Replace the placeholder role ARN with your actual role ARN before deployment

## File Upload

After deployment, upload files using:
```bash
aws s3 cp your-file.html s3://your-bucket-name/
```

## Cleanup

Delete the stack to remove all resources:
```bash
aws cloudformation delete-stack --stack-name my-s3-stack
```

**Note**: Empty the S3 bucket before deleting the stack if it contains objects.