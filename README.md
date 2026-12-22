# VPC-Traffic-Flow-and-Security
A project based off a project template from Nextwork.ai using AWS services.

### December 2026

### ✍️ What are we here to do today?

In this project, I will demonstrate the ability to manage the flow of network traffic inbound and outbound of a VPC network. I'm doing this project to learn additional aspects of AWS's VPC configurations which includes the creation of subnets, internet gateways, route tables, managing security groups, and Network ACLs

<img width="1485" height="812" alt="image" src="https://github.com/user-attachments/assets/07c276dd-c826-429a-a93e-2a6f24d85b42" />

### ✍️ What are we doing in this step?

In this step, I will create a VPC, establish subnets within it, and create an internet gateway to connect the VPC to the internet.

### ✍️ What are we doing in this step?

In this step, I will create a route table because it will allow for me to control the routing of traffic within my VPC.

## What is Amazon VPC?

Amazon VPC is an isolated network for deploying instances, creating subnets, etc., and it is useful because it allows resources to be isolated from one another and enables the IAM user to establish a clear network organization.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to deploy subnets, create Network ACLs and security groups, connect an internet gateway, and route traffic from it to other resources using a route table

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was the difference in granularity between some of the security options in a VPC, such as the difference between a security group and a network ACL. This gave me insight into how certain security measures are stacked and how a VPC provides many advantages, security-wise.

### This project took me...

This project took me approximately 2 hours

## Route tables

Route tables are lists of routes that traffic can take within an internal network.

Routes tables are needed to make a subnet public because it routes out-bound traffic onto the internet, giving users who exist outside the VPC to connect to and receive resources from instances inside.

### Route destination and target

Routes are defined by their destination and target, which mean the ip address ranges that the traffic is being sent towards and the path it'll take.

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0 and a target of igw-048f7cb6d4c7ac8c1

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/0780a0e6-e986-4bba-b55b-16a2e5ebfc9a" />


### ✍️ What are we doing in this step?

In this step, I will create a security group for my EC2 instance in my VPC's subnet because it will teach me how to filter traffic inbound to a specific resource.



## Security groups

Security groups are ways to filter traffic down to the protocol and Ip addresses to limit who has access to a specific resource

### Inbound vs Outbound rules

Inbound rules are rules that apply to data coming from an outside source into the instance. I  configured an inbound rule that allows all incoming HTTP requests.

Outbound rules are rules that apply to data coming from an instance. By default, my security group's outbound rule are custom TCP responses to the internet Gateway

### ✍️ What are we doing in this step?

In this step, I will create a Network ACL because it will elevate the VPC's security

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/27cf967d-cf1f-415d-8bca-a0e897b3c372" />


## Network ACLs

Network ACLs are filters and data packet inspection for subnets that consists of a list of rules that incoming and exiting data must follow in order to pass.

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that security groups work on an instance by instance basis and must be established for every new instance. Network ACLs work on entire subnets.

### Default vs Custom Network ACLs

Similar to security groups, network ACLs use inbound and outbound rules

By default, a network ACL's inbound and outbound rules will deny all traffic unless specified otherwise.

In contrast, a custom ACL’s inbound and outbound rules are automatically set to allow and deny specific traffic.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/ee76dd16-ec7c-435b-8243-1e7cbe64d7b9" />

## Tracking VPC Resources

I created additional VPCs, Internet Gateways and security groups. Instead of my usual region, I used US-West-1 (N. California). Teams would use multiple regions to deploy redundant systems for system failure preparedness, and increase availability while decreasing latency.

EC2 Global View is a tool where you can find my VPC resources. I could even narrow down my search by attributes and tags like resource type, region, etc. Without EC2 Global View, you'd have to manually search through each of the VPCs in the dashboard while searching through the resources within them: subnets, internet gateways, Network ACLs, Security groups, etc.

Now that I've learnt about EC2 Global View, I'd use it again to quickly search through all of the resources within my network across the regions deployed to.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/40e51b0f-946a-4dd6-aa94-f8be43bdef47" />

### Commands used for VPC, internet gateway, and security group creation using AWS's Cloudshell CLI

1. aws ec2 create-vpc --cidr-block 10.0.0.0/24 --query "Vpc.VpcId" --output text --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=new-region-VPC}]' --region us-west-1

2. aws ec2 create-internet-gateway --query "InternetGateway.InternetGatewayId" --output text --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value="new-region-IG"}]' --region us-west-1

3. aws ec2 create-security-group --query "GroupId" --output text  --description "New SG created to test creating an SG in another Region." --group-name new-region-sg --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value="new-region-sg"}]' --region us-west-1

**us-west-1 is (N. California). Current region is us-east-1**


## Key Takeaways

- The CIDR block for a route table must be the same as the CIDR block for the VPC so that it covers all possible addresses in the space.
- Network ACLs are stateless, so there is no reliance on previous traffic and context.
- Within the Target for a route table's routes: igw-xxxxxx: Means the traffic is routed to the internet via the Internet Gateway.
  local: Means the traffic stays within the VPC, allowing internal communication between resources.

<img width="357" height="648" alt="image" src="https://github.com/user-attachments/assets/c6e968b2-5de1-44be-9227-f5570f75c6b3" />
