# Practice Module — Deploy Scalable VPC Architecture on AWS Cloud

A hands-on lab to build a two-VPC network with a bastion host, an Auto Scaling Group of web servers, and an ALB — the architecture this project's README walks through.

## Prerequisites

- AWS account with permissions for VPC, EC2, IAM, S3, CloudWatch, Route 53
- AWS CLI v2 configured
- An EC2 key pair created in your target region

## Part A — Networking foundation

1. Create the **Bastion VPC**: `192.168.0.0/16`, one public subnet.
2. Create the **App VPC**: `172.32.0.0/16`, 2 public subnets + 2 private subnets across 2 AZs.
3. Create an Internet Gateway for each VPC, attach, and add default routes (`0.0.0.0/0`) in each public subnet's route table.
4. Create a NAT Gateway in the App VPC's public subnet; add a default route from the private subnets' route table to it.
5. Create a Transit Gateway, attach both VPCs, and add routes in each VPC pointing cross-VPC traffic at the TGW.

**Checkpoint:** launch a test instance in each VPC's private/public subnet and confirm you can ping across VPCs via the TGW, and that the private instance can reach the internet only through NAT.

## Part B — Observability on the network layer

1. Create a CloudWatch Log Group with two Log Streams (one per VPC).
2. Enable VPC Flow Logs on both VPCs, targeting the corresponding log stream.
3. Confirm flow log entries start appearing within a few minutes (`ACCEPT`/`REJECT` records).

## Part C — Bastion host

1. Create a security group allowing port 22 only from your own IP (not `0.0.0.0/0` — the README's broad rule is for demo purposes only).
2. Launch the bastion EC2 instance in the Bastion VPC's public subnet with an Elastic IP.
3. SSH in and confirm you can reach an instance in the App VPC's private subnet from there.

## Part D — Golden AMI and Auto Scaling Group

1. Launch a temporary EC2 instance and run `VPC Architecture/script.sh` on it manually — read it first and note it auto-detects Amazon Linux vs Ubuntu.
2. Before running it, create the S3 bucket referenced in the script (or point it at your own) and upload an `index.html`.
3. Confirm Apache serves the page and the CloudWatch Agent is running (`systemctl status amazon-cloudwatch-agent`).
4. Stop the instance and create an AMI from it — this is your "Golden AMI."
5. Create a Launch Template using the Golden AMI, `t3.micro`, the IAM role (SSM + scoped S3 read only), and the app security group (port 80 from ALB, port 22 from bastion SG only).
6. Create the Auto Scaling Group (min 2, max 4) across the two private subnets.
7. Create a Target Group + Application Load Balancer in the public subnets, and attach the ASG to it.
8. (Optional) Point a Route 53 CNAME at the ALB DNS name.

**Checkpoint:** browsing the ALB DNS name (or your domain) serves the static site, and terminating one ASG instance triggers a replacement that also serves it correctly.

## Part E — Validation (as in the original README)

1. Log in to a private instance via the bastion host.
2. Use SSM Session Manager from the console to reach the same instance without SSH.
3. Confirm the custom memory metric is arriving in CloudWatch under the custom namespace.

## Part F — Clean up

Delete in this order to avoid dependency errors and stranded costs:

1. ALB and Target Group
2. Auto Scaling Group (this terminates its instances)
3. NAT Gateway (and release its EIP)
4. Bastion instance + its EIP
5. Transit Gateway attachments, then the Transit Gateway
6. Internet Gateways (detach, then delete)
7. Subnets, route tables, then the VPCs themselves
8. CloudWatch Log Groups and the S3 bucket, if created solely for this lab

## Review Questions

1. Why use a Transit Gateway here instead of simple VPC peering between the bastion and app VPCs?
2. What's the security reasoning for putting the ASG instances in private subnets and only exposing the ALB publicly?
3. `script.sh` grants the IAM role S3 read access "not S3 Full Access" — what's the specific risk if that instance role were compromised with full S3 access instead?
4. Why enable VPC Flow Logs to CloudWatch rather than relying on ALB access logs alone? What would Flow Logs show you that ALB logs wouldn't?
5. The Launch Template uses a Golden AMI baked with `script.sh` already run, instead of running it via user-data on every boot. What's the tradeoff (boot time vs. staleness of the AMI)?
6. If traffic outgrew a single-region ALB + ASG, what would you change first: multi-region, CloudFront in front of the ALB, or something else? Justify it.
