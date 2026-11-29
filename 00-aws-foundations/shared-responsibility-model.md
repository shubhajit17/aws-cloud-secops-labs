# Field Log 02: Where the Line Holds (`Shared Responsibility Model`)

- **Track:** Defending AWS — Section 1 (Welcome to AWS)
- **Focus:** Security *of* the Cloud vs. Security *in* the Cloud, Service Shift, Real-World Failure Patterns
- **Date:** 2026-11-29

## The Story
Theory-heavy rooms are easy to gloss over unless you anchor them to actual operational risk. Going through the **Shared Responsibility Model**, the clearest takeaway wasn't a matrix of icons—it was recognizing that **responsibility doesn't disappear when a service is managed; it shifts**.

As workloads move from `EC2` (IaaS) toward `RDS`/`ECS` (PaaS), `Lambda` (FaaS), or `SaaS`, AWS takes on more of the underlying infrastructure, OS patching, and runtime maintenance. Yet across all of them, **identity, data protection, configuration, and network/storage exposure** remain customer responsibilities—and that is precisely where high-impact breaches tend to form.

Looking at three classic failure patterns made the theory click:
- **Abusing metadata & over-broad IAM:** When a web-facing flaw or SSRF path reaches instance metadata and grabs temporary credentials, overly permissive IAM roles turn a foothold into S3 data access.
- **Credentials in code:** Exposed access keys bypass perimeter assumptions completely—making **AWS Secrets Manager** (or Parameter Store), short-lived credentials, MFA, and behavioral/impossible-travel alerts essential.
- **"Leaky" S3 buckets:** Temporary shortcuts or missing **Block Public Access** guardrails (seen in incidents like Pegasus Airlines and Capital One) turn object storage into an unintended public exposure.

## Responsibility Shift Across Service Models

| Control / Layer | IaaS (`EC2`) | PaaS (`RDS` / `ECS`) | FaaS (`Lambda`) | SaaS |
| :--- | :--- | :--- | :--- | :--- |
| Physical, hardware & hypervisor | AWS | AWS | AWS | AWS |
| OS patching & runtime/middleware | Customer | Mostly / AWS | AWS | AWS |
| Application code & secrets | Customer | Customer | Customer | Config & usage |
| IAM, data access, encryption & logging | Customer | Customer | Customer | Customer |

## Key Takeaways & Controls
- **Core rule:** AWS secures *of* the cloud; the customer secures *in* the cloud—especially **IAM**, **data**, **configuration**, and **exposure**.
- **Secrets hygiene:** Never hardcode credentials in repositories; store secrets in **AWS Secrets Manager** and favor temporary role credentials.
- **Preventive & detective guardrails:** Enable **S3 Block Public Access** (account and bucket levels), enforce least-privilege IAM, and monitor API/access anomalies via **CloudTrail**, **GuardDuty**, and config rules.