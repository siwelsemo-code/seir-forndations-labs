# Module 1, Lesson 4: VPC Networking (RFC 1918 and Subnetting)

**My VPC:** `10.170.0.0/16` in `us-east-1`

## EC2 instance table (Section 5.4)

One EC2 per public subnet, port 80, all in the same VPC.
Built in the AWS console on 2026-11-30.
BAM_7.4 is a separate Terraform build from 2026-12-21, so its VPC ID is different.

| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Private IPv4 | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|----------|--------------|-----------|----|--------------------------------|--------------|--------|-------------|-----------------|------------|-------------|
| A | 2026-11-30 | America/New_York (EST) | us-east-1a | 10.170.1.0/24 | 10.170.1.29 | vpc-0c651d9b09d04aa2e | i-050a3fe7beb9e1994 | ec2-13-219-228-157.compute-1.amazonaws.com | `screenshots/public_subnet_a.jpg` | Yes, 2026-12-01 12:05 AM |
| B | 2026-11-30 | America/New_York (EST) | us-east-1b | 10.170.2.0/24 | 10.170.2.124 | vpc-0c651d9b09d04aa2e | i-04fc0009010905594 | ec2-3-83-225-72.compute-1.amazonaws.com | `screenshots/public_subnet_b.jpg` | Yes, 2026-12-01 12:05 AM |
| C | 2026-11-30 | America/New_York (EST) | us-east-1c | 10.170.3.0/24 | 10.170.3.78 | vpc-0c651d9b09d04aa2e | i-07eb3d6fe10b5efe1 | ec2-54-164-174-194.compute-1.amazonaws.com | `screenshots/public_subnet_c.jpg` | Yes, 2026-12-01 12:05 AM |

## Evidence table (Section 8)

| Item | File | Done? |
|------|------|-------|
| Bahga section 2.6 | — | _Yes / No_ |
| `RFC_1918_Explanation.md` | — | _Yes / No_ |
| Maarek SAA Section 27 | `screenshots/Maarek_Section27_quiz.jpg` | _Yes / No_ |
| Subnet Mask - Explained video | — | _Yes / No_ |
| Professor Messer Network+ 1.6 and 1.7 | — | _Yes / No_ |
| Network architecture | `network_architecture_Siwel.txt` | Yes |
| Class EC2 lab in my VPC: port 80, one per public subnet | `screenshots/public_subnet_a.jpg`, `public_subnet_b.jpg`, `public_subnet_c.jpg` | Yes |
| EC2 instance table (Section 5.4) | in this README | Yes |
| Notes: how I put each EC2 in a different subnet | `lesson4_notes.md` | Yes |
| Cisco Binary Game | `screenshots/binary_game_high_score.jpg` | Yes |
| Subnetting practice (20 questions) | `subnetting_practice_Siwel.txt` | In progress |

- **My binary game high score:** 5750 (Level 3)
- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** _fill in_
- **My VPC CIDR and region:** `10.170.0.0/16` in `us-east-1`
- **The hardest part of the design, in 2–3 sentences:** _fill in_

## Extra credit (BAM) evidence table

| Item | Screenshot | Done? |
|------|------------|-------|
| BAM_7.1 `check_my_vpc.py`: PLAN OK + overlap test | `screenshots/BAM_7.1.jpg` | Yes |
| BAM_7.2 Jira backlog | `screenshots/BAM_7.2a.jpg`, `BAM_7.2b.jpg` | Yes |
| BAM_7.3 change request, approved | `screenshots/BAM_7.3a.jpg`, `BAM_7.3b.jpg` | Yes |
| BAM_7.4 private tiers, Resource map, deleted | `screenshots/BAM_7.4.jpg` | Yes |
| BAM_7.5 teardown ticket | `screenshots/BAM_7.5.jpg` | Yes |
| BAM_7.6 `vpc_to_jira.py` | `screenshots/BAM_7.6.jpg` | Yes |
| BAM_7.7 runbook Steps 0-3, `bash -n` passes | `screenshots/BAM_7.7.jpg` | Yes |

BAM notes are in `lesson4_notes.md`.

## Screenshots

![Public subnet A](screenshots/public_subnet_a.jpg)
![Public subnet B](screenshots/public_subnet_b.jpg)
![Public subnet C](screenshots/public_subnet_c.jpg)
![BAM_7.1 PLAN OK](screenshots/BAM_7.1.jpg)
![BAM_7.2 backlog](screenshots/BAM_7.2a.jpg)
![BAM_7.2 subnet task](screenshots/BAM_7.2b.jpg)
![BAM_7.3a change request](screenshots/BAM_7.3a.jpg)
![BAM_7.3b approval](screenshots/BAM_7.3b.jpg)
![BAM_7.4 Resource map](screenshots/BAM_7.4.jpg)
![BAM_7.5 teardown ticket](screenshots/BAM_7.5.jpg)
![BAM_7.6 tickets created](screenshots/BAM_7.6.jpg)
![BAM_7.7 runbook Steps 0-3](screenshots/BAM_7.7.jpg)
