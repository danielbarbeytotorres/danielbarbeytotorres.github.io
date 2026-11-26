---
layout: post
title: "PERSONAL PROJECT - ENS-Cloud-Auditor"
date: 2026-11-26
---
 
# ENS-Cloud-Auditor: when regulatory compliance stops being a PDF and becomes code
 
There's a moment in every cloud cybersecurity project when you realize the problem isn't *technical*, it's one of **translation**. On one side you have a Royal Decree, RD 311/2022, demanding "access control," "information protection," or "traceability." On the other, you have an AWS account with hundreds of resources, security groups, buckets, and IAM policies. Nobody, not even the most experienced auditor, can look at a 40-page PDF of Spain's National Security Framework (ENS) and tell, at a glance, whether a specific S3 bucket complies or not.
 
**ENS-Cloud-Auditor** was built to close that gap: it's a *Governance, Risk & Compliance* (GRC) platform that turns the ENS and ISO/IEC 27001:2022 into **executable controls** against a real AWS account, and delivers the result not as a static report, but as a *pipeline* that can be plugged into any CI/CD workflow.
 
![ENS Executive Dashboard](/img/dashboard_preview.png)
 
---
 
## The problem it solves
 
Any organization providing services to the Spanish Public Administration — or simply wanting to align its cloud infrastructure with a serious security framework — faces three fronts at once:
 
1. **Regulatory**: knowing exactly what the ENS (RD 311/2022) requires and how that translates into concrete technical controls.
2. **Technical**: verifying, against a real AWS account, whether those controls are actually met — not in the theory of a written policy, but in the effective configuration of S3, IAM, CloudTrail, or Security Groups.
3. **Documentary**: backing all of the above with the governance artifacts any audit demands: an Information Security Policy, a Statement of Applicability (SoA), and a Risk Analysis.
ENS-Cloud-Auditor tackles all three fronts at once. It isn't "a script that checks four things in S3": it's an audit engine with a control catalog decoupled from the code, a hardened AWS scanner, a multi-format report generator, and a CI/CD quality gate that can block a deployment if compliance falls below a threshold.
 
---
 
## What it does, specifically
 
The system evaluates **8 automated technical controls** across **5 AWS services** (S3, IAM, CloudTrail, VPC/EC2, and EBS), plus 1 inherited physical control from AWS's ENS Alta certification, documented in the Statement of Applicability. These controls are weighted by criticality and organized into 4 ENS domains:
 
| ENS Domain | Weight | Controls |
| :--- | :---: | :--- |
| **Access Control** (`op.acc`) | 35% | S3 public access blocking, prohibition of IAM policies with `*:*`, MFA on Root/console + password policy ≥ 14 characters |
| **Information Protection** (`mp.info`) | 35% | Prevention of public exposure, AWS KMS encryption on S3, and default encryption on EBS |
| **Exploitation** (`op.exp`) | 15% | Active, multi-region CloudTrail |
| **Communications** (`mp.com`) | 15% | Closing SSH/RDP ports and `-1` traffic exposed to `0.0.0.0/0` or `::/0` |
 
On ISO/IEC 27001:2022, the project directly maps **9 of the 93 Annex A controls** (9.7% overall coverage, and 17.6% of the Technological Controls block), including `A.5.15`, `A.5.17`, `A.7.1`, `A.8.2`, `A.8.3`, `A.8.5`, `A.8.15`, `A.8.20`, and `A.8.24`.
 
Each control isn't just a "PASS/FAIL": it carries its severity, its weight, the exact ENS code, the equivalent ISO control, a human-readable description, and — the most useful part day-to-day — **the exact AWS CLI command to remediate it**.
 
### A real case study, not just a demo
 
What sets this project apart from an academic exercise is that it was validated against a **real AWS account** in `eu-west-1`, using a least-privilege auditor user (AWS's managed `SecurityAudit` policy). The result was a clear before-and-after:
 
| Phase | ENS Score | Result |
| :--- | :---: | :--- |
| **Initial state** | 70.0% ❌ | 5 PASS / 3 FAIL — weak password policy, EBS encryption disabled, no multi-region CloudTrail |
| **Post-remediation** | 85.0% ✅ | 7 PASS / 1 FAIL — 80% threshold cleared, zero-cost remediation via AWS CLI |
 
| Before (70.0% — Non-Compliant) | After (85.0% — Compliant) |
| :---: | :---: |
| ![AWS Audit Before](/img/audit_before_real.png) | ![AWS Audit After](/img/audit_after_real.png) |
 
The whole process — initial detection, CLI remediation, and the second audit pass — is captured in a demo video (`docs/demo.mp4`) showing the auditor running in `--mock` mode, the weighted evaluation of the controls, and the generation of the executive dashboard.
 
---
 
## How it works under the hood
 
The architecture rests on one central idea: **separate "what gets audited" from "how it gets audited."** The regulatory catalog lives in a standalone JSON file (`config/ens_controls.json`); the scanning code knows nothing about weights or severities, it only knows how to check AWS configurations. This means the regulatory framework can be extended or adjusted without touching a single line of the scanning engine.
 
```text
ENS-Cloud-Auditor/
├── .github/workflows/   # CI/CD pipeline (pytest, Checkov IaC analysis, ENS threshold)
├── config/              # Decoupled catalog of ENS (RD 311/2022) and ISO 27001 controls
├── docs/                # Demo video, real AWS evidence, and GRC documentation
│   └── governance/      # Security Policy (PSI), SoA, and MAGERIT v3 Risk Matrix
├── infra/               # Demonstration Terraform code (IaC)
├── src/                 # Python engine, hardened boto3 scanners, CLI, and report generator
├── templates/           # Jinja2 template with autoescape for the executive HTML dashboard
├── tests/                # Automated pytest suite (scoring, domains, XSS, IAM)
└── requirements.txt     # Pinned Python dependencies
```
 
### 1. The scanner (`src/scanners/aws_scanner.py`)
 
This is the layer that talks directly to AWS through `boto3`. Each control has its own verification logic, and all of them share two design traits that mark the difference between a proof-of-concept script and a reliable tool:
 
- **Full pagination**: no check stops halfway on accounts with lots of resources. S3, IAM, and EC2 walk through every page of results before issuing a verdict.
- **Explicit error handling**: if an API call fails (due to insufficient permissions or missing credentials), the corresponding control is marked as `ERROR` instead of silently returning a false `PASS` — a non-trivial detail in a security tool, where a false positive on compliance is worse than not auditing at all.
Some examples of what it actually checks:
 
- **S3**: walks through every bucket checking `get_public_access_block` (all 4 flags) and `get_bucket_encryption`, specifically verifying that default encryption uses `aws:kms` or `aws:kms:dsse` (any encryption won't do — it has to be KMS-managed).
- **IAM**: checks MFA on the Root account via `get_account_summary`, and additionally on every user with console access individually. It reviews the account's password policy (length, symbols, uppercase, lowercase). And perhaps the most interesting part: it inspects `*:*` policies not only in managed policies, but also in **inline** policies on users, groups, and roles (excluding AWS-managed service roles), parsing the policy document to detect `Effect: Allow` combined with `Action: *` and `Resource: *`.
- **CloudTrail**: it's not enough for a Trail to exist; it has to be multi-region and actually logging events (`IsLogging`), not just configured.
- **VPC / Security Groups**: detects both the `-1` protocol (all traffic) and ports 22 (SSH) and 3389 (RDP) open to `0.0.0.0/0` or its IPv6 equivalent `::/0`.
- **EBS**: checks the default-encryption-at-the-region-level flag (`get_ebs_encryption_by_default`).
It also includes a **`--mock` mode** that simulates a full audit with realistic findings, no AWS credentials required — essential both for demos and so the CI/CD pipeline can run a quality gate without exposing real credentials on every *pull request*.
 
### 2. The scoring engine (`src/engine.py`)
 
It loads the control catalog, invokes the scanner (real or mock), and cross-references both results. For each control it determines pass/fail, accumulates its weight within the ENS domain it belongs to, and, at the end, calculates a **weighted compliance score**:
 
```
compliance_score = (weight_earned / total_weight) × 100
```
 
This matters: it isn't a simple "7 out of 8 controls passed = 87.5%." A HIGH severity control (weight 20, like MFA) carries far more weight than a LOW severity one (weight 5, like EBS encryption). The result is also broken down by ENS domain, so the dashboard can show, for example, that "Access Control" sits at 100% while "Exploitation" sits at 0%.
 
The full result is dumped to `output/audit_results.json`, designed to integrate with a SIEM/SOAR or any external system.
 
### 3. The report generator (`src/reporter.py`)
 
From the same report object, it simultaneously generates:
 
- **An executive HTML dashboard**, with a Jinja2 template and **autoescape enabled** (explicit protection against XSS in the names of affected resources, which, after all, come from an AWS account and aren't fully trusted input), with Chart.js charts per domain.
- **A CSV** delimited with `;` (designed to open directly in Excel in Spanish-speaking environments) encoded as `utf-8-sig`, ready to feed into a GRC tool.
- The **JSON** already mentioned, for programmatic integrations.
### 4. The CLI (`src/main.py`)
 
This is the entry point. Using `colorama`, it prints a green/red/yellow summary of each control in the terminal, and at the end compares the resulting score against a configurable `--threshold` (80% by default). If compliance doesn't reach the threshold, the process exits with a non-zero status code — the detail that turns this from a pretty report into a **real quality gate** inside a pipeline.
 
```bash
# Simulation mode, no credentials needed
python -m src.main --mock
 
# Against a real account, with an 80% threshold
python -m src.main --region eu-west-1 --threshold 80
```
 
### 5. DevSecOps: the CI/CD quality gate
 
The repository includes a GitHub Actions workflow with two independent jobs:
 
- **IaC scanning with Checkov** over the Terraform code in `infra/`, catching insecure configurations *before* they get deployed.
- **ENS audit in mock mode** with a baseline 60% threshold, which also runs the `pytest` test suite and uploads all three reports (HTML, CSV, JSON) as downloadable artifacts of every run.
In fact, the repository itself includes a deliberately insecure example in `infra/main.tf` — an S3 bucket without *Block Public Access* and a Security Group with port 22 open to any IP — which serves as a test case to demonstrate that both Checkov and the auditor itself catch the non-compliance.
 
### 6. The governance layer
 
This is where the project moves beyond being "a technical tool" and becomes a complete GRC use case. Inside `docs/governance/` there are three documents built around a reference fictitious organization (Atlántico Cloud Solutions S.L.):
 
- **Information Security Policy (PSI)**, aligned with the basic principles of Article 5 of RD 311/2022 (comprehensive security, risk-based management, prevention-detection-response).
- **Statement of Applicability (SoA)**, which walks through every control in the catalog and documents whether it applies, its technical justification, and its status across the three phases of the case study (mock, AWS Live initial, AWS Live post-remediation).
- **Risk Analysis using the MAGERIT v3 methodology**, with a probability × impact matrix covering the assets (data in S3, IAM accounts, EC2 instances, audit logs), their threats, the intrinsic risk, the applied safeguard, and the residual risk after mitigation.
---
 
## Tech stack
 
- **Language**: Python 3.11+ (verified on Python 3.14.7)
- **AWS SDK**: `boto3 >= 1.34`, using the least-privilege `SecurityAudit` profile
- **Templating and reporting**: `Jinja2 >= 3.1` (with autoescape), Chart.js for the charts
- **CLI**: `argparse`, `colorama` for colored terminal output
- **Testing**: `pytest`, covering the scoring calculation, the per-domain breakdown, HTML/CSV generation, and `*:*` policy detection
- **IaC and DevSecOps**: Terraform + Checkov, orchestrated via GitHub Actions
---
 
## What this project demonstrates
 
Beyond the code, ENS-Cloud-Auditor is a complete **Compliance-as-Code** exercise: it starts from a real, demanding regulatory framework (the ENS, mandatory for any organization serving the Spanish Public Administration), translates it into verifiable technical controls against real AWS infrastructure, backs that verification with the governance documentation any auditor would ask for, and closes the loop by integrating it as an automatic quality gate inside a CI/CD pipeline.
 
The full source code, along with the rest of my cybersecurity tools and *writeups*, is available at [github.com/danielbarbeytotorres](https://github.com/danielbarbeytotorres).