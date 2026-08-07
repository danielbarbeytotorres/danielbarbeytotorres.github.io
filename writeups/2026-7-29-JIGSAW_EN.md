---
layout: post
title: "Static and Dynamic Analysis of Jigsaw Ransomware"
date: 2026-7-29
---

## Introduction

In the Ethical Hacking and Malware Analysis course of the Master's in Cybersecurity at UNIR, this activity represented a qualitative leap compared to previous exercises: instead of analyzing sample code or exploiting a deliberately vulnerable machine, the objective was to dissect a **real malware sample** provided under controlled conditions by the university itself.

The sample, distributed under the name `BitcoinBlackmailer.exe`, turned out to be a variant of ransomware belonging to the well-known **Jigsaw** family: malware that encrypts the victim's files and uses psychological extortion techniques —visible timers and threats of progressive file deletion— explicitly inspired by the aesthetics of the *Saw* movie franchise, to pressure the payment of a ransom in Bitcoin.

Working with a real sample requires, above all, discipline: any mistake in isolating the environment could compromise real systems. This article documents both the construction of that secure laboratory and the complete analysis process, both static and dynamic, on the sample.

## Laboratory Preparation

A virtual machine with Windows 10 Pro (x64) was deployed, deliberately configured in a "generic" manner: without linking to real Microsoft accounts, with telemetry, advertising identifiers, and location services disabled, to avoid any leakage of personal information to the sample. For the same reason, Microsoft Defender's real-time protection was completely disabled, preventing the system from neutralizing the threat before being able to observe its behavior.

The toolkit deployed included **Sysinternals Suite** (Process Explorer and Process Monitor) for monitoring processes, logging, and real-time file system activity; **PEStudio** for static inspection of the executable without executing it; **Regshot** to compare the state of the Windows registry before and after infection; **Wireshark** to capture the generated network traffic; and **Pafish**, a tool that checks if the analysis environment presents detectable characteristics by anti-virtual machine or anti-*sandbox* techniques.

Before detonation, the network adapter was disconnected at the virtualization level —it is not enough to disable it from the operating system itself— and reference captures were made with Regshot and a snapshot of the virtual machine as a restoration point.

## Static Analysis: First Clues Before Execution

Without yet executing the sample, PEStudio already revealed several warning signs: a **high entropy**, indicative that the code is packed or obfuscated; the **absence of a valid digital signature** certifying a legitimate author; and, among the imported functions, two particularly revealing libraries: `mscoree.dll`, the execution engine of .NET Framework —indicating that the malware is developed in C#—, and `crypt32.dll`, responsible for the cryptographic operations that would later be used to encrypt the victim's files.

At this point, an attempt to read the text strings from the binary was unsuccessful: being packed, the real purpose of the program remained hidden. That opacity would, as seen later, have a very short life.

## Dynamic Analysis: Execution Reveals Its True Face

Before detonating the sample, it was checked with Pafish that the environment was indeed detectable as a virtual machine —the VirtualBox drivers were identified—. The interesting fact was not that the environment was detectable, but the malware's reaction to it: **it executed anyway**, without aborting or altering its behavior. This reveals that, unlike more sophisticated samples that actively check if they are being analyzed, this variant of Jigsaw lacks advanced evasion techniques for analysis environments.

Approximately two minutes after execution, the malware displayed a graphical interface with the characteristic imagery of *Saw*: a visible timer and a message threatening to progressively delete the victim's files if $150 in Bitcoin was not paid.

![JIGSAW](/img/JIGSAW_1.png)

*Figure 1. Psychological extortion of the malware BitcoinBlackmailer.exe in execution. Own elaboration.*

### Process Behavior

Analysis with Process Explorer showed that the original executable copies and renames itself as `drpbx.exe`, in a rather clumsy but effective attempt to masquerade as the Dropbox client. Inspecting the memory of this process confirmed what the entropy had already hinted: the binary is **unpacked in RAM**, revealing clear text strings that were unreadable on disk, including the ransom message ("*Your computer files have been encrypted*") and the attacker's Bitcoin wallet address. Among the process *handles*, a **mutex** object (`\Sessions\1\BaseNamedObjects\SM0:6696:304:WilStaging_02`) was also identified, whose function is purely defensive from the attacker's perspective: to ensure that only one instance of the ransomware runs at a time, preventing two concurrent processes from corrupting the encryption process itself.

![STRINGS](/img/JIGSAW_2.png)

*Figure 2. Capture of the strings from memory.*

![HANDLES](/img/JIGSAW_3.png)

*Figure 3. Capture of the handles where the Mutant can be seen.*

### Registry Behavior

The comparison from Regshot between the state before and after infection revealed the creation of keys associated with remote access services —`HKLM\SOFTWARE\Microsoft\Tracing\drpbx_RASAPI32` and `...\drpbx_RASMANCS`—, in addition to multiple `RegQueryValue` queries logged by Process Monitor against the system's cryptography keys (`HKLM\SOFTWARE\Microsoft\Cryptography`), a crucial prerequisite before initiating any encryption routine.

![REGSHOT](/img/JIGSAW_4.png)

*Figure 4. Capture of the Regshot log after the "2nd shot".*

![PROCMON](/img/JIGSAW_5.png)

*Figure 5. Evidence in the Process Monitor tool of the "RegQueryValue" calls made by the drpbx.exe process.*

### Disk and Network Behavior

At the file system level, the malware installs itself in `%AppData%\Local\Drpbx\` and actively scans user directories for documents and images, which it encrypts and modifies their extensions. On the network side, although the laboratory was deliberately kept isolated from the internet, Wireshark captured non-trivial outgoing traffic: DNS queries and multiple attempts to establish TCP and TLS sessions to external IP addresses, consistent with an attempt to notify the infection to a command and control server or to retrieve a public encryption key.

![WIRESHARK](/img/JIGSAW_6.png)

*Figure 6. Capture of the traffic detected in Wireshark.*

## Indicators of Compromise (IOC)

From the overall analysis, several clear and directly actionable indicators of compromise were extracted for a defense team: the installation path (`%AppData%\Local\Drpbx\drpbx.exe`), the name of the impersonated process (`drpbx.exe`), the unique instance mutex (`WilStaging_02`), the created registry keys, and the external IP addresses contacted during the network phase.

## Final Reflection

Beyond the specific case, this exercise illustrates a central idea of malware analysis: the difference between what a binary **claims to be** on disk —high entropy, unreadable strings, no clear clues— and what it **actually does** during execution. The comparison between static and dynamic analysis is not a methodological redundancy; it is precisely the mechanism that allows us to penetrate the packing and reach the real behavior: file encryption, extortion, minimal persistence, and a limited but present attempt at external communication.

Identifying that the malware is built on .NET from a single imported DLL (`mscoree.dll`) also has an immediate practical consequence: it directly guides the next phase of the investigation, should a deeper code analysis be needed, towards specific decompilation tools for this environment, such as ILSpy, capable of reconstructing the source code in C# with a fidelity much higher than that of a generic disassembler. Knowing which tool to use after a finding is, in practice, as important as the finding itself.

If anyone is interested in the dynamic analysis I conducted on this ransomware and wants to take a closer look, I leave the download link **[here (PDF)](/archivos_posts/JIGSAW.pdf)**.