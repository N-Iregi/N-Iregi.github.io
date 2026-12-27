---
title: Lab Challenges
layout: single
permalink: /labs/
author_profile: true
---

A documented record of hands-on security labs, CTF challenges, and incident
response write-ups organized by domain—covering SOC & Blue Team, Cloud
Security, AppSec & Offensive Security, Networking, OS Internals, and
Low-Level Analysis. Labs marked **↗** open on Hashnode.

---

## 🛡️ SOC, Incident Response & Threat Analysis
Packet analysis, malware C2 investigation, SIEM/monitoring, and detection engineering.

- **[TryHackMe: Carnage — Malware PCAP & Cobalt Strike C2 Analysis](/labs/thm-carnage/)**
  — Full incident response report analyzing `carnage.pcap` in Wireshark with VirusTotal enrichment. Covers initial malicious archive delivery (`documents.zip` / `chart-1530076591.xls`), TLS/SNI inspection, Cobalt Strike C2 beaconing with spoofed `ocsp.verisign.com` Host headers, post-infection `api.ipify.org` IP reconnaissance, outbound SMTP malspam (1,439 packets), IOC tables, containment steps, and SIEM/IDS detection logic.
- **[HTB Academy: Introduction to Network Traffic Analysis](/labs/network-htb-intro-to-nta/)**
  — tcpdump and Wireshark across five lab scenarios: traffic baselining, packet filtering, file extraction from HTTP, live incident analysis (Netcat shell detection), and RDP decryption using a recovered RSA key. Includes full incident analysis workflow and module completion certificate.
- **[Azure Monitor, Microsoft Defender for Cloud, JIT Access & Microsoft Sentinel](/labs/azure-monitor-defender-jit-sentinel/)**
  — Cloud SIEM, security posture monitoring, and Just-In-Time VM access configuration.

---

## ☁️ Cloud Security & Architecture
AWS and Azure hardening, IAM, serverless security, and misconfiguration exploitation.

### Cloud Exploitation & CTF
- **[IAM Privilege Escalation by Policy Rollback](/labs/cloudgoat-iam-rollback/)** *(CloudGoat)*
- **[Vulnerable Lambda – Serverless Privilege Escalation](/labs/cloudgoat-vulnerable-lambda/)** *(CloudGoat)*
- **[AWS S3 Enumeration & Credential Exposure](/labs/aws-s3-enumeration/)**
- **[Flaws AWS Challenge](/labs/flaws-challenge/)**
- **[Three — AWS S3 Misconfiguration ↗](https://m0ng00s3-blog.hashnode.dev/hack-the-box-lab-three)** *(HackTheBox)*
  — Cloud misconfiguration exploitation via exposed S3 bucket. Covers cloud enumeration, credential exposure, and web shell upload.

### Azure Security & Hardening
- **[Azure Key Vault & Always Encrypted](/labs/azure-key-vault-always-encrypted/)**
- **[Azure Network Security Groups and Application Security Groups](/labs/azure-nsg-asg/)**
- **[Azure Role Based Access Control](/labs/azure-role-based-access-control/)**
- **[Azure Firewall](/labs/azure-firewall/)**

---

## 🕸️ AppSec & Offensive Security
Web exploitation, Active Directory attacks, reconnaissance, and privilege escalation chains.

### Web & Application Security
- **[Appointment — SQL Injection ↗](https://m0ng00s3-blog.hashnode.dev/hack-the-box-appointment)** *(HackTheBox)*
  — SQL injection against a web application login. Covers SQLi syntax, authentication bypass, and database-backed web app enumeration.
- **[Bike — Node.js SSTI & Sandbox Escape ↗](https://m0ng00s3-blog.hashnode.dev/hack-the-box-bike)** *(HackTheBox)*
  — Server-Side Template Injection in Handlebars, sandbox escape via `process.mainModule`, remote code execution chain.
- **[Pennyworth — Jenkins RCE ↗](https://m0ng00s3-blog.hashnode.dev/hack-the-box-pennyworth)** *(HackTheBox)*
  — Misconfigured Jenkins instance with default credentials leading to remote code execution via Groovy script console.
- **[Vaccine — PostgreSQL SQLi & sudo Abuse ↗](https://m0ng00s3-blog.hashnode.dev/hack-the-box-vaccine)** *(HackTheBox)*
  — FTP enumeration, hash cracking, PostgreSQL SQL injection to RCE, privilege escalation via misconfigured sudo binary.

### Infrastructure, AD & Enumeration
- **[Responder — NTLM Poisoning & Password Cracking ↗](https://m0ng00s3-blog.hashnode.dev/hack-the-box-responder)** *(HackTheBox)*
  — NTLM hash capture via LLMNR/NBT-NS poisoning with Responder, offline cracking with Hashcat. Active Directory authentication attack chain.
- **[Funnel — SSH Tunneling & FTP Anonymous Auth ↗](https://m0ng00s3-blog.hashnode.dev/hack-the-box-funnel)** *(HackTheBox)*
  — Anonymous FTP authentication exposing cleartext credentials, SSH local port forwarding to pivot into internal services.
- **[Scanning for SMB Vulnerabilities with enum4linux ↗](https://m0ng00s3-blog.hashnode.dev/scanning-for-smb-vulnerabilities-with-enum4linux)** *(Cisco Ethical Hacker)*
  — Use `enum4linux` to enumerate SMB shares, users, and vulnerabilities.

### OSINT & Reconnaissance
- **[OSINT Tools: SpiderFoot, Recon-ng & the OSINT Framework](/labs/osint-tools-spiderfoot-recon-ng/)**
  — Username enumeration with WhatsMyName, automated footprinting with SpiderFoot, and structured modular recon with Recon-ng. Covers passive vs active scanning trade-offs.

---

## 🌐 Network Security & Configuration
Enterprise routing, switching, VPNs, protocol fundamentals, and traffic inspection.

### Network Engineering & Hardening
- **[Build a Switch and Router Network — Packet Tracer](/labs/network-packet-tracer-switch-router/)**
  — Configure a Cisco router and switch with dual-stack IPv4/IPv6, implement IOS security hardening, and verify routing between subnets.
- **[Packet Tracer WLAN Configuration](/labs/network-packet-tracer-wlan/)**
  — Configure a home wireless router with WPA2-PSK and an enterprise WLC with two WLANs — one WPA2-Personal, one WPA2-Enterprise with RADIUS (802.1x) authentication. Includes VLAN interface setup, DHCP scoping, and SNMP integration.
- **[VLANs and Secure Switch Configuration](/labs/network-vlans-secure-switch/)**
  — VLAN segmentation (management, native, parking lot), 802.1Q trunking with DTP disabled, port security (sticky MAC, violation modes, aging), DHCP snooping with Option 82 troubleshooting, and PortFast + BPDU guard on access ports.
- **[Configuring Site-to-Site IPsec VPNs](/labs/network-site-to-site-vpn/)**
  — Full IPsec VPN configuration between two Cisco routers across an untrusted transit network. Covers interesting traffic ACLs, ISAKMP Phase 1 (AES-256, DH Group 2, pre-shared keys), Phase 2 (transform set, crypto map), interface binding, and tunnel verification.

### Protocols & Packet Analysis Fundamentals
- **[Examining TCP/IP & OSI Models In Action](/labs/tcp-ip-osi-models-in-action/)**
- **[Using Wireshark to examine Network Traffic](/labs/network-wireshark/)**
- **[DNS In Detail](/labs/thm-dns-in-detail/)** *(TryHackMe)*
  — DNS hierarchy (TLD, SLD, subdomains), record types (A, AAAA, CNAME, MX, TXT), full lookup flow from client to authoritative server, TTL caching, DNSSEC, and practical `nslookup` queries.

---

## 🖥️ Operating Systems & Internals
Windows and Linux administration and security-relevant internals.

### Windows Internals
- **[Exploring Windows Internals: A Guide for Security Engineering ↗](https://m0ng00s3-blog.hashnode.dev/exploring-windows-internals-a-guide-for-security-engineering)** *(Hashnode)*
  — Deep-dive guide bridging low-level C/C++ programming and reverse engineering with Windows internals for security engineering.
- **[TryHackMe: Windows Fundamentals 2](/labs/thm-windows-fundamentals-2/)**
  — MSConfig, UAC, Computer Management, System Information, Resource Monitor, command-line tools, and the Windows Registry. Covers the security relevance of each — scheduled task persistence, registry Run keys, WMI abuse, and UAC bypass surface.

### Linux Internals
- **[Inside an ELF File: How Linux Executables Are Built and How to Read Them ↗](https://m0ng00s3-blog.hashnode.dev/inside-an-elf-file-how-linux-executables-are-built-and-how-to-read-them)** *(Hashnode)*
  — Walkthrough of the ELF binary format: how the Linux kernel loads executables into memory, sections vs. segments, permissions, and how to inspect ELF binaries.

### OS Fundamentals
- **[Finding out what Operating Systems are and do ↗](https://m0ng00s3-blog.hashnode.dev/finding-out-what-operating-systems-are-and-do)** *(Hashnode)*
  — Foundational overview of how operating systems work and why OS internals matter for malware analysis.

---

## ⚙️ Low-Level & Reverse Engineering
Binary analysis, crackme challenges, and low-level exploitation work.

- **[Solving a Simple Crackme — C Keygen & objdump Analysis ↗](https://m0ng00s3-blog.hashnode.dev/solving-a-simple-crackme)**
  — Reverse engineer `101-crackme` using `objdump` to understand the password validation logic, then write a C program to generate valid passwords. Covers x86-64 assembly analysis, control flow, and keygen development.
- **[Inside an ELF File: How Linux Executables Are Built and How to Read Them ↗](https://m0ng00s3-blog.hashnode.dev/inside-an-elf-file-how-linux-executables-are-built-and-how-to-read-them)** *(Hashnode)*
  — Walkthrough of the ELF binary format: how the Linux kernel loads executables into memory, sections vs. segments, permissions, and how to inspect ELF binaries.

---

> Each lab includes the problem statement, exploitation or analysis path, tools used, security impact, and defensive lessons learned.
