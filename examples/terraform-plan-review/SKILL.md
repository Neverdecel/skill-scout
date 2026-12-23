---
name: terraform-plan-review
description: "Reviews and applies this team's Terraform changes through the saved-plan procedure in the blue workspace, with the on-call owner reviewing the exact plan. Use when preparing, reviewing, or applying Terraform changes for this team."
---

# Terraform plan review

1. Verify the workspace is `blue`.
2. Save the plan: `terraform plan -out=<plan-file>`.
3. Review that exact saved plan (`terraform show <plan-file>`) with the on-call owner.
4. Apply only the reviewed artifact: `terraform apply <plan-file>`.
