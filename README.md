# Threatgate - Automated Webapp Threat Prevention
Project status: In development

## Overview
The aim of this project is to design and implement an automated protection system for web applications focused on preventing malicious requests from reaching the backend application. 

## Problem Statement
As 2027 approaches, the influx of cyberattacks makes it clear that the question is no longer about whether cyberattacks are going to become increasingly automated and AI-assisted, but whether enterprises are prepared to defend against them at scale.

Relying solely on Security Operational Controls will leave organizations exposed to attacks that could otherwise be prevented. I believe a layered approach to defending applications is essential, where automated preventative controls serve as the first line of defence, mitigating threats before human intervention becomes necessary

This project investigates how automated preventative controls can reduce exposure to common web application attacks and complement existing security operations. 

## Project Objectives 
- Implement a reverse proxy to manage incoming web traffic.
- Deploy a Web Application Firewall (WAF) to identify and block malicious requests.
- Implement rate limiting to mitigate excessive requests.
- Explore behavioural detection to identify suspicious traffic patterns.
- Investigate virtual patching as a vulnerability mitigation technique.
- Evaluate the effectiveness and limitations of the implemented security controls.

## Proposed Architecture
Browser (client) --> Reverse Proxy[WAF] --> Backend Application

Various tools will be used, such as Linux for the operating system, Nginx for the proxy server, Python for security automation and behavioural detection, and git/github for version control and documentation. 

## Documentation
This repository will document Threatgate's development process, including technical research, architectural decisions, configurations, testing results, challenges, and lessons learned.

## Disclaimer
This project is intended for education and defensive cybersecurity purposes. The use of generative AI is used selectively as a learning tool, with an emphasis on developing independent technical understand and practical skills.  
