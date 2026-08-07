---
layout: post
title: "Metasploitable2-DefGen"
date: 2025-12-2
---

![Photo of Metasploitable 2](/img/metasploitable2_1.png)

## Introduction

Today I wanted to talk about something I have been programming for a few weeks as part of my final project. It is the tool **Metasploitable2-DefGen**, a tool that is basically like having an artificial intelligence that resolves the vulnerabilities of a specific machine (in this case, Metasploitable 2).

If you have ever tried to search on Google for ways to mitigate the hundred or so vulnerabilities that OpenVAS can detect in Metasploitable 2, you will come to the conclusion that there is not a single page that has managed to document absolutely all the mitigations. This is a hassle when dealing with such vulnerabilities, as it is likely that you will not find information on a specific vulnerability of the machine online.

To solve this, I have created a **Python agent** that uses artificial intelligence (in this case, that of the OpenAI API) to automatically generate defense scripts.

You can see the repository of the tool here: https://github.com/danielbarbeytotorres/Metasploitable2-DefGen

## Key Ideas
**Metasploitable2-DefGen** is a tool that takes vulnerability descriptions (in JSON format, because we are organized people) and uses a **LLM (like GPT-4)** to write Bash scripts that resolve them.

But be careful, this is not just any hastily made script: The agent is **specifically trained** to know that it is dealing with **Ubuntu 8.04** (that is, Metasploitable 2). **Utilities of this**:
- It knows that in Ubuntu 8.04 **systemctl does not exist** and uses SysV init, update-rc-d among other old things.
- It has a **very important rule**: It NEVER closes port 22 (SSH). This way, a script cannot lock you out of your own machine.
- If the solution requires you to enter a password manually (like changing the VNC password), the agent does not make one up. It stops the service or secures it locally (127.0.0.1) and leaves the pending mitigation in /tmp/mitigation_todo.log for someone to perform that human part.
- You can throw it **a folder full of vulnerabilities** and the agent will process the vulnerabilities concurrently with several workers at once. Additionally, depending on your resources, you can select the number of workers you want to use at the same time.

## Operation
You can find the complete installation and operation from scratch of the tool in its own README.md: https://github.com/danielbarbeytotorres/Metasploitable2-DefGen/blob/main/README.md

## Important
To use the tool, if you decide to use the LLM it uses by default, it is important to know that the OpenAI API is not free. For the implementation of my entire final project, I only spent €5 on all the tests and final testing, so you won't break the bank either.

![Photo of OpenAI](/img/openai_1.png)

## Conclusion
That's all. If you are studying cybersecurity or computer science, you are struggling with vulnerable machines and need help, try using this tool. I highly recommend it!

https://github.com/danielbarbeytotorres/Metasploitable2-DefGen