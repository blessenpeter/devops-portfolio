# VPC across two Availability Zones with a NAT gateway (Terraform)

Builds an AWS network with public and private subnets in two Availability Zones, a NAT gateway for outbound traffic from the private subnets, and a public web server.

## What it creates (21 resources)
- VPC (`10.0.0.0/16`) with two public and two private subnets, one of each in `eu-west-2a` and `eu-west-2b`
- Internet gateway, a public route table with a route to it, and a private route table
- NAT gateway with an Elastic IP in a public subnet, and a route to it from the private route table
- Four route table associations, one for each subnet
- Security group with separate rule resources: inbound HTTP (80) from anywhere, inbound SSH (22) from one address range, all outbound
- EC2 instance (`t3.micro`) in a public subnet with a public IP, running nginx installed by `user_data`

## Design notes
- **NAT gateway:** instances in the private subnets have no public IP address. Their outbound traffic goes through the NAT gateway, and nothing on the internet can open a connection to them.
- **One NAT gateway:** a single NAT gateway keeps the cost down. If its Availability Zone fails, the private subnets in the other zone lose outbound access. A production network normally has one NAT gateway in each zone, each with its own private route table.
- **SSH from one address range:** port 22 is not open to `0.0.0.0/0`. The allowed range is the variable `ssh_cidr`, which has no default, so it must be supplied at run time.
- **No secrets or local values in Git:** `terraform.tfvars`, the state files and the saved plan are ignored.
- **`depends_on`:** the NAT gateway waits for the internet gateway, and the instance waits for the internet route and the egress rule, so the boot-time install never races them.
- **AMI lookup:** a data source finds the newest Amazon Linux 2023 image published by Amazon, so no AMI ID is hard-coded.

## Usage
Create `terraform.tfvars` with the address range allowed to use SSH:

```hcl
ssh_cidr = "203.0.113.10/32"
```

```bash
terraform init
terraform plan -out=tfplan
terraform apply tfplan
curl -i $(terraform output -raw web_url)
terraform destroy
```

A NAT gateway is charged by the hour, so destroy the resources after testing.

## Result
```
$ terraform plan
...
Plan: 21 to add, 0 to change, 0 to destroy.
```

Applied (21 resources added), checked from the terminal and destroyed (21 resources destroyed).

## Files
| File | Contents |
|---|---|
| `main.tf` | Provider, VPC, subnets, gateways, routing, security group, AMI lookup and the EC2 instance |
| `variables.tf` | Inputs (project name, region, CIDR blocks, Availability Zones, SSH address range) |
| `outputs.tf` | IDs, AMI details, the web URL and the public address of the NAT gateway |
