# 02 - Cloud vs On-Premises

- **On-premises:** you own and operate everything in your own building or data center.
- **Cloud:** you consume resources from a provider (AWS, Azure, GCP) who owns and operates the hardware.

![On-premises vs Cloud](images/cloud-vs-onprem.svg)

## Side-by-side comparison

| | On-premises | Cloud |
|---|---|---|
| **Ownership** | Fully owned and managed by the company | Managed by the provider |
| **Cost model** | High upfront (CAPEX) | Pay-as-you-go (OPEX) |
| **Scalability** | Limited: buy and install hardware | Highly scalable, added or removed instantly |
| **Control** | Fully controlled by the organization | Shared: provider runs the infrastructure, you control your resources |
| **Maintenance** | Your IT team handles updates, security, troubleshooting | Provider handles updates and infrastructure |
| **Time to deploy** | Weeks to months | Minutes to hours |
| **Backup and DR** | You set up backups and DR sites | Built-in backup, redundancy and failover |
| **Security** | You implement all of it | Managed security and compliance features |

## CAPEX vs OPEX

- **CAPEX (capital expenditure):** a large upfront spend on assets (servers, racks, cooling) that you own. You pay whether or not you use the capacity.
- **OPEX (operational expenditure):** ongoing, usage-based cost, like a utility bill. Use less, pay less.

## The server-sizing problem

On-premises you must guess the capacity needed for **peak load**. Servers then sit underused the rest of the time. Guess too low and performance suffers. Guess too high and you waste money. The cloud removes the guesswork by scaling up and down with demand.

![Server sizing problem](images/server-sizing.svg)

## When on-premises still makes sense

Full physical control, strict data-residency rules, or heavy existing hardware investment. This is why **hybrid cloud** exists (see [03](03-deployment-models.md)).

## Summary

> On-premises = you own and run everything (CAPEX, slow to scale, full control). Cloud = the provider owns and runs it (OPEX, instant scaling, minutes to deploy, built-in backup and DR).

**Next:** [03 - Deployment Models](03-deployment-models.md)
