# Cloud Basics Cheat Sheet

Quick revision for topics 01 to 06. Details are in the topic files.

---

## 01 - What is Cloud
> **On-demand delivery of IT resources over the internet with pay-as-you-go pricing.**

- Resources: servers, storage, networking, databases, applications
- Providers: **AWS, Azure, GCP**
- Provider handles: **deployment, management, security and compliance**

![What is cloud](images/what-is-cloud.svg)

---

## 02 - Cloud vs On-Premises

| | On-premises | Cloud |
|---|---|---|
| Ownership | Company owns it all | Provider owns it |
| Cost | **CAPEX** (high upfront) | **OPEX** (pay-as-you-go) |
| Scaling | Limited, buy hardware | Instant |
| Deploy time | Weeks to months | Minutes to hours |
| Maintenance | Your IT team | Provider |
| Backup and DR | Build your own | Built-in |

**Server-sizing problem:** on-premises you size for peak load and waste capacity the rest of the time. Cloud scales with demand.

![Cloud vs on-premises](images/cloud-vs-onprem.svg)

---

## 03 - Deployment Models

| Model | One-liner | Best for |
|---|---|---|
| **Public** | Shared, provider-owned (AWS, Azure, GCP) | Startups, changing demand |
| **Private** | Dedicated to one organization | Sensitive data, compliance |
| **Hybrid** | Public + private together | Mixed needs |
| **Multicloud** | Two or more public providers | Avoiding vendor lock-in |

![Deployment models](images/deployment-models.svg)

---

## 04 - Service Models

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| You get | VMs, storage, networking | Platform to build apps | Finished software |
| You manage | OS, apps, data | App and data | Your data and usage |
| Analogy | Empty kitchen | Equipped kitchen | Restaurant |
| Example | Amazon EC2 | AWS Elastic Beanstalk | Gmail, Google Docs |

![Who manages what](images/service-models-stack.svg)

**Memory trick:** more provider management = less control and less work for you.

---

## 05 - Cloud Infrastructure

> **Globally distributed, interconnected sets of independent data centers.**

| Word | Key fact |
|---|---|
| Globally distributed | 100+ data centers (AWS and Azure) |
| Interconnected | High-speed, redundant links |
| Sets of | Backups for each other (Microsoft: minimum 3, up to 6) |
| Independent | Own power, cooling, networking, security |

**AWS terms:** Region, Availability Zone (AZ), Edge Location

---

## 06 - Virtualization and Hypervisors

- **Virtualization:** run multiple OSes on the same hardware at the same time
- **Hypervisor:** divides and balances CPU, RAM and storage between VMs
- **VM:** software emulation of a computer with its own guest OS

| | Type-1 (bare-metal) | Type-2 (hosted) |
|---|---|---|
| Runs on | Hardware | Host OS |
| Speed | Fast | Slower |
| Used in | Data centers, cloud | Personal, dev, testing |
| Examples | ESXi, Hyper-V, Xen, KVM | VirtualBox, VMware Workstation |

**Benefits:** cost efficiency, better utilization, scalability, isolation, disaster recovery

![Hypervisor types](images/hypervisor-types.svg)

---

## Must-remember terms

| Term | Meaning |
|---|---|
| CAPEX | Large upfront spending on assets you own |
| OPEX | Ongoing usage-based cost |
| IaaS / PaaS / SaaS | Infrastructure / Platform / Software as a Service |
| Hypervisor | Software that shares hardware between VMs |
| Region / AZ | Geographic area / isolated data centers inside it |
| Pay-as-you-go | Pay only for what you use |

## One-line summaries

1. **Cloud:** rent IT over the internet, on demand, pay for usage
2. **Cloud vs on-prem:** OPEX, instant scaling, minutes to deploy vs CAPEX, slow, weeks to months
3. **Deployment:** public, private, hybrid, multicloud
4. **Service:** IaaS (OS and up is yours), PaaS (app and data), SaaS (just use it)
5. **Infrastructure:** independent data centers worldwide with redundant links
6. **Virtualization:** hypervisor splits hardware into VMs. Type-1 for cloud, Type-2 for personal use

Test yourself with the [quiz](quiz.md).
