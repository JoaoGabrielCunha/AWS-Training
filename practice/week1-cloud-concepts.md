# Week 1 — Cloud Concepts (Domain 1)

20 questions. Aim for ~25 minutes. Write your answers down **before** scrolling to the answer key.
Questions marked **(Choose TWO)** have two correct answers.

---

**1.** A company wants to stop buying servers up front and pay only for the computing resources it uses. Which cloud advantage does this describe?

A. Increase speed and agility
B. Trade fixed expense for variable expense
C. Benefit from massive economies of scale
D. Go global in minutes

**2.** Which cloud computing model gives customers the MOST control over the underlying operating system?

A. Software as a Service (SaaS)
B. Platform as a Service (PaaS)
C. Infrastructure as a Service (IaaS)
D. Function as a Service (FaaS)

**3.** What is an AWS Availability Zone?

A. A single data center in every country
B. One or more discrete data centers with redundant power, networking, and connectivity within a Region
C. A location used by CloudFront to cache content
D. A geographic area that contains multiple Regions

**4.** A company must keep customer data inside Brazil because of local regulations. What should it consider FIRST when choosing where to deploy?

A. The number of edge locations
B. Data sovereignty / compliance requirements of the Region
C. The price of EC2 Spot Instances
D. The AWS Support plan

**5.** Which of the following are pillars of the AWS Well-Architected Framework? **(Choose TWO)**

A. Operational Excellence
B. Elasticity
C. Sustainability
D. Scalability
E. Agility

**6.** An application must stay available even if an entire data center fails. What is the BEST practice?

A. Deploy the application across multiple Availability Zones
B. Use a larger EC2 instance
C. Deploy to multiple edge locations
D. Enable AWS Shield Standard

**7.** A company is moving an application to AWS with no code changes, simply moving its virtual machines. Which migration strategy is this?

A. Refactor
B. Replatform
C. Rehost ("lift and shift")
D. Repurchase

**8.** A company moves its on-premises database to Amazon RDS to reduce administration but keeps the application code mostly unchanged. Which migration strategy is this?

A. Rehost
B. Replatform ("lift, tinker, and shift")
C. Retire
D. Retain

**9.** What does "elasticity" mean in the AWS Cloud?

A. The ability to encrypt data at rest
B. The ability to acquire resources when you need them and release them when you no longer need them
C. The ability to deploy in multiple Regions
D. The ability to sign a long-term contract for lower prices

**10.** Which AWS Cloud Adoption Framework (CAF) perspective focuses on organizational change, training, and culture?

A. Business
B. People
C. Governance
D. Platform

**11.** A user in Japan accesses a website hosted in `us-east-1` and gets high latency for images and videos. Which AWS infrastructure component helps reduce this latency?

A. Availability Zones
B. Edge locations (via Amazon CloudFront)
C. AWS Outposts
D. VPC subnets

**12.** Which deployment model combines on-premises infrastructure with cloud resources?

A. Public cloud
B. Hybrid
C. Multi-Region
D. Serverless

**13.** A company wants to run AWS services in its own data center for very low latency to on-premises systems. Which service should it use?

A. AWS Local Zones
B. AWS Outposts
C. AWS Wavelength
D. Amazon CloudFront

**14.** Which of the following is a benefit of AWS "economies of scale"?

A. Customers can choose any hardware vendor
B. Lower variable costs because AWS aggregates usage from hundreds of thousands of customers
C. Customers get free unlimited storage
D. Customers do not need to secure their applications

**15.** Which Well-Architected pillar focuses on the ability of a workload to recover from failures and meet demand?

A. Performance Efficiency
B. Reliability
C. Cost Optimization
D. Security

**16.** A startup does not know how much traffic its new application will get. Which cloud advantage helps MOST?

A. Stop guessing capacity
B. Go global in minutes
C. Stop spending money on running data centers
D. Trade variable expense for fixed expense

**17.** Which statements about AWS Regions are true? **(Choose TWO)**

A. Each Region is isolated from other Regions
B. All AWS services are available in every Region
C. Each Region consists of multiple Availability Zones
D. Data is automatically replicated across all Regions
E. Regions are the same as edge locations

**18.** Which is an example of Software as a Service (SaaS)?

A. Amazon EC2
B. AWS Elastic Beanstalk
C. A web-based email service used by a company's employees
D. Amazon VPC

**19.** A company decides that an old application is no longer useful and will be shut down instead of migrated. Which migration strategy is this?

A. Retain
B. Retire
C. Relocate
D. Rehost

**20.** Which Well-Architected pillar recommends using managed services and right-sizing resources to avoid paying for unused capacity?

A. Operational Excellence
B. Cost Optimization
C. Reliability
D. Sustainability

---
---
---

## Answer key (don't peek!)

| # | Answer | Explanation |
|---|---|---|
| 1 | **B** | Paying only for what you use instead of up-front hardware = trade fixed (CapEx) for variable (OpEx) expense. |
| 2 | **C** | IaaS (e.g. EC2) gives you control of the OS. PaaS/SaaS hide it. |
| 3 | **B** | An AZ is one or more data centers in a Region, isolated but connected with low-latency links. |
| 4 | **B** | Compliance/data residency comes first. Other factors: latency to users, service availability, price. |
| 5 | **A, C** | The 6 pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability. Elasticity/scalability are concepts, not pillars. |
| 6 | **A** | Multi-AZ protects against a data-center failure. Edge locations are for caching, not running your app. |
| 7 | **C** | No changes, just move = Rehost. |
| 8 | **B** | Small optimization (managed DB) without changing core architecture = Replatform. |
| 9 | **B** | Elasticity = scale out and in with demand. |
| 10 | **B** | People perspective = culture, training, org structure. (6 perspectives: Business, People, Governance, Platform, Security, Operations.) |
| 11 | **B** | CloudFront caches content at edge locations near users. |
| 12 | **B** | Hybrid = on-premises + cloud. |
| 13 | **B** | Outposts = AWS hardware in *your* data center. Local Zones = AWS infrastructure near large cities. Wavelength = 5G networks. |
| 14 | **B** | AWS's huge scale lets it lower prices for everyone. |
| 15 | **B** | Reliability = recover from failure, scale to meet demand. |
| 16 | **A** | Unknown traffic → scale with demand instead of guessing capacity. |
| 17 | **A, C** | Regions are isolated and have multiple AZs. Not every service is in every Region, and data is NOT replicated across Regions unless you configure it. |
| 18 | **C** | SaaS = complete application you just use. EC2/VPC = IaaS; Beanstalk = PaaS. |
| 19 | **B** | Shutting down = Retire. Retain = keep on-premises for now. |
| 20 | **B** | Cost Optimization. (Sustainability also likes right-sizing, but the focus on *not paying* for unused capacity = cost.) |

**Score:** __ / 20 → record it in [../progress.md](../progress.md) and log mistakes in [../mistakes.md](../mistakes.md).

- 18–20: great, move on.
- 14–17: re-read the topics you missed.
- < 14: review the Week 1 theory before Week 2.
