# EC2 Instance CloudFormation Template

This CloudFormation template creates an EC2 instance with a custom security group in your existing VPC.

## Resources Created

- **EC2 Instance** - Ubuntu server in a public subnet
- **Security Group** - Allows SSH, ICMP, HTTP, and HTTPS traffic

## Prerequisites

- Existing VPC with public subnets
- EC2 Key Pair for SSH access
- Appropriate IAM permissions to create EC2 resources

## ⚠️ CRITICAL - Before Deployment

**🚨 MANDATORY CHANGES REQUIRED:**

1. **Replace ALL placeholder values** in the YAML file:
   - `ami-xxxxxxxxxxxxxxxxx` → Your actual AMI ID
   - `vpc-xxxxxxxxxxxxxxxxx` → Your actual VPC ID  
   - `subnet-xxxxxxxxxxxxxxxxx` → Your actual subnet ID
   - `xxxxxx-keypair` → Your actual key pair name

2. **Template will FAIL without these changes** - all IDs are currently placeholders

3. **Key Pair Security**: Never use someone else's key pair in production

## Parameters

| Parameter | Type | Description | Current Value (MUST CHANGE) |
|-----------|------|-------------|------------------------------|
| `MyEc2InstanceName` | String | Name tag for the EC2 instance | `cloudforma-ubu-ec2` |
| `MyImageId` | String | AMI ID for the instance | `ami-xxxxxxxxxxxxxxxxx` ⚠️ |
| `MyInstanceType` | String | EC2 instance type | `t2.micro` |
| `MyVpcId` | String | VPC ID where instance will be created | `vpc-xxxxxxxxxxxxxxxxx` ⚠️ |
| `MyKeyPairName` | **AWS::EC2::KeyPair::KeyName** | Name of existing EC2 Key Pair | `xxxxxx-keypair` ⚠️ |
| `MySubnetId` | **AWS::EC2::Subnet::Id** | Public subnet ID for the instance | `subnet-xxxxxxxxxxxxxxxxx` ⚠️ |

**⚠️ = MUST be replaced with your actual resource IDs before deployment**
**Bold types = AWS-specific validation types that will validate your inputs**

## Security Group Rules

### Inbound
- **SSH (22)** - Open to 0.0.0.0/0 ⚠️
- **ICMP (ping)** - Open to 0.0.0.0/0

### Outbound
- **HTTP (80)** - Open to 0.0.0.0/0
- **HTTPS (443)** - Open to 0.0.0.0/0

## Deployment

### AWS CLI
```bash
aws cloudformation create-stack \
  --stack-name my-ec2-stack \
  --template-body file://ec2.yaml \
  --parameters ParameterKey=MySubnetId,ParameterValue=subnet-xxxxxxxxx \
               ParameterKey=MyVpcId,ParameterValue=vpc-xxxxxxxxx \
               ParameterKey=MyKeyPairName,ParameterValue=your-key-pair
```

### AWS Console
1. Navigate to CloudFormation
2. Create stack → Upload template file
3. Select `ec2.yaml`
4. Fill in parameters or use defaults
5. Deploy

## Outputs

- `MyEc2InstanceID` - The EC2 instance ID
- `MyEc2InstancePublicIP` - Public IP address of the instance

## Security Considerations

⚠️ **Warning**: SSH is currently open to the internet (0.0.0.0/0). For production use, restrict to your IP:

```yaml
CidrIp: YOUR_IP/32
```

## SSH Access

After successful stack creation, get the public IP from CloudFormation outputs and connect:
```bash
ssh -i your-key-pair.pem ubuntu@<PUBLIC_IP_FROM_OUTPUT>
```

**Note**: The template uses Ubuntu AMI. For different operating systems, check the AWS AMI Catalog and update the `MyImageId` parameter accordingly.

## Security Group Options

### Option 1: Create New Security Group (Default)
The template creates a new security group with predefined rules.

### Option 2: Use Existing Security Group
If you have an existing security group:
1. **Uncomment** the `MyEc2InstanceSecurityGroup` parameter (lines 28-31)
2. **Replace** `sg-0c1b2d3e4f5g6h7i8` with your security group ID
3. **Comment out** the entire `MyEc2InstanceSecurityGroup` resource section (lines 44-68)
4. **Update** EC2 SecurityGroupIds to reference the parameter instead
5. The template will use your existing security group instead

## Cost Management

💰 **Important**: This template creates billable AWS resources. For experimentation:
- **Stop** the instance when not in use (charges for storage only)
- **Terminate** the instance and delete the stack when done
- **Monitor** your AWS billing dashboard
- t2.micro instances are free tier eligible (750 hours/month)

## AMI Selection

This template uses Ubuntu AMI by default. To use different operating systems:
1. Visit **AWS EC2 Console → AMI Catalog**
2. Search for your preferred OS (Amazon Linux, Windows, etc.)
3. Copy the AMI ID for your region
4. Update the `MyImageId` parameter

## VPC Deployment Options

### Option 1: Custom VPC (Current Template)
Requires specifying VPC and subnet IDs. **All parameters must be provided.**

### Option 2: Default VPC Deployment
To deploy in your default VPC instead:
1. **Remove** the `MyVpcId` and `MySubnetId` parameters
2. **Remove** `SubnetId: !Ref MySubnetId` from EC2 properties
3. **Remove** `VpcId: !Ref MyVpcId` from Security Group properties
4. CloudFormation will automatically use your default VPC

**Note**: Default VPC option only works if your account has a default VPC.

## Pre-Deployment Checklist

**✅ MANDATORY - Edit the YAML file directly:**

1. **Line 12**: Replace `ami-xxxxxxxxxxxxxxxxx` with your AMI ID
2. **Line 18**: Replace `vpc-xxxxxxxxxxxxxxxxx` with your VPC ID  
3. **Line 23**: Replace `xxxxxx-keypair` with your key pair name
4. **Line 27**: Replace `subnet-xxxxxxxxxxxxxxxxx` with your subnet ID

**✨ Template Improvements Made:**
- **Line 22**: Key pair now uses `AWS::EC2::KeyPair::KeyName` type for validation
- **Line 26**: Subnet now uses `AWS::EC2::Subnet::Id` type for validation
- These types will show dropdowns in AWS Console and validate your inputs

**Optional Customizations:**
- Line 8: Change instance name
- Line 15: Change instance type (t2.micro, t2.small, etc.)
- Lines 47-68: Modify security group rules
- Line 63: Update security group tag

**⚠️ Deployment will fail if placeholder values remain unchanged!**

## Template Features

**✅ Already Implemented:**
- `AWS::EC2::KeyPair::KeyName` type for key pair validation
- `AWS::EC2::Subnet::Id` type for subnet validation
- Comprehensive security group with SSH, ICMP, HTTP, HTTPS
- Proper resource tagging
- Public IP output for easy SSH access

**🔧 Additional Improvements You Can Add:**
- Implement least-privilege security group rules (restrict SSH to your IP)
- Add availability zone parameter for better control
- Consider adding EBS encryption
- Add CloudWatch monitoring configuration
- Implement proper tagging strategy for cost allocation
- Add instance profile for AWS service access