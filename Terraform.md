# Ideas

## S3 cross-account replication module

https://aws.amazon.com/blogs/aws/new-replicate-existing-objects-with-amazon-s3-batch-replication/
- single module
- destination account
- source account
- all in 1 account


# Misc

- [Custom Conditions](https://developer.hashicorp.com/terraform/language/expressions/custom-conditions#usage)
- [GitHub Actions // Terraform Cloud](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions)
- [Compliance](https://terraform-compliance.com/)

# Modules/Plugins

- [Registry](https://registry.terraform.io/)

# Testing

- [HashiCorp](https://www.hashicorp.com/blog/testing-hashicorp-terraform)
- [SpaceLift](https://spacelift.io/blog/terraform-test)

# Additional Tools

- [driftctl](https://github.com/snyk/driftctl)
- [tflint](https://github.com/terraform-linters/tflint)
- Security
  - [checkov](https://github.com/bridgecrewio/checkov/)
    - scans Terraform code for security issues and best practices violations.
    - It has a comprehensive library of built-in policies and is highly customizable.
  - [kics](https://github.com/Checkmarx/kics)
    - Scans Terraform code for security issues, compliance violations, and infrastructure misconfigurations.
    - It supports multiple cloud providers and is highly customizable.
  - [terrascan](https://github.com/tenable/terrascan)
    - static analysis tool that scans Terraform code for security issues.
    - It provides users with policy-as-code capabilities and supports multiple cloud providers.
  - [tfsec](https://aquasecurity.github.io/tfsec/v1.28.4/)

