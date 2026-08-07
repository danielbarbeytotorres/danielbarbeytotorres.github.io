---
layout: post
title: "VPN Workshop with IPsec (strongSwan) and OpenVPN"
date: 2025-11-26
---

![Cover photo](/img/strongswan_1.png)

## Introduction
During my studies, in the Network Design course, I completed one of the most dense and technical workshops I had done up to that point in networking: **Creating, configuring, and deeply understanding a network with IPsec (strongSwan) and a TLS VPN with OpenVPN**.

The goal of the workshop was to start from a simulated network environment and, step by step, build secure tunnels, understand the internal mechanisms of encryption and authentication, and experiment with routing, firewalling, and performance.

Below, I summarize the theoretical part, my journey through the workshop, and the most important practical results.

## Laboratory Environment and Basic Concepts
The workshop is based on a test network that simulates two corporate sites (LAN1 and LAN2), a simulated "Internet," and several client nodes ("roadwarriors").

![Network diagram of the strongSwan test environment](/img/strongswan_2.png)

The **objective** was to understand:
- How Linux routes
- What a firewall is, what it allows, what it blocks, and how
- How NAT changes addresses
- Why IPsec needs special rules
- How TLS VPNs introduce new virtual interfaces

## Routing: Understanding Real Traffic
In this part, I simply reviewed the routing tables of each machine as a refresher to get into the subject, following what was requested in the statement. The **key idea** was that a machine can only send traffic to networks it knows through its routing table. That is, without additional routes, *there is no cross-connectivity*, which will later be essential to understand how IPsec "creates" that connectivity.

## NAT and Firewall
The host's firewall uses iptables rules to isolate networks:
- Blocks LAN1 → LAN2
- Blocks LAN2 → LAN1
- Blocks the physical host
- Isolates everything except local communications

The **most important things I learned**:
- An ACCEPT cannot be introduced as the first rule in FORWARD, because it breaks isolation.
- MASQUERADE allows "fooling" a host into thinking everything comes from the router.
- SNAT only affects outgoing traffic, not return traffic → that's why Carol couldn't respond to Alice.

## strongSwan (IPsec)
This is where the most important part began: **Creating real IPsec tunnels, analyzing SA (*Security Associations*), viewing algorithms, interferences, MTU, advanced routing, etc.**

## OpenVPN (TLS)

![Network diagram of the strongSwan test environment](/img/openvpn_1.png)

This last part involved setting up a TLS VPN with OpenVPN. I learned that OpenVPN works with:
- TLS for authentication and session establishment.
- X.509 certificates
- TUN/TAP interfaces
- Asymmetric certificates (AES-128-CBC by default)
- PKI infrastructure created with EasyRSA.
- Etc.

## Practical Journey of the Workshop
At the very bottom, I will include **the report on my experience in the workshop**, with **statements** and the **responses** along with screenshots of the commands executed. As a final comparison, I wanted to show a table summarizing the **most important differences between IPsec and TLS** that I gathered during the practice:

| Aspect        | strongSwan (IPsec)       | OpenVPN (TLS)                        |
| ------------- | ------------------------ | ------------------------------------ |
| OSI Layer     | L3 (kernel)              | L4-L5 (user space)                   |
| Authentication | Certificates, PSK        | TLS Certificates                     |
| Complexity     | High                     | Medium                               |
| Performance    | Very high (kernel)      | Lower, depends on MTU/CPU           |
| Typical Use    | Enterprises, sites, routers | Mobile clients, remote servers      |

## What I Take Away from the Workshop
This workshop meant understanding **real networks**. From this, I take knowledge:
- Practical mastery of routing and NAT in Linux.
- Deep understanding of how IPsec tunnels work.
- Ability to interpret IKEv2 logs and SAs.
- Experience creating PKI and configuring OpenVPN from scratch.
- Real knowledge of how MTU affects VPNs.
- Control over *iptables*, *policy routing*, and XFRM.

## Link to Download My Workshop Report !!

📄 **[Here you can download the statement to practice with this tool (PDF)](</archivos_posts/Taller_strongSwan_enu.pdf>)**

📄 **[Here you can download the report I made to practice with this tool (PDF)](</archivos_posts/Taller_strongSwan_mem.pdf>)**