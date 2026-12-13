# Active Directory Home Lab

## Overview

This project documents the deployment and administration of a Windows Active Directory environment using Oracle VirtualBox. The goal of this lab was to gain hands-on experience with enterprise identity management, domain administration, DNS services, organizational units (OUs), user provisioning, security groups, and workstation integration.

This environment simulates a small corporate network using a Windows Server Domain Controller and a Windows client workstation joined to the domain.

---

## Objectives

- Deploy a Windows Server Domain Controller
- Install and configure Active Directory Domain Services (AD DS)
- Create and manage a domain environment
- Configre and verify DNS functionality 
- Create Organizational Units (OUs)
- Provision user accounts
- Create and manage security groups
- Join a client workstation to the domain
- Validate Active Directory authentication

---

## Lab Enviroment

### Virtualization Platform 

- Oracle VirtualBox

### Systems

- SRV-DC01 | Domain Controller
- WS-01 | Domain-Joined Workstation

### Domain Information

- Domain Name: corp.local
- Domain Controller: SRV-DC01
- Internal Network: 192.168.92.0/24

---

## Network Configuration

The Domain Controller was configured with both Internet-ing adapter and an internal LAN adapter to provide network connectivity while supporting domain services for client systems.

<!-- Add screenshot -->

---

## Active Directory Domain Services Installation

The Active Directory Domain Services (AD DS) role was installed on SRV-DC01 using Server Manager.

<!-- Add screenshot -->

## Domain Controller Promotion

After installing AD DS, the server was promoted to a Domain Controller and configured to host the new Active Directory forest.

<!-- Add a screenshot -->

## Active Directory Domain Creation

A new Active Directory domain named **corp.local** was created successfully. The Domain Controller became responsible for directory services, authentication, and DNS integration.

<!-- Add a Screenshot -->

## DNS Configuration and Validation

DNS was configured to support Active Directory operations and hostname resolution throughout the enviroment.

Name resolution was verified using:
```cmd
nslookup srv-dc01.corp.local
``` 

<!-- Add a screenshot -->

## Organizational Units and User Management

To simulate a business environment, Organizational Units (OUs) were created to separate users, systems, and administrative functions.

### Organizational Units

- Computers
- Groups
- Servers
- Users

Several user accounts were created to represent employees within different departments.

<!-- add screenshot -->

---

## Security Group Administration

Global Security Groups were created to simulate departmental access control and role-based permissions.

### Security Groups

- IT_Admins
- HR_Users
- Finance_Users
- Sales_Users

<!-- Add screenshot -->

---

## Group Membership Management

Users were assigned to appropriate security groups to simulate enterprise access management practices.

### Example Group

**IT_Admins**

- John Smith
- James Brown

<!-- add a screenshot -->

## Joining a Workstation to the Domain

The Windows workstation (WS-01) was successfully joined to the **corp.local** domain, validating communication between the client, DNS server, and Domain Controller.

<!-- add screenshot -->

## Active Directory Authentication Verification

Authentication was validated by logging into the workstation using a domain account and verifying the security context with the `whoami` command.

```cmd
whoami

corp\jsmith
```

<!-- add screenshot -->