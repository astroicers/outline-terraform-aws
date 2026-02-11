# Guide for Using outline-terraform-aws

This project deploys [Outline Wiki](https://github.com/outline/outline) on AWS using Terraform and Ansible.

## Architecture

All services run on a single EC2 instance for cost efficiency (~$9/month):

- **EC2**: Outline app (Node.js + PM2), PostgreSQL, Redis, Nginx
- **S3**: File uploads storage
- **VPC**: Network isolation with security group

PostgreSQL and Redis run locally on the EC2 instance (bound to 127.0.0.1), eliminating the need for expensive RDS (~$13/month) and ElastiCache (~$12/month) managed services.

## Setup

### Pre-requisite Software Installation

1. Ensure that [Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) and [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) are installed on your system.

   ```bash
   # Example command to install Terraform
   sudo apt-get install terraform

   # Example command to install Ansible
   sudo apt-get install ansible
   ```

### Creating the `secret.tf` File

2. Refer to `secret.tf.demo` to create your `secret.tf`.
   - `secret.tf` will hold secret variables related to your AWS account.
   - **Security tip**: Set `ssh_allowed_cidr` to your IP (e.g. `"203.0.113.50/32"`) to restrict SSH access.

## Build

### Running Terraform

3. Use the following commands to initialize and apply your Terraform configuration.

   ```bash
   terraform init
   terraform apply
   ```

4. After Terraform executes successfully, point your `DOMAIN` DNS record to the created EIP.
   - For instance, if the EIP is `1.2.3.4`, set your `example.com` A record to `1.2.3.4`.

## AWS S3 Permissions Setup

5. Ensure that your S3 Bucket has the correct permissions set. For detailed setup steps, refer [here](https://docs.getoutline.com/s/125de1cc-9ff6-424b-8415-0d58c809a40f#h-permissions).

## Cost Comparison

| Component | Before (managed) | After (local) |
|-----------|------------------|---------------|
| EC2       | ~$8.50/month     | ~$8.50/month  |
| Database  | ~$13/month (RDS) | $0 (local)    |
| Cache     | ~$12/month (ElastiCache) | $0 (local) |
| S3        | ~$0.50/month     | ~$0.50/month  |
| **Total** | **~$34/month**   | **~$9/month** |

## References

- [Outline Github Repository](https://github.com/outline/outline)
- [Vinelab Ansible Redis](https://github.com/Vinelab/ansible-redis/tree/master)
- [Outline-Terraform-Ansible project by rjsgn](https://github.com/rjsgn/outline-terraform-ansible)
