# 🚀 AWS CloudFormation Infrastructure Templates

[![AWS](https://img.shields.io/badge/AWS-CloudFormation-orange?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/cloudformation/)
[![Infrastructure](https://img.shields.io/badge/Infrastructure-as%20Code-blue)](https://en.wikipedia.org/wiki/Infrastructure_as_code)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> Production-ready CloudFormation templates for rapid AWS infrastructure deployment

## 📋 Overview

This repository contains a collection of well-architected CloudFormation templates designed for enterprise-grade AWS infrastructure deployment. Each template follows AWS best practices and includes comprehensive documentation, security configurations, and deployment automation.

## 🏗️ Architecture Components

### 🖥️ [EC2 Instance Template](./ec2/)
- **Purpose**: Secure EC2 instance deployment with custom security groups
- **Features**:
  - Parameterized AMI selection with validation
  - Custom security group with least-privilege access
  - SSH key pair integration
  - Public IP assignment for development environments
  - Comprehensive tagging strategy
- **Use Cases**: Web servers, application hosts, development environments

### 🪣 [S3 Bucket Template](./s3/)
- **Purpose**: S3 bucket creation with IAM-based access control
- **Features**:
  - Role-based bucket policies
  - Optional versioning configuration
  - Website hosting capabilities
  - Secure access patterns
- **Use Cases**: Static websites, data storage, backup solutions

## 🚀 Quick Start

### Prerequisites
- AWS CLI configured with appropriate permissions
- Valid AWS account with CloudFormation access
- EC2 Key Pair (for EC2 template)
- IAM role (for S3 template)

### Deployment Commands

```bash
# Clone the repository
git clone <repository-url>
cd cloudformation

# Deploy EC2 infrastructure
aws cloudformation create-stack \
  --stack-name production-ec2 \
  --template-body file://ec2/ec2.yaml \
  --parameters ParameterKey=MyImageId,ParameterValue=ami-0c02fb55956c7d316 \
               ParameterKey=MyVpcId,ParameterValue=vpc-12345678 \
               ParameterKey=MySubnetId,ParameterValue=subnet-87654321 \
               ParameterKey=MyKeyPairName,ParameterValue=my-keypair

# Deploy S3 infrastructure
aws cloudformation create-stack \
  --stack-name production-s3 \
  --template-body file://s3/s3.yaml \
  --parameters ParameterKey=MyBucketName,ParameterValue=my-unique-bucket-name \
               ParameterKey=Principal,ParameterValue=arn:aws:iam::123456789012:role/MyS3Role
```

## 📁 Repository Structure

```
cloudformation/
├── README.md                 # This file
├── ec2/
│   ├── ec2.yaml             # EC2 CloudFormation template
│   └── README.md            # EC2-specific documentation
└── s3/
    ├── s3.yaml              # S3 CloudFormation template
    └── README.md            # S3-specific documentation
```

## 🔧 Template Features

### Security Best Practices
- ✅ Least-privilege security groups
- ✅ IAM role-based access control
- ✅ Parameter validation with AWS-specific types
- ✅ Secure default configurations
- ✅ No hardcoded credentials

### Operational Excellence
- ✅ Comprehensive parameter documentation
- ✅ Resource tagging for cost allocation
- ✅ Output values for integration
- ✅ Error handling and validation
- ✅ Deployment automation ready

### Cost Optimization
- ✅ t2.micro instances (Free Tier eligible)
- ✅ Resource cleanup documentation
- ✅ Cost monitoring recommendations
- ✅ Optional resource configurations

## 🛡️ Security Considerations

### EC2 Template
- SSH access restricted (modify CIDR blocks for production)
- Security group follows principle of least privilege
- Key pair authentication required
- HTTPS/HTTP outbound access configured

### S3 Template
- IAM role-based access only
- No public access by default
- Bucket policy with specific permissions
- Optional encryption (can be enabled)

## 📊 Monitoring & Observability

### CloudWatch Integration
- EC2 instances automatically report to CloudWatch
- S3 bucket metrics available in CloudWatch
- Custom alarms can be added via additional templates

### Recommended Monitoring
```bash
# Monitor EC2 instance status
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0

# Monitor S3 bucket size
aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name BucketSizeBytes \
  --dimensions Name=BucketName,Value=my-bucket-name
```

## 🔄 CI/CD Integration

### GitHub Actions Example
```yaml
name: Deploy CloudFormation
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to AWS CloudFormation
        uses: aws-actions/aws-cloudformation-github-deploy@v1
        with:
          name: my-stack
          template: ec2/ec2.yaml
          parameter-overrides: "MyImageId=ami-12345,MyVpcId=vpc-67890"
```

## 🧪 Testing & Validation

### Template Validation
```bash
# Validate EC2 template
aws cloudformation validate-template --template-body file://ec2/ec2.yaml

# Validate S3 template
aws cloudformation validate-template --template-body file://s3/s3.yaml
```

### Deployment Testing
```bash
# Create change set for review
aws cloudformation create-change-set \
  --stack-name test-stack \
  --template-body file://ec2/ec2.yaml \
  --change-set-name test-changes \
  --parameters ParameterKey=MyImageId,ParameterValue=ami-12345
```

## 💰 Cost Estimation

| Resource | Estimated Monthly Cost | Notes |
|----------|----------------------|-------|
| t2.micro EC2 | $8.50 | Free tier: 750 hours/month |
| S3 Standard | $0.023/GB | First 50TB |
| Data Transfer | $0.09/GB | After 1GB free |

> Use [AWS Pricing Calculator](https://calculator.aws) for detailed estimates

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-template`)
3. Commit changes (`git commit -m 'Add amazing template'`)
4. Push to branch (`git push origin feature/amazing-template`)
5. Open a Pull Request

### Template Standards
- Follow AWS CloudFormation best practices
- Include comprehensive documentation
- Add parameter validation
- Implement proper tagging
- Include security considerations

## 📚 Additional Resources

- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [CloudFormation Template Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-reference.html)
- [AWS Security Best Practices](https://aws.amazon.com/security/security-learning/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🏷️ Tags

`aws` `cloudformation` `infrastructure-as-code` `devops` `automation` `ec2` `s3` `security` `best-practices` `enterprise`

---

**⭐ Star this repository if you find it helpful!**

*Built with ❤️ for the AWS community*