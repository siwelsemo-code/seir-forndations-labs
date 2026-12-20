# Module 1, Lesson 4: VPC Networking (RFC 1918 and Subnetting)

**My VPC:** `10.170.0.0/16` in `us-east-1`

## EC2 instance table (Section 5.4)

One EC2 per public subnet, port 80, all in the same VPC.

| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Private IPv4 | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|----------|--------------|-----------|----|--------------------------------|--------------|--------|-------------|-----------------|------------|-------------|
| A | 2026-11-30 | _fill in_ | us-east-1a | 10.170.1.0/24 | 10.170.1.29 | vpc-0c651d9b09d04aa2e | _fill in_ | ec2-13-219-228-157.compute-1.amazonaws.com | `screenshots/public_subnet_a.png` | _fill in_ |
| B | 2026-11-30 | _fill in_ | us-east-1b | 10.170.2.0/24 | 10.170.2.124 | vpc-0c651d9b09d04aa2e | _fill in_ | ec2-3-83-225-72.compute-1.amazonaws.com | `screenshots/public_subnet_b.png` | _fill in_ |
| C | 2026-11-30 | _fill in_ | us-east-1c | 10.170.3.0/24 | 10.170.3.78 | vpc-0c651d9b09d04aa2e | _fill in_ | ec2-54-164-174-194.compute-1.amazonaws.com | `screenshots/public_subnet_c.png` | _fill in_ |

## Evidence table (Section 8)

| Item | File | Done? |
|------|------|-------|
| Bahga section 2.6 | — | _Yes / No_ |
| `RFC_1918_Explanation.md` | — | _Yes / No_ |
| Maarek SAA Section 27 | `screenshots/Maarek_Section27_quiz.jpg` | _Yes / No_ |
| Subnet Mask - Explained video | — | _Yes / No_ |
| Professor Messer Network+ 1.6 and 1.7 | — | _Yes / No_ |
| Network architecture | `network_architecture_Siwel.txt` | _Yes / No_ |
| Class EC2 lab in my VPC: port 80, one per public subnet | `screenshots/public_subnet_a.png`, `public_subnet_b.png`, `public_subnet_c.png` | Yes |
| EC2 instance table (Section 5.4) | in this README | Yes |
| Notes: how I put each EC2 in a different subnet | `lesson4_notes.md` | _Yes / No_ |
| Cisco Binary Game | `screenshots/binary_game_high_score.jpg` | _Yes / No_ |
| Subnetting practice (20 questions) | `subnetting_practice_Siwel.txt` | In progress |

- **My binary game high score:** _fill in_
- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** _fill in_
- **My VPC CIDR and region:** `10.170.0.0/16` in `us-east-1`
- **The hardest part of the design, in 2–3 sentences:** _fill in_

## Screenshots

![Public subnet A](screenshots/public_subnet_a.png)
![Public subnet B](screenshots/public_subnet_b.png)
![Public subnet C](screenshots/public_subnet_c.png)
