---
layout: post
title: "AD + CCN-STIC - Implementing corporate security with Active Directory and CCN-STIC guidelines"
date: 2025-11-25
---

![Active Directory Photo](/img/AD_CCN_1.png)

## Introduction

During my time at UNIR, I recently completed one of the most comprehensive (and honestly, most challenging) experiences I've had during the Master's in Cybersecurity: Implementing a Windows Server domain from scratch and hardening it according to the guidelines of CCN-CERT (*National Cryptological Center*).

The objective of the activity I carried out was to **implement ENS (*National Security Scheme*) policies** on:
- The **domain controllers and servers** using the **CCN-STIC-570A23** guideline.
- The **Windows client machines** using the **CCN-STIC-599AB23** guideline.

## Activity Statement

The goal was to gather evidence of the correct implementation of the following:
- Set up a fully functional *Active Directory* domain.
- Harden it following the specific configurations of Annexes B, C, and D of the **CCN-STIC-570A23** guideline.
- Configure GPOs tailored to the needs of the fictitious company.
- Also implement security on a Windows 11 client using the **CCN-STIC-599AB23** guideline based on Annexes A2, A3, and A4.

The **environment setup in VMware** was divided into 2 VMs:
- **Windows Server 2022**, which acted as Domain Controller, DNS, and DHCP Server.
- **Windows 11**, as the domain client.

![Evidence of setup](/img/AD_CCN_2.png)

## Server Configuration
First, I configured the internal network in the subnet 192.168.5.0, assigning the IP 192.168.5.2. Then I installed the *Active Directory Domain Services*, *DNS*, and *DHCP* roles. After that, I created the domain, specifying the computer name, domain name, and NetBIOS name.

![Evidence of setup](/img/AD_CCN_3.png)

## Client Configuration
First, I activated the internal network with DHCP and ensured it used Windows Server 2022 (192.168.5.2) as the DNS server. I joined the machine to the domain using a user I had previously created during the preparatory phase. After a restart and a couple of clicks, I could authenticate to the domain without issues.

![Evidence of setup](/img/AD_CCN_4.png) <br>

# Application of CCN-STIC security policies on the server
At this point, the real objective of the activity began, which was to transfer the national security guidelines to this real and functional domain. To apply the policies, I simulated working for a real organization, which I named **Atlántico S.L.**

**[You can download the CCN-STIC 570A23 Guide used here (PDF)](</archivos_posts/CCN-STIC 570A23.pdf>)**

These are the policies I implemented from the **CCN-STIC-570A23**:<br>

## Annex B.2 - Maintenance and security updates

![Photo of Annex B.2](/img/AD_CCN_5.png)

I configured automatic updates according to the operational needs of Atlántico S.L.:
- Updates installed every Monday at 8:00 AM, first week of the month.
- A 5-day delay to avoid failures due to recent patches.

## Annex B.3 - Protection against malicious code

![Photo of Annex B.3](/img/AD_CCN_6.png)

In this policy, I applied corporate antimalware configurations:
- Daily quick scan at 4 AM.
- Full scan every Friday at 5 AM.

## Annex B.4 - Integrity and authenticity protection (Firewall)

![Photo of Annex B.4](/img/AD_CCN_7.png)

I defined restrictive rules, allowing only essential internal traffic for the domain. The evidence shows the rule configured in the Windows Server firewall with the exact list of allowed ports.<br>

## Annex B.5 - Backups
I configured manual backups of critical scripts. I encountered a space issue when trying to complete the backup due to a lack of storage device for backups in the VM provided by UNIR, which I noted in my personal document, but the objective was achieved at the configuration level.<br>

## Annex C.2 - Segregation of functions and tasks

![Photo of Annex C.2](/img/AD_CCN_8.png)

I assigned the privilege "Manage security and audit log" only to Administrators and the Auditors group (which was created with the role and function segregation script provided by the CCN).<br>

## Annex D.1 - Legal login message
I configured the typical mandatory corporate banner of the ENS. It includes warnings about authorized use and legal actions.

**Evidence of functionality**:

![Evidence of Annex D.1](/img/AD_CCN_9.png)<br>

### Annex D.2 - Activity log retention

![Photo of Annex D.2](/img/AD_CCN_10.png)

The organization has configured the retention of application logs for 1 year. Additionally, large maximum sizes (32 MB) have been established to prevent information loss. Access restrictions to the logs have also been configured to protect their integrity against unauthorized manipulations.<br>

## Annex D.3 - Privileges

![Photo of Annex D.3](/img/AD_CCN_11.png)

Basic privileges have been assigned for the machines of the organization Atlántico S.L. Special attention has been given to the policies “Log on as a batch job,” “Log on as a service,” “Allow log on locally,” and “Allow log on through Remote Desktop Services.” Specifically, administrators can log on locally, via Remote Desktop, as a batch job, and as a service, while users can only log on locally. This ensures a proper separation of roles.<br>

## Annex D.4 - Allowed Kerberos encryption
I added **RC4** exclusively for compatibility, keeping AES as the default secure encryption. I verified the actual application using:
- gpupdate /force
- gpresult /h c:\gp.html

And verification on the Windows 11 client, also shown in the generated HTML report:

![Evidence of Annex D.4](/img/AD_CCN_12.png)<br>

## Annex D.5 - Inactivity lock

![Evidence of Annex D.5](/img/AD_CCN_13.png)

I applied the policy for the server machine to lock after 10 minutes of inactivity.<br>

## Annex D.6 - Security options

![Evidence of Annex D.6](/img/AD_CCN_14.png)

I disabled the policy "Shut down the system immediately if audit logging fails" to avoid unwanted reboots on machines with limited resources or load spikes.<br>

# Application of CCN-STIC security policies on the client

**[You can download the CCN-STIC 599AB23 Guide used here (PDF)](</archivos_posts/CCN-STIC 599AB23.pdf<)**

These are the policies I implemented from the **CCN-STIC-599AB23**. The client guidelines were applied from Annexes A2, A3, and A4.<br>

## Annex A2.2 - Maintenance and security updates

![Evidence of Annex A2.2](/img/AD_CCN_15.png)

- They will be performed on Mondays at 7 AM of the first week of the month.
- Quality delay of 5 days.

## Annex A2.3 - Protection against malicious code

![Evidence of Annex A2.3](/img/AD_CCN_16.png)

- A daily quick scan is performed at 4 AM.
- A scheduled weekly scan is performed on Mondays at 5 AM.

## Annex A2.4 - Firewall

![Evidence of Annex A2.3](/img/AD_CCN_17.png)

I created an inbound rule that only allowed traffic from ports 135 and 2701 TCP, reinforcing the principle of **least privilege**.<br>

## Annex A2.5 - Local backups
I configured it, although I had space limitations to execute the actual backup for the same reason as when configuring the server.<br>

## Annex A3.2 - Segregation of functions
Just like on the server: Only Administrators and Auditors can manage the security log.<br>

## Annex 4.1 - Information on obligations

![Photo of Annex A4.1](/img/AD_CCN_18.png)

The client displays the corporate legal message upon login.

**Evidence of functionality:**

![Evidence of Annex A4.1](/img/AD_CCN_19.png)<br>

## Annex 4.2 - Log retention
Configured storage up to 32 MB per log and retention of 1 year (where applicable).<br>

## Conclusion
This practice forced me to work with an approach very similar to that of a **systems administrator** in a real company. I not only had to install and get a domain running, but also understand, adapt, and justify ENS policies as if I were hardening a corporate environment. Additionally, I was able to verify:
- How **server** and **client** interact through GPOs.
- Which **CCN-STIC** configurations have the greatest impact.
- The importance of **segregation of functions**.
Finally, I successfully applied all the required directives on servers and clients, achieving a **secure environment compliant with CCN-CERT best practices**.