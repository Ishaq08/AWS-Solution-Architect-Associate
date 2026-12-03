# 04 - Cloud Service Models (IaaS, PaaS, SaaS)

Service models answer: **how much do you manage, and how much does the provider manage?**

![Who manages what](images/service-models-stack.svg)

## 1. IaaS - Infrastructure as a Service
Rent core IT resources: **virtual machines, storage and networking**. You manage what runs on them, not the physical hardware.
- **You manage:** OS, software updates, app deployment, data backup
- **Why use it:** scalable, cost-effective, fully customizable, fast to deploy
- **Example:** a startup rents virtual servers, installs the OS, sets up the database and deploys its app
- **AWS example:** Amazon EC2 *(general knowledge, not from the slides)*

## 2. PaaS - Platform as a Service
A **ready-made platform to build and run applications**. No server, OS or hardware management. You focus on code.
- **You manage:** your application and data
- **Why use it:** faster development, no server management, auto-scaling, cost-efficient
- **Example:** a developer builds a mobile app with built-in tools and a cloud database, ignoring servers and OS updates
- **AWS example:** AWS Elastic Beanstalk *(general knowledge)*

## 3. SaaS - Software as a Service
**Ready-made software used over the internet.** Nothing to install or update.
- **You manage:** using the app and your own data
- **Why use it:** access from any device, no setup, automatic updates, subscription pricing
- **Example:** Gmail and Google Docs in a browser

## The kitchen analogy

![Kitchen analogy](images/kitchen-analogy.svg)

## Shared responsibility

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| Application | You | You | Provider |
| Data | You | You | You |
| Runtime / middleware | You | Provider | Provider |
| Operating system | You | Provider | Provider |
| Virtualization, servers, storage, networking | Provider | Provider | Provider |

*(Slide 18 of the source deck had no text, so this is the standard layout.)*

## Cost and ownership

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| **Upfront cost** | None, pay for what you consume | None, pay for what you consume | None, subscription (monthly/yearly) |
| **User owns** | Software, OS, middleware, app install and config | App development and data | Using the app, managing their data |
| **Provider owns** | VMs, storage, networking | Infrastructure, OS, network, platform | Infrastructure, platform, application |

## Summary

> IaaS = rent infrastructure, you manage OS and up. PaaS = rent a platform, you manage app and data. SaaS = use finished software.

**Next:** [05 - Cloud Infrastructure](05-cloud-infrastructure.md)
