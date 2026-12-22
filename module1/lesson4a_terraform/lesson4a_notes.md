# Lesson 4A Notes: Terraform

> Built in **us-east-1** instead of eu-west-1, per Theo's instruction.
> My class folder is named `Terraform4` (the assignment calls it `class5`).
> It holds only `0-auth.tf` and `1-vpc.tf`.

## What Terraform did

`terraform init` read my `0-auth.tf`, downloaded the AWS provider
(hashicorp/aws v3.76.1) into the `.terraform` folder,
and recorded the version in `.terraform.lock.hcl`.

`terraform plan` compared my `.tf` files to what already exists in AWS.
It showed `Plan: 1 to add, 0 to change, 0 to destroy`,
and nothing was built until I read it and typed `yes` at `terraform apply`.

The resource was `aws_vpc.app1`: `aws_vpc` is the type of thing to build,
and `app1` is my label for it in the code.
Apply created it in 4 seconds with CIDR `10.32.0.0/16`,
and AWS gave it the ID `vpc-0908ef59beeb05685`.
The console shows the same ID, with the Name tag `app1`.

The state lives in `terraform.tfstate` inside my local Terraform4 folder.
It is Terraform's record that `aws_vpc.app1` is `vpc-0908ef59beeb05685`.
It stays out of GitHub, and I must not delete it,
because next class keeps building on this VPC.

What went wrong: Windows Smart App Control blocked Chocolatey's
`terraform` shortcut ("Permission denied").
I fixed it by adding the real Terraform folder to my PATH in `~/.bashrc`.
I also saved `1-vpc.tf` inside `.terraform/providers` by accident,
where Terraform ignores it, and moved it up next to `0-auth.tf`.

## Mistakes I made

- Created `1-vpc.tf` while the `.terraform` provider folder was selected,
  so the file landed in the wrong folder.
- Changed the region in `0-auth.tf` without being sure which one the lab wanted.
- Ran `terraform destroy` in the class folder before building anything.
  It destroyed 0 resources, but I now know never to run it there.
- Named a file `1-VPC.TF`. Terraform only reads lowercase `.tf` files.
- Left the template blank `"____"` as my resource label in the BAM file.
  Terraform accepted it, so I caught it by reading the plan.
- Started a second command while `terraform destroy` was still waiting
  for `yes`, and ran into the state lock.

7. My app1 VPC was deleted outside Terraform
   (it was gone from the console by 3:40 PM).
   Terraform's state still listed `aws_vpc.app1`,
   so state and reality no longer matched.
   `terraform plan` caught it: 1 to add.
   `terraform apply` rebuilt it with a new ID,
   `vpc-0908ef59beeb05685`, and I retook
   `tf_apply.jpg` and `tf_vpc_console.jpg`.

## Commands I now know by heart

- `whoami && date`: proves who ran the commands and when
- `terraform version`: shows Terraform and provider versions
- `terraform init`: downloads the provider and sets up the folder
- `terraform fmt`: cleans up the spacing in my `.tf` files
- `terraform validate`: checks my code for errors
- `terraform plan`: shows what will change, without changing anything
- `terraform apply`: builds what the plan showed, after I type `yes`
- `terraform state list`: lists what Terraform is tracking
- `terraform state show aws_vpc.app1`: shows one resource's details
- `terraform destroy`: deletes everything in this folder's state
- `pwd`: shows which folder I'm in before I destroy anything

## BAM_8.1: my own VPC (built, checked, destroyed)

- Folder: `bam8_mine`, next to Terraform4, with its own `0-auth.tf` and `1-vpc.tf`
- Resource: `aws_vpc.mine`
- VPC ID: `vpc-00a0433f86ff61bfa`
- CIDR: `10.170.0.0/16` (my Week 7 design VPC)
- Owner tag: `EMONIE`. The example used Chewbacca,
  but Theo told the class to use our own values.
- Result: `Destroy complete! Resources: 1 destroyed.`
  and `terraform state list` came back empty.

Why a separate folder keeps the class VPC safe:
each folder has its own `terraform.tfstate`, and `destroy` only deletes
what is listed in the state of the folder I run it in.
`bam8_mine`'s state only knew about `aws_vpc.mine`,
so `app1` in Terraform4 could not be touched.
I ran `pwd` first, and the destroy plan named only `aws_vpc.mine`.

Screenshot: `BAM_8.1.jpg`, three screens stacked top to bottom:
state show with my CIDR and `whoami && date`, the Owner tag,
then destroy and the empty state list.
