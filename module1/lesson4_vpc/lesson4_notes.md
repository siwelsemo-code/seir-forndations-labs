# Lesson 4 Notes: VPC Networking

My VPC: `10.170.0.0/16` in `us-east-1`.
I built the class EC2 lab in the console on Nov 30.
On Dec 21 I made a second build with Terraform for BAM_7.4.

## How I put each EC2 in a different public subnet

I launched the three instances one at a time
in the EC2 console.
In the launch steps, under **Network settings**,
I chose my VPC, `vpc-0c651d9b09d04aa2e`,
and a different public subnet each time:
- A: 10.170.1.0/24 in us-east-1a, private IP 10.170.1.29
- B: 10.170.2.0/24 in us-east-1b, private IP 10.170.2.124
- C: 10.170.3.0/24 in us-east-1c, private IP 10.170.3.78

Each private IP is inside its own subnet's range,
which proves where the instance landed.

Each instance got a public IPv4 address because
auto-assign public IP was on when I launched it.

Before the port 80 page would load, I needed:
- an Internet Gateway attached to my VPC,
- a public route table with `0.0.0.0/0 -> IGW`,
  associated with all three public subnets,
- DNS hostnames turned on in the VPC,
  so each instance got a Public IPv4 DNS name,
- a security group in my VPC that allows HTTP port 80,
- the class User Data script, which makes the web page.

### What went wrong, and how I fixed it

- My security group allowed port 80 and port 22
  from anywhere (`0.0.0.0/0`).
  The assignment says My IP only.
  In my Dec 21 build I allowed port 80
  from my own IP only (`/32`) and left port 22 closed.
- _(Siwel: add anything else that went wrong on Nov 30.)_

## BAM section

Instance ID: `i-050a3fe7beb9e1994`
(instance A from Nov 30, us-east-1a).
My EC2 screenshots are browser pages,
so there is no `ec2-metadata` terminal screenshot.

### BAM_7.1: check_my_vpc.py

Before running the script, I worked out
two subnets by hand:
- public-a `10.170.1.0/24`
- private1-a `10.170.11.0/24`

For both: 32 - 24 = 8 host bits.
2^8 = 256 total addresses.
256 - 5 = 251 AWS usable.
Mask = 255.255.255.0.
The script agreed on both.

To break it, I changed public-b
to `10.170.0.0/16`. The script printed:

```
public-b 10.170.0.0/16 OVERLAPS public-c 10.170.3.0/24
```

plus 7 more OVERLAPS lines, then `PLAN FAILED`.
A /16 covers the whole VPC,
so it overlapped every other subnet.
I put it back to `10.170.2.0/24`
and got `PLAN OK` again.

Screenshot: `screenshots/BAM_7.1.jpg`

### BAM_7.2: Jira backlog

Space name: `SEIR-Net_Siwel`
Space key: `SNS`

**Jira items**

| Key | Type | Summary | Story points |
|-----|------|---------|--------------|
| SNS-1 | Epic | Build us-east-1 VPC (10.170.0.0/16) | — |
| SNS-2 | Story | As the public tier, I need 3 public subnets in 3 AZs so users can reach my web servers from the internet | 3 |
| SNS-3 | Story | As the application tier, I need 3 private subnets in 3 AZs so the app survives an AZ outage | 3 |
| SNS-4 | Story | As the database tier, I need 3 private subnets in 3 AZs so the data stays private and survives an AZ outage | 3 |
| SNS-5 | Task | [Shared] VPC week7-vpc — 10.170.0.0/16 — us-east-1 | 1 |
| SNS-6 | Task | [Shared] Internet Gateway week7-igw | 1 |
| SNS-7 | Task | [Shared] Route table week7-private-rt | 2 |
| SNS-8 | Task | [Public] Route table week7-public-rt | 2 |
| SNS-9 | Task | [Public] Subnet public-a — 10.170.1.0/24 — us-east-1a | 1 |
| SNS-10 | Task | [Public] Subnet public-b — 10.170.2.0/24 — us-east-1b | 1 |
| SNS-11 | Task | [Public] Subnet public-c — 10.170.3.0/24 — us-east-1c | 1 |
| SNS-12 | Task | [Private1] Subnet private1-a — 10.170.11.0/24 — us-east-1a | 1 |
| SNS-13 | Task | [Private1] Subnet private1-b — 10.170.12.0/24 — us-east-1b | 1 |
| SNS-14 | Task | [Private1] Subnet private1-c — 10.170.13.0/24 — us-east-1c | 1 |
| SNS-15 | Task | [Private2] Subnet private2-a — 10.170.21.0/24 — us-east-1a | 1 |
| SNS-16 | Task | [Private2] Subnet private2-b — 10.170.22.0/24 — us-east-1b | 1 |
| SNS-17 | Task | [Private2] Subnet private2-c — 10.170.23.0/24 — us-east-1c | 1 |
| SNS-18 | Task | Teardown: no lab VPCs left in my AWS account | 1 |
| SNS-19 | Task | CR: Build us-east-1 VPC 10.170.0.0/16 | 2 |

Screenshots: `screenshots/BAM_7.2a.jpg`
and `screenshots/BAM_7.2b.jpg`

### BAM_7.3: change request

CR key: `SNS-19`
Reviewer: Jason Cook

I had already built and deleted this network on Dec 21,
before I wrote the CR. The CR says so.

Jason's question:
"Why did you use (10.170.0.0/16) in us-east-1?"

My answer: "It doesn't overlap your other networks!"

Approved by Jason Cook on Dec 22, 2026.

_Still to add: the CR I reviewed
(name, CR key, and the question I asked)._

Screenshots: `screenshots/BAM_7.3a.jpg` (the CR)
and `screenshots/BAM_7.3b.jpg` (the approval)

### BAM_7.4: private tiers, then roll back

I added the six private subnets
and a private route table with Terraform
(`6-private.tf`), in my week7 VPC:
- private1-a/b/c: 10.170.11/12/13.0/24
- private2-a/b/c: 10.170.21/22/23.0/24
- `week7-private-rt` has only the local route.
  There is no `0.0.0.0/0 -> IGW`.

The Resource map showed 9 subnets,
the public and private route tables,
and the IGW, connected only to the public table.

VPC ID: `vpc-092e0cc08d2a14646`
This is not the same VPC as Section 5.
I had already deleted that one,
so I built my design again with Terraform.

What was wrong or missing in my plan:
my plan listed subnets and routes,
but not the security group egress rule
or DNS hostnames.
I only found those when I built it.

Mistakes I made during this build:

- I typed my IP in `cidr_blocks` without quotes.
  Terraform said "Invalid number literal".
  A CIDR is text, so it needs `" "`.
- I saved a route file but the tab still showed the
  unsaved dot, so `validate` did not check it.
  Terraform only reads saved files.
- I created `6-private.tf` while my terminal
  was in the wrong folder (`Terraform4`).
  Terraform said "Reference to undeclared resource".
  I moved the file to `week7_ec2`.
  Lesson: run `pwd` before every Terraform command.
- Amazon released a new Amazon Linux image
  while my instances were running.
  Because of `most_recent = true`, the plan wanted
  to replace all three instances (3 to destroy).
  I read the plan, stopped, and added
  `lifecycle { ignore_changes = [ami] }`.
- I typed `YES` at the apply prompt.
  Terraform cancelled. It only accepts `yes`.

How I deleted it: `terraform destroy`
in the `week7_ec2` folder (26 destroyed).
Terraform deleted things in dependency order:
the instances and the IGW first,
then the subnets and the security group,
and the VPC last.
AWS did not refuse anything,
because nothing was left inside the VPC
when Terraform got to it.
I checked afterwards: no instances,
volumes, Elastic IPs or NAT gateways left.

Screenshot: `screenshots/BAM_7.4.jpg`

### BAM_7.5: teardown ticket

Ticket: `SNS-18`, label `teardown`, 1 story point.
Due date: Dec 23, 2026.
Theo gave us this date. It replaces the date
in the original posting.

I checked us-east-1 on Dec 22, 2026 at 8:59 AM ET:
- no `balerica-vpc` and no 10.170.0.0/16 VPC
- no running instances
- no NAT gateways or Elastic IPs

I kept `app1` (10.32.0.0/16) on purpose.
It is the Week 8 class VPC we were told to keep.
My default VPC is also still there.
Then I moved the ticket to Done.

Screenshot: `screenshots/BAM_7.5.jpg`

### BAM_7.6: vpc_to_jira.py

Space name: `SEIR-NetCode_Siwel`
Space key: `SEIR`
Epic: `SEIR-1`
Tasks: `SEIR-2` to `SEIR-15` (14 tasks)

I ran `--verify` first (Jira OK),
then created the tickets once.

_Still to add: my answers to the 3 questions._

Screenshot: `screenshots/BAM_7.6.jpg`
(two screenshots of the same run, joined)

### BAM_7.7: runbook Steps 0-3

I am the **Windows + Git Bash** row
of the Step 0 table.
- Step 1: AWS CLI 2.43.6.
  `aws sts get-caller-identity` returned my lab account.
  Bash 5.3.20.
- Step 2: I downloaded `create_balerica_vpc.sh`
  from the raw.githubusercontent.com address.
  It was 3,490 bytes and started with
  `#!/usr/bin/env bash`.
- Step 3: `bash -n` printed `SYNTAX OK`.

Problems: none. The file had Unix line endings,
so there was no CRLF damage to fix.
I stopped after Step 3
and did not run the script.

Screenshot: `screenshots/BAM_7.7.jpg`
