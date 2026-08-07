---
layout: post
title: "Iptables and NETinVM - Implementation of Perimeter Security and Network Segmentation"
date: 2025-12-1
---

![NetinVM Photo](/img/netinvm.png)

## Introduction
In the context of **active defense of infrastructures**, the ability to design and deploy packet filtering policies is a fundamental skill. This article documents the hardening procedure developed within the framework of the course "**Network Security and Intelligent Threat Analysis**" of the Master's in Cybersecurity at **UNIR** (Universidad Internacional de La Rioja).

The proposed scenario simulates an incident response in the fictitious organization "Example," which has previously suffered a security breach. The project's objective is to restructure and secure its perimeter, transforming a flat and vulnerable network into a secure segmented architecture divided into 3 logical zones:
- **WAN** (*Internet*).
- **DMZ** (*Exposed Services*).
- **LAN** (*Internal Network*).
To effectively implement the requested filtering policies and rules in the academic practice, a central firewall based on Linux/Netfilter has been configured and documented.

## Technological Environment
For the deployment and validation of policies, I have used **NETinVM**. This tool is a complete virtualization platform for systems and networks contained in a single virtual machine image in VMware.

NETinVM allows deploying a complex network topology (including routers, firewalls, and end hosts) within a controlled environment, facilitating safe experimentation with network protocols and defense mechanisms without risk to the physical infrastructure.
- All documentation for the tool can be found [here](https://informatica.uv.es/~carlos/docencia/netinvm/netinvm.html).

## Theoretical Foundations for Understanding the Practice
The implemented solution is based on **Netfilter**, the packet filtering framework integrated into the Linux kernel. Unlike traditional stateless packet filters, a **SPI** (*Stateful Packet Inspection*) configuration was implemented.

The use of the **conntrack** module allows the firewall to remember the state of active connections (*NEW, ESTABLISHED, RELATED*). This is crucial for security, as it allows us to deny all incoming traffic by default and dynamically accept only the return packets corresponding to legitimate requests initiated from within the network, drastically reducing the attack surface.

## Methodology and Implementation Procedure
The procedure adopted to secure the network followed a "Default Deny" strategy, executed in the following phases:
1. An initial audit of the existing tables was performed (`iptables -L -v`). Since the system came from a compromised or misconfigured state, all existing rules were flushed to ensure a clean starting point and avoid conflicts with inherited rules.
2. The default policies for the *INPUT, FORWARD, and OUTPUT* chains were set to *DROP*. Technically and theoretically, this is superior to *REJECT* on the external perimeter, as the firewall silently drops packets, making enumeration and port scanning tasks more difficult for external attackers.
3. Before opening new services, the stability of the system was ensured by allowing traffic from *ESTABLISHED and RELATED* connections. This prevents the administrator from locking themselves out and optimizes firewall performance, as most packets will match this early rule.
4. Finally, some rules for specific required services, such as **DNS, HTTP/S, and SSH**, were enabled, strictly defining the input/output interfaces and source/destination IP addresses.

## Technical Deployment and Configuration
In the topology we will use during the practical application, we will deploy 4 machines within the VMware image:
- **fw**: A firewall that connects all segments of the network.
- **exta**: A machine on the internet that allows us to have an external view of our architecture.
- **dmza**: Web server in our DMZ, whose access we will manage from the firewall.
- **inta**: A machine in the internal network that allows us to have an internal view of our architecture.

The following figure represents both the topology and the interfaces and IPs of the network.

![Topology Photo](/img/netinvm_2.png)

Below is the final configuration applied to the central firewall (**fw**), commented for technical analysis.
- **Phase A:** Initialization and Base Policy
```bash
# Audit and cleanup of rules
iptables -t filter -L
iptables -t filter -F

# All traffic not explicitly authorized is dropped (Zero Trust Policy)
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT DROP
```

- **Phase B:** State Management
```bash
# Allow traffic belonging to already negotiated connections, so that responses obtained from the outside enter only if they were requested from inside.
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

- **Phase C:** Business Rules and Segmentation
```bash
# DNS resolution from the LAN to Cloudflare (IPs 1.1.1.1 and 1.0.0.1)
iptables -A FORWARD -i eth2 -o eth0 -s 10.5.2.0/24 -d 1.1.1.1 -p udp --dport 53 -m state --state NEW -j ACCEPT
iptables -A FORWARD -i eth2 -o eth0 -s 10.5.2.0/24 -d 1.0.0.1 -p udp --dport 53 -m state --state NEW -j ACCEPT

# Force internal web traffic through the Proxy/Web Server in DMZ. This redirects HTTPS requests from the LAN to the DMZ server for inspection or centralization.
iptables -t nat -A PREROUTING -i eth2 -p tcp --dport 443 -j DNAT --to-destination 10.5.1.10

# Internet outbound from the DMZ (for the Web Server)
iptables -A FORWARD -i eth1 -o eth0 -s 10.5.1.10 -p tcp --dport 443 -m state --state NEW -j ACCEPT

# Remote SSH administration from authorized management IP (exta)
iptables -A FORWARD -i eth0 -o eth1 -s 10.5.0.10 -d 10.5.1.10 -p tcp --dport 22 -m state --state NEW -j ACCEPT

# Update of the Firewall itself (Output)
iptables -A OUTPUT -o eth0 -d 82.194.78.250 -p tcp -m multiport --dports 22,443 -m state --state NEW -j ACCEPT

# Preparation for future RDP service in DMZ
iptables -A FORWARD -i eth2 -o eth1 -s 10.5.2.0/24 -d 10.5.1.89 -p tcp --dport 3389 -m state --state NEW -j ACCEPT
```

## Conclusion
The successful implementation of these policies in the NETinVM environment demonstrates how a granular configuration of **iptables** can mitigate significant risks. By controlling the flow of information between zones of different trust levels (Internet vs. DMZ vs. LAN), we protect critical assets and ensure the integrity of the network against potential external threats.