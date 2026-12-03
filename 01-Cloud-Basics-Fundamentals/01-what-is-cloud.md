# 01 - What is Cloud?

> **Cloud computing is the on-demand delivery of IT resources over the internet with pay-as-you-go pricing.**

Instead of buying and running your own servers, you rent compute, storage, networking, databases and applications from a provider such as **AWS, Azure or GCP**, and use only what you need.

![What is Cloud Computing](images/what-is-cloud.svg)

---

## 1. The three parts of the definition

| Part | Meaning |
|---|---|
| **On-demand delivery** | The provider already has the resources you need, so you get them in minutes instead of weeks |
| **IT resources over the internet** | Servers, networks, storage, development tools and applications, all reached remotely |
| **Pay-as-you-go pricing** | Pay only for what you use, when you use it. No big upfront hardware purchase |

## 2. What the provider handles for you

1. **Deployment:** buying, installing and configuring the infrastructure
2. **Management:** updating, troubleshooting and optimizing performance
3. **Security and compliance:** encryption, identity and access management (IAM) and regulatory frameworks

You consume the resources. The provider runs everything underneath.

## 3. How it works

![How a request travels through the cloud](images/how-cloud-works.svg)

```mermaid
flowchart LR
    U[You: laptop, phone, app] -->|internet| P[Cloud provider<br/>AWS / Azure / GCP]
    P --> D[Data centers]
    D --> V[Virtualization<br/>hypervisor + VMs]
    V -->|result| U
```

Behind the scenes the cloud is a set of **globally distributed, independent data centers** (see [05 - Cloud Infrastructure](05-cloud-infrastructure.md)), and **virtualization** lets many customers share the same physical hardware safely (see [06 - Virtualization](06-virtualization-and-hypervisors.md)).

## 4. Key benefits

![Key benefits of cloud](images/cloud-benefits.svg)

| Benefit | Why it matters |
|---|---|
| **On-demand** | Get resources in minutes, not weeks |
| **Pay-as-you-go** | No wasted spend on idle hardware |
| **Scalable** | Handle busy and quiet periods without guessing capacity |
| **No hardware to manage** | The provider buys, installs and maintains it |
| **Global** | 100+ data centers worldwide |
| **Reliable** | Built-in backup, redundancy and failover |

## 5. Cloud in everyday life

- **Gmail and Google Docs:** you open them in a browser, install nothing, and updates arrive automatically (from your slides)
- *Added by me:* streaming music or video, online backups of your phone photos, and online banking apps also run on cloud infrastructure

## 6. A simple analogy
*(Added by me, not from your slides.)*

**Electricity from the grid.** You don't build a power plant to turn on a light. You plug in, use what you need, and pay for what you used. Cloud works the same way for computing: you use IT resources on demand and pay for usage.

## 7. Key terms

| Term | Meaning |
|---|---|
| **Cloud provider** | Company that owns the data centers and rents resources (AWS, Azure, GCP) |
| **On-demand** | Available when you ask for it |
| **Pay-as-you-go** | Billing based on actual usage |
| **Data center** | Facility with servers, storage, networking, power and cooling |
| **Virtualization** | Running multiple operating systems on the same hardware |
| **IAM** | Identity and Access Management: controls who can do what |

## 8. Quick check

1. What are the three parts of the cloud definition?
2. Name the three jobs the provider handles for you.
3. Why is pay-as-you-go better than buying servers upfront?
4. What technology lets many customers share the same hardware?

<details>
<summary>Answers</summary>

1. On-demand delivery, IT resources over the internet, pay-as-you-go pricing
2. Deployment, management, security and compliance
3. You pay only for what you use, so there is no large upfront cost and no idle hardware
4. Virtualization

</details>

## Summary

> Cloud = rent IT resources over the internet, on demand, pay only for what you use, running on globally distributed, independent, interconnected data centers powered by virtualization.

**Next:** [02 - Cloud vs On-Premises](02-cloud-vs-on-premises.md)
