# Module 1, Lesson 4A: Terraform

> Built in **us-east-1** instead of eu-west-1, per Theo's instruction.
> My class folder is named `Terraform4` (the assignment calls it `class5`).
> It holds only `0-auth.tf` and `1-vpc.tf`.

## Terraform build evidence

| Item | Value |
|------|-------|
| Date | 2026-12-21 |
| Time zone | America/New_York (EST) |
| Region | us-east-1 (N. Virginia) |
| Resource | `aws_vpc.app1` |
| VPC ID | `vpc-0908ef59beeb05685` |
| CIDR | `10.32.0.0/16` |
| Terraform version | v1.17.3 |
| AWS provider version | hashicorp/aws v3.76.1 |
| Plan result | `Plan: 1 to add, 0 to change, 0 to destroy.` |
| Apply result | `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.` |
| Screenshots | `screenshots/tf_apply.jpg`, `screenshots/tf_vpc_console.jpg` |

The VPC ID matches in `tf_apply.jpg` and `tf_vpc_console.jpg`.
The class VPC and its `terraform.tfstate` were **not** destroyed.

## Checklist

| Item | File | Done? |
|------|------|-------|
| Week 7, including BAM_7.1–7.7 (teardown ticket due Dec 8) | — | _Yes / No_ |
| Terraform prerequisite check | `screenshots/tf_prereq_check.jpg` | Yes |
| Terraform build (class VPC `aws_vpc.app1`) | `screenshots/tf_apply.jpg` | Yes |
| Console screenshot | `screenshots/tf_vpc_console.jpg` | Yes |
| Notes | `lesson4a_notes.md` | Yes |

## BAM_8.1: my own Terraform VPC (extra credit)

| Item | Value |
|------|-------|
| Folder | `bam8_mine` (next to the class folder) |
| Resource | `aws_vpc.mine` |
| VPC ID | `vpc-00a0433f86ff61bfa` |
| CIDR | `10.170.0.0/16` |
| Owner tag | `EMONIE` |
| Destroy result | `Destroy complete! Resources: 1 destroyed.` |
| State list after destroy | empty |
| Screenshots | `screenshots/BAM_8.1.jpg` |

## Screenshots

![Prerequisite check](screenshots/tf_prereq_check.jpg)
![Terraform apply, state list and state show](screenshots/tf_apply.jpg)
![app1 in the VPC console](screenshots/tf_vpc_console.jpg)
![BAM_8.1: state show, Owner tag, destroy and empty state list](screenshots/BAM_8.1.jpg)
