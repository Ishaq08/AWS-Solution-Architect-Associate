# 01 - Cloud Basics and Fundamentals

Study notes for the first part of the AWS Cloud Practitioner / Solutions Architect Associate program.

## Topics

| # | Topic | Diagram |
|---|---|---|
| 01 | [What is Cloud?](01-what-is-cloud.md) | ![](images/what-is-cloud.svg) |
| 02 | [Cloud vs On-Premises](02-cloud-vs-on-premises.md) | CAPEX/OPEX, server sizing |
| 03 | [Deployment Models](03-deployment-models.md) | Public, private, hybrid, multicloud |
| 04 | [Service Models (IaaS, PaaS, SaaS)](04-service-models.md) | Responsibility stack, kitchen analogy |
| 05 | [Cloud Infrastructure](05-cloud-infrastructure.md) | Regions and data centers |
| 06 | [Virtualization and Hypervisors](06-virtualization-and-hypervisors.md) | Type-1 vs Type-2 |

## Learning path

```mermaid
flowchart LR
    A[What is Cloud] --> B[Cloud vs On-Prem] --> C[Deployment Models] --> D[Service Models] --> E[Infrastructure] --> F[Virtualization]
```

## Next
`02-compute-storage-networking/` (EC2, S3, VPC) with hands-on labs.

## Notes
- Sections marked "added by me" or "general knowledge" were not in the original course slides.
- Never commit AWS access keys, `.pem` files or account IDs.
