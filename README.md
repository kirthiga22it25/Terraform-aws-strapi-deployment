**Terraform AWS Strapi Deployment**

This project demonstrates deploying a Strapi CMS application on AWS EC2 using Terraform. The goal was to automate cloud infrastructure and host a functional Strapi application efficiently.

**Infrastructure Setup:**

Defined EC2 instance, security groups, and key pairs in Terraform files (main.tf, variables.tf, outputs.tf, terraform.tfvars).

Initialized Terraform with terraform init, reviewed with terraform plan, and applied resources with terraform apply.

**Strapi Setup on EC2**:

Installed Node.js to support Strapi.

Created Strapi app using npx create-strapi-app, selecting SQLite, TypeScript, and example content.

Configured .gitignore to exclude node modules, build folders, logs, and Terraform state files.

**Git and GitHub:**

Committed clean project to Git with proper .gitignore.

Removed large Terraform provider files to avoid GitHub size limits.

Pushed code to a new GitHub repository on the main branch.

This project provides hands-on experience with Terraform, AWS EC2, Node.js, Strapi, and Git, demonstrating a clean, automated DevOps workflow.

**Author: Kirthiga
License: Educational purposes**
