# 05 - Cloud Infrastructure

**Cloud infrastructure is a globally distributed, interconnected set of independent data centers.**

![Cloud infrastructure](images/cloud-infrastructure.svg)

| Word | Meaning |
|---|---|
| **Globally distributed** | AWS and Azure each run 100+ data centers worldwide. Closer to users, and data can stay in chosen countries |
| **Interconnected** | High-speed, redundant network links form a backbone. If one link fails, traffic takes another route |
| **Sets of** | Data centers back each other up. Microsoft aims for at least 3, busy regions up to 6 |
| **Independent** | Each has its own resources, power, cooling and security, none of it shared |

## The service side

- **On-demand delivery:** resources ready when you need them
- **IT resources over the internet:** servers, networks, storage, development tools, applications
- **Pay-as-you-go pricing:** pay only for what you use

## How this maps to AWS
*(From the AWS curriculum and general knowledge, not the infrastructure notes.)*

| Concept | AWS term | Meaning |
|---|---|---|
| Geographic area with multiple data center sets | **Region** | e.g. N. Virginia, Frankfurt |
| One or more independent data centers in a Region | **Availability Zone (AZ)** | Isolated from other AZs, linked by fast networking |
| Smaller sites close to users | **Edge Location** | Used for content delivery (CloudFront) |

```mermaid
flowchart TB
    subgraph Region
        AZ1[Availability Zone 1] --- AZ2[Availability Zone 2] --- AZ3[Availability Zone 3]
    end
    Edge[Edge Locations] -.-> Region
```

## Why this design matters

| Design choice | Benefit |
|---|---|
| Global distribution | Low latency, data-residency options |
| Interconnection | Fast, reliable communication |
| Sets of data centers | Backup and failover |
| Independence | Failures stay contained |

## Summary

> 100+ independent data centers worldwide, connected by redundant links, grouped in sets that back each other up, each with its own power, cooling and security.

**Next:** [06 - Virtualization and Hypervisors](06-virtualization-and-hypervisors.md)
