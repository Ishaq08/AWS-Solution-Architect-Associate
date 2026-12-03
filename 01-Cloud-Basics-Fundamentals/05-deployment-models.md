# 03 - Cloud Deployment Models

Deployment models answer: **who owns the cloud, and who gets to use it?**

![Deployment models](images/deployment-models.svg)

## 1. Public cloud
Services delivered over the internet by third-party providers (AWS, Azure, GCP).
- The provider owns and manages the infrastructure. Anyone can use it and pays only for what they use.
- **Useful because:** no hardware to buy, fast setup, easy scaling. Good for startups, web apps and changing demand.
- **Example:** a small institute hosts its website, stores student data and runs tests on the public cloud, adding capacity as students join.
- **Analogy:** renting an apartment. You don't own the building, you share the gym or pool, and the landlord handles maintenance.

## 2. Private cloud
A cloud environment dedicated to **one organization**. It can be on the company's own servers or hosted by a provider, but it is not shared.
- Cloud features such as virtualization and remote access, with full control and isolation.
- **Useful because:** control, privacy and isolation for sensitive data and strict compliance.
- *Example (added by me, not from the slides):* a bank runs its transaction systems on servers only it can access.
- *Analogy (added by me):* owning your own house. Total control, but you pay for and maintain it.

## 3. Hybrid cloud
**Public + private working together.** Sensitive data and apps stay private, others run on the public cloud, and you can move workloads between the two.
- **Security where needed:** sensitive data stays private
- **Cost savings:** less-sensitive services run on cheaper public cloud
- **Flexible:** use public cloud when you need more resources
- **Customizable:** choose what stays private and what goes public
- **Business continuity:** if one system fails, the other can take over
- *Example (added by me):* a hospital keeps patient records in a private cloud and runs its appointment website on the public cloud.
- *Analogy (added by me):* living in your own house but renting a hall for big events.

```mermaid
flowchart LR
    P[Private cloud<br/>sensitive data] <-->|move data and apps| U[Public cloud<br/>flexible, cheaper]
```

## 4. Multicloud
*(The slides for this section are blank, so this is from general knowledge.)* Using services from **two or more public cloud providers** at the same time.
- **Useful because:** avoids vendor lock-in, lets you pick the best service from each, improves resilience.
- **Trade-offs:** more complexity, more tools and skills, harder cost and security management.
- *Example:* main app on AWS, analytics on Google Cloud, Office-integrated tools on Azure.
- *Analogy:* shopping at several stores and choosing the best of each.

## Hybrid vs multicloud

| | Hybrid | Multicloud |
|---|---|---|
| **Combines** | Public + private | Multiple public clouds |
| **Main goal** | Security plus flexibility | Avoid lock-in, best-of-breed services |

## Comparison

| | Public | Private | Hybrid | Multicloud |
|---|---|---|---|---|
| **Owned by** | Third-party provider | One organization | Mix | Several providers |
| **Shared with others** | Yes | No | Partly | Yes |
| **Control** | Lower | Full | Selective | Varies |
| **Cost** | Pay-as-you-go | Higher (dedicated) | Balanced | Varies |
| **Best for** | Startups, changing demand | Sensitive data, compliance | Mixed needs | Avoiding lock-in |

## Summary

> Public = shared, provider-owned. Private = dedicated to one organization. Hybrid = public + private. Multicloud = multiple public providers.

**Next:** [04 - Service Models](04-service-models.md)
