# Task: Introduction to Terraform – AWS Infrastructure as Code (IaC)

## Objective

Learn the fundamentals of Terraform and understand how to manage AWS infrastructure programmatically using Infrastructure as Code (IaC). Explore Terraform configuration, AWS integration, state management, resource dependencies, variables, outputs, and advanced Terraform concepts.

## Concepts Covered

### 1. Introduction to Terraform and IaC
- Introduction to Terraform and its purpose.
- Understanding Infrastructure as Code (IaC).
- Benefits of managing infrastructure through code instead of manual configuration.
- Understanding Terraform architecture and its workflow.
- Introduction to Providers and AWS integration.
- Understanding HCL (HashiCorp Configuration Language).

### 2. Terraform Project Structure and Configuration
- Understanding Terraform project structure and configuration files.
- Role of `main.tf`, `provider.tf`, `variables.tf`, `terraform.tfvars`, and `outputs.tf`.
- Configuring the AWS Provider and AWS region.
- Defining AWS resources using Terraform resource blocks.
- Understanding resource types, resource names, arguments, and attributes.
- Managing resource metadata using AWS tags.

### 3. AWS CLI and IAM Configuration
- Configuring AWS CLI using a named profile.
- Connecting Terraform with AWS using the configured AWS profile.
- Understanding AWS IAM users, groups, and policies.
- Understanding IAM permissions and the principle of least privilege.
- Verifying AWS identity using `aws sts get-caller-identity`.

### 4. Terraform Variables and Outputs
- Understanding input variables and their purpose.
- Declaring variables using `variables.tf`.
- Assigning variable values using `terraform.tfvars`.
- Understanding default variable values.
- Passing variable values through the CLI using the `-var` argument.
- Understanding the difference between variables and local values.
- Defining outputs using `outputs.tf`.
- Displaying resource information using Terraform outputs.
- Understanding sensitive outputs and Terraform expressions.

### 5. Terraform State Management
- Understanding Terraform State and its importance.
- Understanding how Terraform tracks existing infrastructure.
- Difference between Terraform configuration, state, and actual infrastructure.
- Understanding the `terraform.tfstate` file.
- Managing state using Terraform state commands:
  - `terraform state list`
  - `terraform state show`
  - `terraform state mv`
  - `terraform state rm`
- Understanding Local State and Remote State.
- Benefits and limitations of local and remote state management.
- Understanding the importance of state security and collaboration.

### 6. Terraform Commands and Workflow
- Understanding essential Terraform commands:
  - `terraform init` – Initialize the working directory.
  - `terraform fmt` – Format Terraform configuration files.
  - `terraform validate` – Validate configuration syntax and structure.
  - `terraform plan` – Preview proposed infrastructure changes.
  - `terraform apply` – Apply approved infrastructure changes.
  - `terraform output` – Display output values.
  - `terraform show` – Display the current state or saved plan.
  - `terraform state list` – List tracked resources.
  - `terraform destroy` – Destroy Terraform-managed infrastructure.
- Understanding the Terraform execution workflow.
- Understanding the purpose of the `.terraform` directory and `.terraform.lock.hcl` file.
- Understanding provider version management and dependency locking.

### 7. Terraform Resource Dependencies
- Understanding resource dependencies and dependency graphs.
- Learning how Terraform determines the order of resource creation and destruction.
- Understanding Implicit Dependencies through resource references.
- Understanding Explicit Dependencies using the `depends_on` meta-argument.
- Difference between implicit and explicit dependencies.
- Understanding why implicit dependencies are generally preferred.

### 8. Advanced Terraform Concepts
- **Count:** Creating multiple instances of the same resource using the `count` meta-argument.
- Understanding `count.index` and resource indexing.
- **For_each:** Creating multiple resource instances based on collections.
- Understanding `each.key` and `each.value`.
- Difference between `count` and `for_each`.
- **Modules:** Understanding reusable Terraform configuration and modular project structure.
- Benefits of modules, including reusability, standardization, and maintainability.
- **Workspaces:** Managing multiple Terraform state instances for environments such as Development, Testing, and Staging.
- Understanding workspace commands:
  - `terraform workspace list`
  - `terraform workspace new`
  - `terraform workspace select`
  - `terraform workspace show`
- Understanding Terraform Drift and differences between configuration and actual infrastructure.
- Identifying infrastructure drift using `terraform plan`.
- **Terraform Import:** Associating existing AWS resources with Terraform state.
- Understanding modern Terraform import blocks.
- **Terraform Lifecycle:** Controlling resource creation, replacement, updates, and destruction.
- Understanding lifecycle settings:
  - `prevent_destroy`
  - `create_before_destroy`
  - `ignore_changes`
  - `replace_triggered_by`

## Technologies and Tools Used

- Terraform
- HCL (HashiCorp Configuration Language)
- Amazon Web Services (AWS)
- AWS IAM
- AWS CLI
- Amazon S3
- Visual Studio Code
- PowerShell

## Practical Work and Learning Outcome

- Created and organized a Terraform project with separate configuration files.
- Configured AWS Provider integration using an AWS CLI named profile.
- Defined an Amazon S3 bucket resource with configurable input variables and tags.
- Configured Terraform outputs to retrieve resource information.
- Initialized the Terraform project and installed the required AWS provider.
- Executed configuration formatting and validation.
- Reviewed infrastructure changes using `terraform plan`.
- Understood how Terraform state tracks infrastructure and how resources can be managed through state commands.
- Gained knowledge of resource dependencies, reusable modules, multiple resource instances, workspaces, drift detection, import, and lifecycle management.

Developed a foundational understanding of Terraform and Infrastructure as Code, including how to structure, validate, plan, and manage AWS infrastructure using reusable and maintainable Terraform configurations.
