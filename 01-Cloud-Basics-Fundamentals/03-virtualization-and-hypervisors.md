# 06 - Virtualization and Hypervisors

Virtualization is called the **father of cloud technology**. It was invented 5-6 years before the cloud, and every cloud service still uses it.

## What is virtualization?

**The ability to run multiple operating systems on the same hardware at the same time.** One physical machine is split into several **virtual machines (VMs)**.

## Why was it needed?

The problem was **server sizing**: working out how much resource a server needs to keep performance up at **peak load**, without leaving infrastructure underused.

![Before and after virtualization](images/virtualization-before-after.svg)

*(The 15% and 70% figures in the picture are illustrative, not from the slides.)*

## What is a hypervisor?

**Software that divides and balances hardware resources (CPU, RAM, storage) between all the VMs sharing the hardware.** Each VM works independently.

## Types of hypervisors

![Type-1 vs Type-2](images/hypervisor-types.svg)

| | Type-1 (bare-metal) | Type-2 (hosted) |
|---|---|---|
| **Runs on** | Hardware directly | A host OS |
| **Overhead** | Low | Higher |
| **Performance** | High | Lower |
| **Used in** | Data centers, cloud, production | Personal use, testing, development |
| **Examples** | VMware ESXi, Hyper-V, Xen, KVM | VirtualBox, VMware Workstation |

## Virtual machine (VM)

A **software-based emulation of a physical computer** running an OS and applications.
- **Guest OS:** the OS installed inside the VM
- **Resources:** virtual CPU, RAM and storage from the host
- **Isolation:** each VM operates independently and securely
- **Benefits:** better hardware use, fault isolation, run different OS types on one host, portability, snapshots and cloning, fewer physical servers

## Benefits of virtualization

| Benefit | Meaning |
|---|---|
| **Cost efficiency** | Fewer physical servers, less hardware and power |
| **Better utilization** | Use more of what you already have |
| **Scalability** | Create or remove VMs as needed |
| **Isolation** | One VM crashing doesn't affect others |
| **Disaster recovery** | Easy backup, replication and recovery |

## Servers

A **server** provides services and resources to clients over a network. It is always on and built for reliability.
- **Types:** web (Apache, Nginx), file, database (MySQL), mail, DNS, proxy, cloud servers (AWS, Azure)
- **Server OS:** Linux (Ubuntu Server, CentOS), Windows Server (2016/2019/2022)

## Connection to AWS
*(General knowledge, not from the slides.)* An **EC2 instance** is a VM. AWS runs a Type-1 hypervisor on its physical servers and carves them into VMs for customers, which is why IaaS exists.

## Summary

> Virtualization = multiple OSes on one machine. A hypervisor divides the hardware between VMs. Type-1 = bare metal (cloud). Type-2 = on a host OS (personal, dev).

**Back to:** [README](README.md)
