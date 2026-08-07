---
layout: post
title: "eMarisma - Risk Analysis"
date: 2026-2-4
---

![Project overview in eMarisma](/img/eMarisma_dashboard.png)


**[Link to my technical risk management report conducted in eMarisma (PDF)](/archivos_posts/AR_eMarisma)**

## 1. Introduction

### 1.1. Management Vision

Industrias Vaine has established itself as a reference entity in the technological ecosystem of Gotan City, operating as a multinational organization specialized in the development, implementation, and deployment of cybersecurity solutions, strategic intelligence, and secure communication systems. The nature of its operations places the company at the epicenter of a highly sensitive sector, where the integrity of information is not merely an operational requirement but the fundamental asset that underpins its business model.   

Under the direction of its owner, Bruno Vaine, the organization has initiated a significant strategic shift. Despite having a robust technical infrastructure and a highly qualified human capital, management has identified a critical need for maturation in its IT corporate governance. The underlying motivation is the transition from a security management model based on individual technical competence to a formalized and auditable model, with the explicit goal of aligning organizational processes with the international standard ISO 27001. This decision is not merely administrative; it responds to a need to ensure the integrity of future developments and to maintain the trust of a market that demands excellence standards in data protection.   

### 1.2 Alfredo Project of Gotan

The main catalyst for this risk analysis is the development of the so-called "Alfredo Project of Gotan." This asset represents the technological forefront of Industrias Vaine: an advanced prototype that integrates artificial intelligence (AI) algorithms with state-of-the-art defensive capabilities.   

The criticality of this project is dual. On one hand, it represents a massive investment in Research and Development (R&D) and the promise of a significant competitive advantage in the defense market. On the other hand, its high technological value makes it a priority target ("high-value target") for unfair competitors as well as national adversaries and malicious actors within the Gotan City environment. The sensitivity of the data processed by this prototype implies that any compromise in its confidentiality, integrity, or availability could have catastrophic consequences, not only financial but also reputational and strategic for national security.   

### 1.3 Scope

This technical report synthesizes the results of a comprehensive risk analysis managed through the eMARISMA platform. The defined scope for this study encompasses the entire lifecycle of the "Alfredo Project of Gotan," extending beyond the logical boundaries of the software to include operational procedures, involved personnel, physical locations (such as the Data Processing Center), and support departments that interact with the asset.

Methodologically, the analysis has focused on assessing the maturity level of existing controls, starting from an initial pre-audit. It is important to highlight that this iteration of the analysis excludes unspecified control domains, which will be addressed in subsequent phases of the implementation of the Information Security Management System (ISMS).   

### 1.4. Internal Context

The analysis of the internal context exposes a fascinating dichotomy that defines the current risk profile of the company.
- Industrias Vaine is not lacking in tools or talent. The organization possesses an advanced logical infrastructure, highlighting its own Data Processing Center (DPC) and an internal perimeter firewall that segments critical traffic. It also has incident response teams and highly qualified technical personnel capable of managing complex threats from an operational perspective.   
- Weakness in Governance: Despite technical excellence, a "security culture" has been detected that lacks official formalization.

### 1.5. External Context

The operational environment of Industrias Vaine, located in Gotan City, acts as a threat multiplier.
- Gotan City is described as a hostile environment with high crime rates and a constant frequency of cyberattacks. This elevates the baseline probability of any external threat, forcing the company to maintain a permanent defensive posture.   
- The defensive nature of the company's products generates intense pressure from competitors and adversaries. Additionally, the company must navigate complex data protection regulations. Non-compliance with these regulations, resulting from a data leak from the "Alfredo Project," could lead to severe legal penalties.   
- There is a critical dependency on suppliers for the development of the project. Furthermore, the external environment presents risks of environmental incidents that could impact the physical availability of the facilities and, consequently, the project.

## 2. Asset Identification and Valuation

The risk analysis process began with a comprehensive inventory and valuation of the assets involved in the "Alfredo Project of Gotan." A valuation scale from 1 (Very Low) to 5 (Very High) was used, considering dimensions of Confidentiality, Integrity, and Availability (CIA). The predominance of high valuations (4 and 5) underscores the critical nature of the infrastructure of Industrias Vaine.

Below is the breakdown of the identified assets, their function within the company's ecosystem, and their strategic valuation.   

![Project overview in eMarisma](/img/eMarisma2_1.png)

| Identified Asset | Description | Value (1-5) | Valuation Justification |
| :--- | :--- | :--- | :--- |
| Alfredo Project of Gotan | Advanced AI and defense prototype. Main asset of the analysis. | 5 (Very High) | Represents the future Core Business and competitive advantage of the company. Its loss implies strategic failure. |
| DPC of Gotan City | Data Processing Center. Physical installation with servers and storage. | 5 (Very High) | It is the physical heart of the organization. Supports all critical systems; its failure halts the entire operation. |
| GitLab Repository | Version control platform for classified projects. | 5 (Very High) | Contains Intellectual Property (IP) in its purest form (source code). |
| Cryptographic Analysis Cluster | Servers dedicated to algorithm testing and decryption. | 5 (Very High) | Essential for validating the security of communications; critical R&D tool. |
| Perimeter Firewall | Security device that filters Internet/Intranet traffic. | 4 (High) | First line of logical defense. Its compromise exposes the internal network to direct attacks. |
| Threat Intelligence | Databases and feeds on international actors and attack vectors. | 4 (High) | Vital information for proactive decision-making in cybersecurity. |
| Guest Wi-Fi Network | Wireless network for external visitors. | 2 (Low) | Potential risk vector if not isolated. Requires strict control. |
| Ambient Speakers | IoT devices in common areas. | 1 (Very Low) | Possible lateral entry point (pivot) if they present firmware vulnerabilities. |
| Automated Lighting | Home automation systems in common rooms. | N/A (Support) | Support asset that could be exploited for physical disruption or surveillance. |
| Wired Network (break room) | Network infrastructure in non-productive areas. | N/A (Support) | Extension of the physical attack surface within the facilities. |

Next, the current effectiveness of the controls analyzed in the pre-audit conducted on the company is shown:

![Project overview in eMarisma](/img/eMarisma2_6.png)

## 3. Threat Analysis and Risk Assessment
Using the MAGERIT threat catalog integrated into eMarisma, the most pertinent threats for the environment of Industrias Vaine were modeled. The resulting quantitative analysis is alarming and fully justifies the initiative for formalizing security. The 5 most significant threats were selected based on their impact and probability.

![Project overview in eMarisma](/img/eMarisma2_2.png)

### 3.1. Threat 1: Disclosure of information about the DPC of Gotan City [A.19]

This threat focuses on the loss of confidentiality regarding the location, design, or technical characteristics of the Data Processing Center.
- **Probability of Occurrence**: 100%. This maximum value indicates certainty. In the environment of Gotan City, it is assumed that adversaries are actively attempting to obtain this information continuously.   
- **Estimated Risk**: 500. The maximum possible risk level on the scale used.
- **Identified Attack Vectors**:
  - Targeted social engineering to manipulate disgruntled personnel to obtain credentials or blueprints.
  - Inadvertent data leakage by employees due to the lack of information classification policies ("Security by Obscurity" failure).
  - Interception of unencrypted communications related to DPC management.
- **Potential Impact**: Disclosure exposes the infrastructure to physical attacks (sabotage, kinetic intrusion), eliminates competitive advantage, and erodes investor trust. Additionally, it carries severe regulatory penalties.   
- **Resulting Risk**: 268,201.
The immediate formalization of a security policy and Non-Disclosure Agreements (NDA) is critical to reduce the human factor as an attack vector.

### 3.2. Threat 2: Disclosure of information about the Alfredo Project of Gotan [A.19]
The risk of industrial espionage regarding the AI prototype is existential for the company.
- **Probability of Occurrence**: 100%.
- **Estimated Risk**: 500.
- **Attack Vectors**: Transfer and capture of unencrypted files; exfiltration via removable media or unmonitored digital channels.
- **Potential Impact**: Direct plagiarism of the project, total loss of investment in R&D, and irreparable reputational damage.
- **Proposed Mitigation Measures**: Implementation of robust encryption in repositories and transit, and deployment of DLP (Data Loss Prevention) solutions to monitor the exit of sensitive information.
Given that this is the main business asset, the lack of efficiency in current controls exposes the company to unacceptable vulnerabilities.   

### 3.3. Threat 3: Disclosure of information about the GitLab repository [A.19]
The source code hosted in GitLab is the "secret formula" of Industrias Vaine.
- **Probability of Occurrence**: 100%.
- **Estimated Risk**: 400.
- **Attack Vectors**: Manipulation of personnel, weak or stolen credentials, and accidental exposure of the repository (e.g., public configurations by mistake).
- **Resulting Risk**: 214,561.
- **Mitigation Measures**: Mandatory strong authentication (MFA) for all access and periodic audits of roles and permissions to ensure the principle of least privilege.

### 3.4. Threat 4: Administrator errors regarding the Alfredo Project of Gotan [E.2]
- **Probability of Occurrence**: 80%. Very high due to the informality of technical processes.
- **Estimated Risk**: 320.
- **Causes of Error**:
  - Deployment of faulty updates without going through staging environments (laboratory).
  - Accidental assignment of privileged permissions to incorrect users.
- **Potential Impact**: Inadvertent data deletion, service downtime, and accidental deactivation of defense mechanisms, leaving the system exposed.
- **Resulting Risk**: 163,832.
- **Mitigation**: Formalization of Change Management policies and backup procedures (backups/snapshots).

### 3.5. Threat 5: Unauthorized access to the DPC of Gotan City [A.11]
Direct physical or logical intrusion into the heart of the infrastructure.
- **Probability of Occurrence**: 80%.
- **Estimated Risk**: 320.
- **Attack Vectors**: Use of compromised credentials to bypass the perimeter and perform lateral movement towards the DPC management network.
- **Potential Impact**: Direct sabotage of hardware, physical theft of disks/servers, and total compromise of the network.
- **Resulting Risk**: 172,296.
- **Mitigation**: Strict network segmentation (logical isolation of the management network) and hardening of physical access control. 

## 4. Interpretation of Results
The analysis report includes visual representations that synthesize the risk situation of the company. Although the images reside in the original document, their textual description allows us to draw vital conclusions about the effectiveness of the proposed security strategy.

### 4.1 Heat Maps

![Project overview in eMarisma](/img/eMarisma2_3.png)

#### Estimated Risk Map
This chart shows a concerning density of risks located in the "Severe" and "Moderate" quadrants. This validates the initial hypothesis that the lack of formal governance is exposing the organization to unsustainable risk levels. Threats to the DPC and the Alfredo Project dominate this red zone.

![Project overview in eMarisma](/img/eMarisma2_4.png)

#### Resulting Risk Map
After the theoretical application of controls and treatment plans, a vertical shift of the risk points is observed. The vertical shift indicates a significant reduction in the Impact of threats. However, the report explicitly states that there are no notable improvements in the probability of occurrence.

This suggests that the proposed controls are primarily mitigative (reduce damage) or detective, but the organization continues to operate in an environment where the probability of incidents (attacks, errors) remains very high. This is consistent with the hostile environment of Gotan City and the informal internal culture.

### 4.2 Vulnerability vs Inherent Risk Chart
The scatter plot correlating system exposure (vulnerability) with inherent risk reveals the distribution of threats:

![Project overview in eMarisma](/img/eMarisma2_5.png)

- **Acceptable Risk Zone**: Most assets fall into this zone after treatment, which is positive.
- **Major and Limit Risk Zones**: A significant percentage of risks persist in these critical categories.
- Extreme values (in red) with an Inherent Risk between 200 and 300 are visually highlighted. These points unequivocally correspond to the critical threats analyzed earlier (DPC and Alfredo Project). The persistence of these high values even in the "Resulting" scenario indicates that certain inherent risks in the defense business are difficult to eliminate completely and require constant monitoring. 

## 5. Risk Treatment Plan (RTP)
To close the gap between the estimated risk (500) and the company's risk appetite (Low), two specific treatment plans have been designed. These plans are not mere technical suggestions but initiatives for organizational change management.

### 5.1. Treatment Plan 1: Formalization of the Disciplinary Process
This plan addresses the human and legal dimension of security, tackling the "informal culture" at its roots.
- **Control Code**: [A.06.04] Disciplinary Process.
- **Execution Responsibilities**: Human Resources Department (HR) and the Information Security Officer (CISO/RSI).   
- **Implementation Schedule**:
  - Expected Start: March 1, 2026.
  - Expected Completion: May 1, 2026.
  - Total Execution: June 1, 2026.
- **Action Description**: The plan consists of defining, formalizing, and communicating clear sanctioning policies. These policies will be contractually linked to the General Information Security Policy. Specific clauses will be included in employment contracts detailing the consequences (up to dismissal) for non-compliance with security rules.   
- **Objective and Expected Outcome**: The objective is deterrence. It seeks to eliminate the perception of impunity regarding poor security practices and standardize the response to internal incidents. The expected outcome is a drastic reduction in incidents caused by negligence or internal malice.
- **Target Residual Risk**: Low / Acceptable.

### 5.2 Treatment Plan 2: Learning and Continuous Improvement
This plan seeks to transform incidents into knowledge assets, breaking the cycle of repetitive errors.
- **Control Code**: [A.05.27] Learning from information security incidents.
- **Execution Responsibilities**: Information Security Officer (RSI) and the Incident Response Team.   
- **Implementation Schedule**:
  - Expected Start: April 1, 2026.
  - Expected Completion: June 15, 2026.
  - Total Execution: July 1, 2026.
- **Action Description**: Development of a standardized protocol for forensic and operational analysis post-incident (post-mortem). This process does not seek to assign blame but to identify root causes. The intelligence obtained will be used to dynamically update security policies, training plans, and the risk matrix.   
- **Objective and Expected Outcome**: Establish a continuous improvement cycle (PDCA - Plan, Do, Check, Act). The result will be an evolutionary defense: each incident suffered will strengthen the organization's immunity against similar future threats.
- **Target Residual Risk**: Low / Acceptable.

## 6. Conclusion
1. The risk analysis conducted on Industrias Vaine provides a clear snapshot of an organization in transition. The company possesses the necessary technological assets to lead the market, but its risk management infrastructure is dangerously lagging behind the sophistication of its own creations.

2. The discrepancy between the estimated risk (500) and the acceptable risk demands immediate action. Technology alone cannot mitigate threats that exploit the lack of procedures, such as social engineering or administrative errors.

3. The most probable (100%) and highest impact threats are linked to the human factor. The implementation of Treatment Plan 1 (Disciplinary Process) is as critical as any firewall update.

4. The proposed steps in this analysis lay a solid foundation for future ISO 27001 certification. By documenting processes, defining roles, and establishing continuous improvement cycles, Industrias Vaine not only reduces its current risk but also aligns with the international standards that its management pursues.

---
**Written by Daniel Barbeyto Torres**, *supported by language model tools for writing.*