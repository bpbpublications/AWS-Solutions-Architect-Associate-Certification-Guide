# AWS Multi-Tier VPC Architecture Lab Guide

## Introduction

This hands-on lab will guide you through creating a multi-tier VPC architecture in AWS. You'll learn how to implement VPC peering, NAT Gateways, and VPC Endpoints - all essential concepts for the AWS Solutions Architect Associate exam. By the end of this lab, you'll have practical experience with these key networking components and understand how they work together in a real-world scenario.

**Lab Duration:** Approximately 2 hours

**AWS Services Used:**
- Amazon VPC
- Amazon EC2
- AWS Systems Manager
- Amazon S3


In this lab, you will build:
1. **Production VPC** - A multi-tier VPC with public and private subnets across two Availability Zones
2. **Management VPC** - A separate VPC for management tools and monitoring
3. **VPC Peering** - Connection between Production and Management VPCs
4. **NAT Gateway** - For outbound internet access from private subnets
5. **VPC Endpoints** - For secure access to AWS services without internet exposure

## Prerequisites

- An AWS account with administrative permissions
- Basic understanding of AWS console navigation
- Basic knowledge of networking concepts (IP addressing, subnets, routing)

## Lab Steps

### Part 1: Create the Production VPC

1. **Sign in to the AWS Management Console**
   - Navigate to the VPC Dashboard

2. **Create the Production VPC**
   - Click "Create VPC"
   - Select "VPC and more" option
   - Configure the following:
     - Name tag: `Production-VPC`
     - IPv4 CIDR block: `10.0.0.0/16`
     - Number of Availability Zones: `2`
     - Number of public subnets: `2`
     - Number of private subnets: `4` (2 for application tier, 2 for database tier)
     - NAT gateways: `1 per AZ`
     - VPC endpoints: `S3 Gateway`
   - Click "Create VPC"

3. **Verify the Production VPC Resources**
   - Confirm the VPC was created with CIDR `10.0.0.0/16`
   - Verify the following subnets were created:
     - Public subnets: `10.0.0.0/24` and `10.0.1.0/24`
     - Private app subnets: `10.0.2.0/24` and `10.0.3.0/24`
     - Private database subnets: `10.0.4.0/24` and `10.0.5.0/24`
   - Verify the route tables, internet gateway, and NAT gateways

### Part 2: Create the Management VPC

1. **Create the Management VPC**
   - Click "Create VPC"
   - Select "VPC and more" option
   - Configure the following:
     - Name tag: `Management-VPC`
     - IPv4 CIDR block: `172.16.0.0/16`
     - Number of Availability Zones: `2`
     - Number of public subnets: `2`
     - Number of private subnets: `2`
     - NAT gateways: `1 per AZ`
     - VPC endpoints: None (we'll add them manually)
   - Click "Create VPC"

2. **Verify the Management VPC Resources**
   - Confirm the VPC was created with CIDR `172.16.0.0/16`
   - Verify the subnets, route tables, and internet gateway

### Part 3: Set Up VPC Peering

1. **Create a VPC Peering Connection**
   - Navigate to "Peering Connections" in the VPC Dashboard
   - Click "Create Peering Connection"
   - Configure the following:
     - Peering connection name tag: `Prod-Mgmt-Peering`
     - VPC (Requester): Select `Production-VPC`
     - VPC (Accepter): Select `Management-VPC`
   - Click "Create Peering Connection"

2. **Accept the VPC Peering Connection**
   - Select the peering connection you just created
   - Click "Actions" > "Accept Request"
   - Click "Accept Request" in the confirmation dialog

3. **Update Route Tables for VPC Peering**
   - Navigate to "Route Tables" in the VPC Dashboard
   
   - **For Production VPC route tables:**
     - Select each route table associated with Production VPC
     - Click "Actions" > "Edit routes"
     - Add a route:
       - Destination: `172.16.0.0/16` (Management VPC CIDR)
       - Target: Select "Peering Connection" and choose the peering connection
     - Click "Save changes"
   
   - **For Management VPC route tables:**
     - Select each route table associated with Management VPC
     - Click "Actions" > "Edit routes"
     - Add a route:
       - Destination: `10.0.0.0/16` (Production VPC CIDR)
       - Target: Select "Peering Connection" and choose the peering connection
     - Click "Save changes"

### Part 4: Test the NAT Gateway

1. **Launch an EC2 Instance in a Private Subnet**
   - Navigate to the EC2 Dashboard
   - Click "Launch Instance"
   - Configure the following:
     - Name: `Private-Instance`
     - AMI: Amazon Linux 2
     - Instance type: t2.micro
     - Key pair: Create or select an existing key pair
     - Network settings:
       - VPC: Select `Production-VPC`
       - Subnet: Select one of the private app subnets
       - Auto-assign public IP: Disable
       - Security group: Create a new security group allowing SSH (port 22) from the Management VPC CIDR (`172.16.0.0/16`)
   - Click "Launch Instance"

2. **Launch a Bastion Host in the Management VPC**
   - Click "Launch Instance"
   - Configure the following:
     - Name: `Public-Instance`
     - AMI: Amazon Linux 2
     - Instance type: t2.micro
     - Key pair: Use the same key pair as before
     - Network settings:
       - VPC: Select `Management-VPC`
       - Subnet: Select one of the public subnets
       - Auto-assign public IP: Enable
       - Security group: Create a new security group allowing SSH (port 22) from your IP address
   - Click "Launch Instance"

3. **Test Connectivity and NAT Gateway**
   - Connect to the Public-Instance using SSH
   - From the Public-Instance, SSH to the Private-Instance using its private IP
   - On the Private-Instance, run the following commands to test internet connectivity through the NAT Gateway:
     ```bash
     ping amazon.com
     curl http://checkip.amazonaws.com
     ```
   - The successful response confirms that the NAT Gateway is working correctly

### Part 5: Create and Test VPC Endpoints

1. **Create an S3 Gateway Endpoint in the Production VPC**
   - Navigate to "Endpoints" in the VPC Dashboard
   - Click "Create Endpoint"
   - Configure the following:
     - Service category: AWS services
     - Service name: Search for "S3" and select the Gateway endpoint for S3
     - VPC: Select `Production-VPC`
     - Route tables: Select all route tables for private subnets
   - Click "Create endpoint"

2. **Create an SSM Interface Endpoint in the Production VPC**
   - Click "Create Endpoint"
   - Configure the following:
     - Service category: AWS services
     - Service name: Search for "ssm" and select the Interface endpoint for SSM
     - VPC: Select `Production-VPC`
     - Subnets: Select one private subnet in each AZ
     - Security group: Create a new security group allowing HTTPS (port 443) from the VPC CIDR
     - Policy: Full Access
   - Click "Create endpoint"
   
   - Repeat the process for the following SSM-related endpoints:
     - `com.amazonaws.[region].ssmmessages`
     - `com.amazonaws.[region].ec2messages`

3. **Test the VPC Endpoints**
   - Update the IAM role for the Private Instance to allow SSM access
   - Install the SSM agent on the Private Instance (if not already installed)
   - Navigate to the Systems Manager console
   - Under "Fleet Manager" or "Session Manager", connect to the Private Instance
   - Run the following AWS CLI commands to test S3 access through the VPC endpoint:
     ```bash
     aws s3 ls
     ```
   - The successful response confirms that the VPC endpoint is working correctly

### Part 6: Clean Up Resources

To avoid incurring additional charges, delete the resources you created:

1. **Delete the EC2 Instances**
   - Terminate the Private Instance and Bastion Host

2. **Delete the VPC Endpoints**
   - Delete all VPC endpoints you created

3. **Delete the VPC Peering Connection**
   - Navigate to "Peering Connections"
   - Select the peering connection and click "Actions" > "Delete peering connection"

4. **Delete the NAT Gateways**
   - Navigate to "NAT Gateways"
   - Select each NAT Gateway and click "Actions" > "Delete NAT Gateway"

5. **Delete the VPCs**
   - Navigate to "Your VPCs"
   - Select each VPC and click "Actions" > "Delete VPC"
   - This will delete the VPC and its associated resources (subnets, route tables, etc.)

## Key Concepts Explained

### VPC Peering
VPC peering is a networking connection between two VPCs that enables routing using private IP addresses. Key points:
- VPC peering is non-transitive (if A peers with B and B peers with C, A cannot communicate with C through B)
- You cannot create a peering connection between VPCs with overlapping CIDR blocks
- You must update route tables in both VPCs to enable traffic flow

### NAT Gateway
A NAT Gateway enables instances in a private subnet to connect to the internet or other AWS services while preventing the internet from initiating connections to those instances. Key points:
- NAT Gateways are highly available within a single AZ
- For multi-AZ redundancy, create NAT Gateways in each AZ
- NAT Gateways have bandwidth up to 45 Gbps and automatically scale
- NAT Gateways incur charges based on usage and uptime

### VPC Endpoints
VPC endpoints enable private connections between your VPC and supported AWS services without requiring an internet gateway, NAT device, VPN, or AWS Direct Connect. Key points:
- **Gateway Endpoints**: Support S3 and DynamoDB, are free to use, and work through route tables
- **Interface Endpoints**: Support most AWS services, use private IP addresses in your VPC, and incur hourly charges and data processing fees
- VPC endpoints improve security by keeping traffic within the AWS network
- VPC endpoint policies control access to the services

## Exam Tips

- Know the differences between Gateway and Interface endpoints
- Remember that VPC peering is non-transitive
- Be familiar with the route table configurations needed for VPC peering
- Understand that NAT Gateways are created in public subnets but serve private subnets
- Know that you need one NAT Gateway per AZ for high availability

## Conclusion

In this lab, you've successfully built a multi-tier VPC architecture with VPC peering, NAT Gateways, and VPC endpoints. These are fundamental networking concepts for the AWS Solutions Architect Associate exam. By understanding how these components work together, you'll be better prepared to design secure and scalable network architectures in AWS.

## Additional Resources

- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [VPC Peering Guide](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [NAT Gateways Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [VPC Endpoints Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-endpoints.html)