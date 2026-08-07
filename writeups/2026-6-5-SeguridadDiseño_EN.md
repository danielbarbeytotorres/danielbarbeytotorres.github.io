---
layout: post
title: "Security by Design: Threat Modeling, Abuse Cases, and Risk Analysis with STRIDE, DREAD, and CAPEC"
date: 2026-6-5
---

## Introduction

In the context of the Secure Software Development and Auditing course of the Master's in Cybersecurity at UNIR, I conducted an activity focused on one of the most decisive —and often most neglected— phases of the secure software development life cycle (S-SDLC): incorporating security from the **requirements and design** stages, prior to writing a single line of code.

While code analysis (SAST) or dynamic auditing (DAST) evaluate an already built application, the approach of this activity is based on the opposite premise: anticipating threats before the system exists, through **threat modeling**, specification of **security requirements**, and development of **abuse cases**. This discipline, known in the industry as *Secure by Design* or *Shift-Left Security*, is substantially more efficient in terms of cost and risk than correcting vulnerabilities once the software is in production.

## Activity Context

The proposed scenario involved the software development company **SWseguro S.A.**, tasked with building an online book sales application for the fictitious company **Librería On-Line S.A.** The defined architecture consisted of three layers: a client (browser), a web server with business logic, and a database server that would store customer information, orders, and, particularly sensitive, **credit card data** subject to the requirements of the **PCI DSS** standard.

Based on this architecture and a provided use and abuse case diagram as a starting point, the following deliverables were to be developed: an access control matrix, an abuse case, a security use case, the specification of security requirements, a threat model using a specialized tool, and a quantitative risk assessment associated with each identified threat.

## Data Access Control Matrix

The first step was to define, for each role in the system (Administrator, Customer, and Sales Agent), the access privileges —Create, Read, Update, and Delete (**CRUD**)— over each category of data managed by the application.

| Role \\ Data | Customer Data | Product Data | Order Data | Credit Card Data |
|---|---|---|---|---|
| **Administrator** | CRUD | CRUD | CRUD | D |
| **Customer** | CRU | R | CR | CRUD |
| **Sales Agent** | RU | CRU | R | — |

*Table 1. Access control matrix.*

It is worth noting a deliberate design decision: the Administrator role only has delete permission (**D**) over credit card data, lacking the ability to create, read, or modify it. This restriction directly responds to the principles of **least privilege** and **need to know** required by PCI DSS, preventing internal personnel with administrative access from exposing or manipulating sensitive financial data of customers.

## Abuse Case: "Flood the System"

Abuse cases are the counterpart of use cases: instead of describing how a legitimate user interacts with the system, they document how a malicious actor could exploit it. The abuse case "Flood the System" was specified, corresponding to the **D (Denial of Service)** category of the **STRIDE** model.

| Field | Description |
|---|---|
| **Description** | The attacker sends massive false requests to the web server to exhaust its resources, rendering it inaccessible. |
| **Attacker's Goal** | Disrupt the availability of the Librería On-Line S.A. service. |
| **STRIDE Category** | D – Denial of Service |
| **Actor** | Cybercriminal |
| **Precondition** | Access to the network and knowledge of the URL or public IP of the web server. |
| **Normal Sequence** | 1. The attacker deploys a botnet. 2. Massive requests are sent to port 443 of the server. 3. The server saturates its waiting queue. 4. The service stops responding to legitimate clients. |
| **Impact** | Loss of sales, reputational damage, and total or partial interruption of logical infrastructure. |
| **Proposed Mitigation** | Web Application Firewall (WAF), load balancers, and intrusion detection/prevention systems (IDS/IPS). |
| **CAPEC Pattern** | CAPEC-125: Flooding |

*Table 2. Abuse case "Flood the System".*

## Security Use Case: "Authentication"

Complementarily, a security use case for the authentication process was specified, aimed at ensuring that only legitimate users access the functions and data corresponding to their role.

| Field | Description |
|---|---|
| **Identifier** | CUS-01 |
| **Goal** | Secure and robust verification of the user before granting access to functions and data. |
| **Actors** | Customer, Administrator, Sales Agent |
| **Precondition** | User previously registered; communication established over port 443. |
| **Normal Sequence** | 1. The user accesses the login form. 2. Enters their credentials. 3. The system encrypts the message to prevent interception and sends it to the server. 4. The server validates the credentials against the database; if correct, grants access and logs the event. |
| **Postcondition** | The legitimate user accesses their private session; an attacker is denied access, and the failed attempt is logged. |
| **Priority** | High / Critical |
| **Mitigated Threats** | Password theft, communication interception, credit card information theft. |

*Table 3. Security use case "Authentication".*

## Specification of Security Requirements

From the previous analysis, specific security requirements were derived, distinguishing between **functional** requirements (positive, describing what the system must do) and **non-functional** requirements (negative, describing constraints on how it should behave):

**Functional Requirements:**

- **RF1 — Lockout for failed attempts:** the system must temporarily lock the account after a configurable number of consecutive failed authentication attempts.
- **RF2 — Strong password policy:** the system must require, during registration and password change, a minimum length and the inclusion of certain types of characters.
- **RF3 — Session timeout for inactivity:** the system must automatically terminate the session after a configurable period of inactivity, requiring re-authentication.

**Non-Functional Requirements:**

- **RNF1 — Credential cryptography:** credentials must not be stored in plain text under any circumstances, and secure *hashing* algorithms must be used.
- **RNF2 — Opaque error management:** authentication error messages must be generic, avoiding the enumeration of valid usernames.

## Threat Modeling with TAMT

The central part of the activity consisted of creating a **threat model** using Microsoft's **Threat Analysis and Modeling Tool (TAMT)**, based on a data flow diagram (DFD) that represents the system components, the information flows between them, and the trust boundaries.

![DFD](/img/SD_2.png)

*Figure 1. Diagram created with the TAMT tool. Self-made.*

From the automatic analysis generated by the tool, five representative threats were selected, documenting for each one its attack technique, the corresponding **CAPEC** (Common Attack Pattern Enumeration and Classification) pattern, the underlying **CWE** vulnerability, and its mitigation measure:

| # | Threat | CAPEC Pattern | Associated CWE | Mitigation |
|---|---|---|---|---|
| 1 | Possible SQL injection on the credentials and products database | CAPEC-66: SQL Injection | CWE-89: Improper Neutralization of Special Elements used in an SQL Command | Use of parameterized queries |
| 2 | Interruption or crash of the web server | CAPEC-125: Flooding | CWE-400: Uncontrolled Resource Consumption | WAF, load balancing, IDS/IPS |
| 3 | Weak access control over a resource (leak of technical information) | CAPEC-118: Gathering Information | CWE-200: Exposure of Sensitive Information to an Unauthorized Actor | Generic error messages and hiding version headers |
| 4 | Cross-Site Scripting (XSS) | CAPEC-63: Cross-Site Scripting | CWE-79: Improper Neutralization of Input During Web Page Generation | Strict validation of user inputs |
| 5 | Data store impersonation (database) | CAPEC-141: Accessing Functionality Not Properly Constrained by ACLs | CWE-287: Improper Authentication | Robust authentication between services and key rotation |

*Table 4. Threats identified using TAMT.*

## Risk Assessment Using the DREAD Model

Identifying a threat is not enough: it is necessary to prioritize it. To do this, the quantitative **DREAD** model was applied, which evaluates each threat according to five criteria —*Damage*, *Reproducibility*, *Exploitability*, *Affected users*, and *Discoverability*— scored from 1 to 3. The risk is obtained as the product of the probability of occurrence (R + E + DI) by the potential impact (D + A):

> **Risk** = **Probability** × **Impact** = (R + E + DI) × (D + A)

| # | Threat | R | E | DI | D | A | P (R+E+DI) | I (D+A) | Risk (P×I) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | SQL Injection | 3 | 2 | 2 | 3 | 3 | 7 | 6 | **42** |
| 2 | Web server crash | 3 | 3 | 3 | 2 | 3 | 9 | 5 | **45** |
| 3 | Weak access control | 3 | 3 | 3 | 2 | 1 | 9 | 3 | **27** |
| 4 | Cross-Site Scripting | 3 | 3 | 2 | 2 | 2 | 8 | 4 | **32** |
| 5 | Database impersonation | 2 | 2 | 2 | 3 | 3 | 6 | 6 | **36** |

*Table 5. Risk assessment using the DREAD model.*

This quantification allows establishing a target priority order for remediation: in this case, denial of service (45) and SQL injection (42) would require immediate attention, followed by database impersonation (36), Cross-Site Scripting (32), and lastly, weak access control (27).

## Conclusion

This activity highlighted that software security should not be conceived as an added layer at the end of development, but as a requirement that must be specified, designed, and validated from the earliest phases of the life cycle. The combined use of access control matrices, abuse cases, formal specification of requirements, and threat modeling using recognized methodologies —STRIDE for categorization, CAPEC and CWE for traceability against industry standard taxonomies, and DREAD for risk quantification— constitutes a replicable methodology applicable to any software project, regardless of its size or sector.

Ultimately, anticipating threats during design not only significantly reduces the cost of remediation compared to correcting vulnerabilities in production but also allows for informed architectural decisions —such as the PCI DSS safeguards reflected in the access control matrix— before such decisions become costly or unfeasible to reverse.