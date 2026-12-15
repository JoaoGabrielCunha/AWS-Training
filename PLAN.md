# AWS Learning Plan — Starting with Cloud Practitioner (CLF-C02)

Goal: pass the certifications **and** be able to build real things on AWS.
Every week has three parts: **Theory → Hands-on lab → Exam-style practice.**

Suggested rhythm: **1 h/day on weekdays** (theory + quiz) and **2–3 h on the weekend** (lab/project). About 6 weeks.

---

## 0. The exam at a glance (CLF-C02)

| Item | Detail |
|---|---|
| Questions | 65 (50 scored + 15 unscored), multiple choice / multiple response |
| Time | 90 minutes |
| Passing score | 700 / 1000 |
| Price | ~US$100 (passing gives a 50% voucher for your next exam) |

| Domain | Weight |
|---|---|
| 1. Cloud Concepts | 24% |
| 2. Security and Compliance | 30% |
| 3. Cloud Technology and Services | 34% |
| 4. Billing, Pricing, and Support | 12% |

> Confirm against the official exam guide before booking — AWS updates guides occasionally.

---

## Week 0 — Set up safely (do this first, ~2 hours)

A badly configured account is the #1 way beginners get a surprise bill.

- [x] Create an AWS account (read the current free-tier terms).
- [x] Enable **MFA on the root user**. Then stop using root.
- [ ] Create an **IAM Identity Center** (or IAM) admin user for daily work, with MFA.
- [ ] Create an **AWS Budget** of US$5 with email alerts at 50%, 80%, 100%.
- [ ] Enable **Free Tier usage alerts** in Billing preferences.
- [ ] Pick one region and stay in it (e.g. `us-east-1` or `sa-east-1`).
- [ ] Install the **AWS CLI v2**, run `aws configure sso` (or `aws configure`), then `aws sts get-caller-identity`.
- [ ] Habit: after every lab, delete what you created and check the Billing console.

**Resources (one main course + official material)**
- AWS Skill Builder: *AWS Cloud Practitioner Essentials* and the *Official Practice Question Set* (both free).
- AWS Skill Builder *Cloud Quest: Cloud Practitioner* (game-style labs).
- One video course (Stephane Maarek on Udemy, or Andrew Brown's free freeCodeCamp course).
- One practice exam set (Tutorials Dojo or Stephane Maarek).
- Whitepapers: *Overview of Amazon Web Services*, *Well-Architected Framework* (pillars only).

---

## Week 1 — Cloud Concepts & Global Infrastructure (Domain 1)

**Theory**
- Cloud computing; IaaS / PaaS / SaaS; deployment models (cloud, hybrid, on-premises).
- 6 advantages of cloud: trade CapEx for OpEx, economies of scale, stop guessing capacity, speed and agility, stop spending on data centers, go global in minutes.
- Regions, Availability Zones, Edge Locations, Local Zones, Outposts.
- Well-Architected Framework: 6 pillars.
- Cloud Adoption Framework (CAF): 6 perspectives.
- Migration strategies: the 7 Rs.

**Hands-on**
- Explore the console: switch regions; notice global services (IAM, Route 53, CloudFront) vs regional.
- **AWS Pricing Calculator**: estimate a small web app (1 EC2 + 1 RDS + 50 GB S3).

**Practice** — [practice/week1-cloud-concepts.md](practice/week1-cloud-concepts.md) (20 questions).

---

## Week 2 — Security, IAM & Shared Responsibility (Domain 2, part 1)

**Theory**
- **Shared Responsibility Model** (security *of* the cloud vs *in* the cloud) — heavily tested.
- IAM: users, groups, roles, policies, least privilege, MFA, access keys, IAM Identity Center.
- Root user: tasks only root can do.
- AWS Organizations, SCPs, consolidated billing.
- Compliance: AWS Artifact, compliance programs.

**Hands-on lab — IAM**
1. Create a group `Developers` with `ReadOnlyAccess`.
2. Create a user in it, sign in, try to create an S3 bucket → observe *AccessDenied*.
3. Write a custom JSON policy allowing only `s3:ListBucket` and `s3:GetObject` on one bucket.
4. Create an **EC2 role** that can read S3 (used in week 3).
5. Test with the **IAM Policy Simulator**.

**Practice** — 25 questions on IAM + shared responsibility.

---

## Week 3 — Compute & Networking (Domain 3, part 1)

**Theory**
- EC2: instance families, AMIs, EBS, instance store, security groups, key pairs.
- EC2 pricing: On-Demand, Reserved Instances, Savings Plans, Spot, Dedicated Hosts.
- Elastic Load Balancing (ALB/NLB), Auto Scaling.
- Lambda, ECS, EKS, Fargate, Elastic Beanstalk, Lightsail — *when to use which*.
- VPC: public/private subnets, Internet Gateway, NAT Gateway, route tables, NACL vs Security Group.
- Route 53, CloudFront, Global Accelerator, Direct Connect, Site-to-Site VPN.

**Hands-on lab — Web server**
1. Launch a free-tier Amazon Linux instance in a public subnet.
2. Use **user data** to install Nginx and serve an `index.html`.
3. Connect via **EC2 Instance Connect** or **Session Manager**.
4. Attach the week-2 role and run `aws s3 ls` from inside the instance.
5. **Delete everything** (instance, volumes, Elastic IPs).

**Practice** — 25 questions on compute, networking, pricing models.

---

## Week 4 — Storage, Databases & More Services (Domain 3, part 2)

**Theory**
- S3: storage classes, lifecycle rules, versioning, static hosting.
- EBS vs EFS vs FSx vs S3; Storage Gateway; Snow family; AWS Backup.
- Databases: RDS, Aurora, DynamoDB, ElastiCache, Redshift, Neptune, DocumentDB.
- Integration: SQS, SNS, EventBridge, Step Functions.
- Analytics/AI (high level): Athena, Glue, Kinesis, QuickSight, SageMaker, Bedrock, Rekognition, Comprehend.
- Monitoring: CloudWatch, CloudTrail, Config, Trusted Advisor, Health Dashboard.

**Hands-on** — Project 1 (static website on S3 + CloudFront).

**Practice** — 30 "which service fits this scenario" questions.

---

## Week 5 — Security Services & Billing (Domain 2 part 2 + Domain 4)

**Theory**
- KMS, Secrets Manager, Shield, WAF, GuardDuty, Inspector, Macie, Security Hub, Detective, Cognito.
- Encryption at rest vs in transit.
- Billing: Cost Explorer, Budgets, Cost and Usage Report, cost allocation tags, Pricing Calculator.
- Support plans (Basic, Developer, Business, Enterprise On-Ramp, Enterprise) — response times, TAM.
- Marketplace, Partner Network, Professional Services, re:Post, Knowledge Center.

**Hands-on**
- Enable **CloudTrail**, do some actions, find them in Event history.
- Tag resources `Project=TreinoAWS`, activate it as a cost allocation tag.
- Group costs by service in **Cost Explorer**; review **Trusted Advisor**.
- Project 2 (serverless visitor counter).

**Practice** — 30 questions on security services + billing/support.

---

## Week 6 — Review & Mock Exams

- Day 1: Mock exam #1 (65 q / 90 min, timed).
- Day 2: Review **every** question; update [mistakes.md](mistakes.md).
- Day 3: Re-study your 3 weakest areas.
- Day 4: Mock exam #2. Day 5: review + flashcards. Day 6: Mock exam #3.
- **Book the exam when you consistently score ≥ 80%.**

**Exam tips**
- Read the last sentence first ("MOST cost-effective", "LEAST operational overhead").
- Eliminate wrong answers first. Flag and move on. Never leave blanks (no penalty for guessing).

---

## Practical projects (portfolio)

Keep each in `projects/<name>/` with a README: architecture diagram, steps, lessons, cost.

| # | Project | Services | When |
|---|---|---|---|
| 1 | Static portfolio/CV site with HTTPS | S3, CloudFront (Route 53 + ACM optional) | Week 4 |
| 2 | Serverless visitor counter on project 1 | Lambda, API Gateway, DynamoDB | Week 5 |
| 3 | Highly available web app across 2 AZs | VPC, EC2, ALB, Auto Scaling, CloudWatch | SAA prep |
| 4 | Image pipeline: S3 upload → Lambda thumbnail → SNS email | S3 events, Lambda, SNS | SAA prep |
| 5 | Rebuild projects 1–2 as code | CloudFormation/Terraform, GitHub Actions | SAA prep |
| 6 | Cost & security guardrails | Organizations, SCPs, Config, GuardDuty | SAA / Security |

Projects 1 + 2 ≈ the "Cloud Resume Challenge" — a great first portfolio item.

---

## Roadmap after CLF-C02

```
Cloud Practitioner (CLF-C02)            ← ~6 weeks
          │
          ▼
Solutions Architect Associate (SAA-C03) ← ~8–12 weeks, most valuable next step
          │
    ┌─────┼──────────────────┐
    ▼     ▼                  ▼
Developer   CloudOps/SysOps   AI Practitioner / ML Engineer
          │
          ▼
Professional / Specialty
```
