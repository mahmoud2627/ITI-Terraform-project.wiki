# Welcome to the ITI-Terraform project wiki!

## Project Description
This Terraform setup provisions a highly available web application infrastructure within AWS, using EC2 instances distributed across multiple availability zones and using NLB in front of the NGINX proxy servers to distribute incoming traffic evenly across both public subnets and ALB in front of the APACHE web servers for distributing traffic to the private web servers.

Applied Concepts
Work on "dev" workspace.
Terraform Modules.
Remote bucket for state file.
DynamoDB State Locking.
Datasource to get the image ID for ec2.
dynamic Blocks
for_each Meta-Argument
Remote-exec provisioner to install Apache or proxy in the machines.
Local-exec provisioner to print all the machine's ip to a file "all-ips.txt".
The file provisioner will transfer "index.html" to the private ec2s.
