# TERRAFORM

Terraform is an **Infrastructure as Code** (IaC) tool by HashiCorp that lets you:
    -> Define infrastructure using code
    -> Create, update, and delete infrastructure safely
    -> Work across multiple cloud providers

**Core Components:**

1. Provider – Tells Terraform where to create infra
2. Resource – What you want to create
3. State – Tracks what exists
4. Terraform CLI – Executes actions

**How Terraform Works:**
.tf files -> terraform init -> terraform plan -> terraform apply

**Note:** Terraform compares desired state (code) vs current state (state file).

**Key Files:**
1. *main.tf* -> Resources
2. *variables.tf* -> Input variables
3. *outputs.tf* -> Output variables
4. *terraform.tfstate* -> Current infra state

**Note:** Terraform automatically refreshes state during: *terraform plan* and *terraform apply* not during terraform init.

*terraform init* Downloads provider plugins, modules, configures the backend (local / S3 / remote), prepares the working directory for Terraform commands