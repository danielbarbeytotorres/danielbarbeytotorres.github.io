---
layout: post
title: "OpenVAS-Report-Splitter: My new tool for post-processing an OpenVAS report"
date: 2025-11-27
---

![OpenVAS Photo](/img/openvas_1.png)

# OpenVAS-Report-Splitter: My new tool for post-processing an OpenVAS report

[OpenVAS-Report-Splitter Code](https://github.com/danielbarbeytotorres/OpenVAS-Report-Splitter.git)

If you work in cybersecurity or pentesting, you know that OpenVAS is a service that allows you to scan a host to find its vulnerabilities. The problem is not the scan itself, but that when it finishes, it generates a very long report that is difficult to process to extract only what you are interested in.

Based on this concept, I had an idea: Create a tool that automates and processes the report to clearly identify the vulnerabilities detected in that scan.

## What does the tool do?
In essence, it retrieves the report in XML format via the OpenVAS API (gvm-cli), parses it to JSON, and splits the result into multiple .json files where each one represents each of the vulnerabilities that have been found.

![Tool Output](/img/openvas_2.png)

## How do I download the tool?
It's very easy:
- Clone the repository from my Github: git clone https://github.com/danielbarbeytotorres/OpenVAS-Report-Splitter.git
- Navigate into it: cd OpenVAS-Report-Splitter
- Read the **README.md** to learn how to configure the tool with your parameters.

I hope it is useful to someone! All feedback is welcome.