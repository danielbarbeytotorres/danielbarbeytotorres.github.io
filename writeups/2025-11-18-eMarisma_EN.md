---
layout: post
title: "eMarisma - Pre-audit of the ISMS of a fictitious company (ISO 27001/2:2022) + Example of report"
date: 2025-11-18
---

<div style="margin-top:40px;"></div>

![Overview of the project in eMarisma](/img/eMarisma_dashboard.png)

<div style="margin-top:50px;"></div>

## Introduction

In this activity, I conducted a **Pre-audit** of the Information Security Management System (ISMS) of a fictitious organization called Industrias Vaine, following the ISO/IEC 27001/2:2022 standard and using the professional tool eMarisma.  
The objective was to assess the maturity level of the company, identify shortcomings, and prepare a solid foundation for a future certification process.

> **Personal note:**  
> The activity is designed to learn to think like an auditor, not just as a technician. The tool forces you to structure everything, and that completely changes the perspective.

Below, I explain what I did, how I did it, and what I learned in each part of the project.

<div style="margin-top:45px;"></div>

## 1. Project creation in the eMarisma tool

The first step was to create the main project in eMarisma. I named it **"Pre-audit ISMS – Industrias Vaine (ISO 27001/2:2022)"**.

When configuring the project, I had to select the most appropriate business sector, which in this case was **"6209 – Other IT-related services"**.  
Then I quickly proceeded with the configuration of the project metadata, and finally, I had to create a **subproject**, which is necessary in eMarisma to work with assets, controls, and SOA.

> **Important note:**  
> eMarisma always works with hierarchies: if you don't create the subproject, you can't proceed.

<div style="margin-top:45px;"></div>

## 2. Asset categorization

To evaluate the ISMS, I needed to identify a series of relevant assets of the organization.

I selected them covering all critical areas:

- Physical infrastructure (data center, lighting, speakers…)
- Communications (guest WiFi, wired network…)
- Critical systems (perimeter firewall, cryptographic cluster)
- Sensitive information (threat intelligence, Aegis-V program)
- Internal services (email, room booking, surveys)

Each asset was classified according to:

- Type and subtype  
- Owner  
- Responsible  
- Strategic value  
- Exact description  

It is important to understand what the organization is protecting and the impact of losing it or having it fall into the hands of an attacker.  
This perspective, viewed as a real auditor, allows one to see the true strategic value of the assets being defined.

<div style="margin-top:30px;"></div>

<img src="/img/eMarisma_activos.png" width="900">

<div style="margin-top:60px;"></div>

## 3. Grouping and analysis of controls

With all the assets defined, I created a grouping to evaluate controls using the official checklist of ISO 27001/2:2022.  
I selected **5 controls from each domain** (not counting the Deming Cycle, considered a "false domain"):

- Organizational (AO)  
- People (AP)  
- Infrastructures (AI)  
- Technology (AT)  

For each control, I answered all the questions based solely on the description of the company, its capabilities, and its shortcomings.

Here, I invented the situation of the company and described how it exercised its procedures and how formalized they were.  
I described Industrias Vaine as a technically strong company but with a very informal ISMS.

The compliance percentages reflect this:  
**many controls are between 25% and 60%** because there is real practice but no formal framework.

> **This is exactly what happens in real companies:**  
> Lots of technical skills, little management. And ISO 27001 is about management.

<div style="margin-top:60px;"></div>

## 4. Development of the SOA (Statement of Applicability)

The last step was to develop the SOA, where I defined an implementation plan with specific dates for applying the controls and the final responsible person for their direction and execution.

> **The most important aspect of the SOA:**  
> When done well, it turns an audit report into an **actionable improvement plan**.

<div style="margin-top:30px;"></div>

<img src="/img/eMarisma_soa.png" width="900">

<div style="margin-top:60px;"></div>

## 5. Conclusions

The analysis I conducted reflected that the organization was technically competent, but its security governance was immature.

This summarizes the main learning from my experience with the tool:  
**it is not enough for a company to simply have solid and robust methods and procedures**.  
For good information security, they must be **formally documented, communicated, and maintained** periodically.  

ISO 27001/2:2022 certifies **management**, not just technical measures.

<div style="margin-top:50px;"></div>

## Full report

If you want to see the complete report I created in my pre-audit, I leave it here below:

**[Download full report (PDF)](</archivos_posts/Informe.pdf>)**

<div style="margin-top:40px;"></div>