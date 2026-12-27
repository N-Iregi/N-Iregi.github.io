---
title: Projects
layout: single
permalink: /projects/
author_profile: true
---

### 🔹 Threat Detector — IOC Intelligence CLI API
**Python · Docker · Docker Compose · HAProxy · ThreatFox API · pytest · Bash**

A lightweight, CLI-first threat intelligence wrapper around the Abuse.ch ThreatFox API that lets analysts query and submit Indicators of Compromise (IOCs) from the terminal, `curl`, or a browser with human-readable output instead of raw JSON.

- **Capabilities:** Lookup IOCs by ID, keyword (IP/domain), or hash (MD5/SHA1/SHA256); fetch recent IOCs (1–7 days); list malware families; and submit new IOCs via `/submit_ioc`.
- **Architecture & HA:** Two stateless Python backend instances (`web01`, `web02` on `:8080`) load-balanced round-robin behind HAProxy (`lb01` on `:80`), orchestrated with Docker and Docker Compose alongside `smoke_test.sh` and `pytest` development testing.
- **Input Validation & Security:** Regex-based boundary validation for IPs, domains, and hashes; `0–100` confidence enforcement; and API keys loaded via `.env` (with `.env.example` committed and secrets excluded via `.gitignore`).

🔗 [GitHub Repository](https://github.com/N-Iregi/threat_detector)

---

### 🔹 Malware Analysis Lab
**REMnux · FLARE VM · VirtualBox · Linux Mint**

A self-built malware analysis environment running REMnux and FLARE VM as isolated VirtualBox VMs. Used for static and dynamic analysis of malware samples — examining PE headers, strings, import tables, and behavioral indicators in a controlled network segment. This lab underpins the reverse engineering and malware analysis write-ups published on Hashnode.

📝 Write-ups and work in progress

---

### 🔹 Jikinge Africa — Cybersecurity Awareness Platform
**React 18 · Vite · Node.js · Express · SQLite · JWT · TOTP MFA · Vercel · Render**

A full-stack cybersecurity awareness and incident reporting platform built to address Africa’s cybersecurity skills gap, informed by Interpol’s 2025 Africa Cyberthreat Assessment.

Security controls are production-grade: real TOTP MFA (RFC 6238 via `speakeasy`), JWT authentication, bcrypt password hashing, role-based access control (student/admin/IRT roles), and a full audit log. The platform includes structured learning modules, interactive labs covering phishing, MFA, malware, and scam scenarios, scored quizzes, XP-based progress tracking, and an admin analytics dashboard.

🌐 [Live Demo](https://jikinge-africa.vercel.app/) · 🔗 [GitHub Repository](https://github.com/N-Iregi/jikinge-africa)

---

### 🔹 Linux Systems Programming & Reverse Engineering
**C · x86-64 NASM · Python C API · POSIX Threads · TCP Sockets · GDB · strace**

Five low-level Linux projects bridging systems programming and binary analysis:

- **ELF Reverse Engineering:** Compiled, stripped, and analyzed a C binary with `readelf`, `objdump`, `strace`, and `gdb` — inspecting headers, `.plt`/`.got` dynamic linking, syscalls, and `.data`/heap/stack memory layout.
- **Raw-Syscall x86-64 Assembly:** Built a standalone sensor validation CLI (`sensor_stats.asm`) using direct Linux syscalls (`open`, `read`, `write`, `close`, `exit`) with zero `libc` dependency.
- **Python C Extension:** Implemented a `-O2`-compiled `sensor_processor` module via the Python C API running roughly 3–4× faster than pure Python across 1M readings.
- **Concurrent C Services:** Built a producer-consumer library reservation system (`pthread` mutexes, condition variables, circular buffer) and a multi-client TCP registration server with authentication, disk persistence, idle timeouts, and race-condition prevention.

🔗 [GitHub Repository](https://github.com/N-Iregi/linux_programming_summative)

---

### 🔹 Data Structures & Algorithms in C — Systems Utilities
**C · GCC (`-Werror -pedantic`) · AddressSanitizer · UBSan · Betty Style**

Five modular CLI tools built in strict ANSI/GNU89 C with zero memory leaks or undefined behavior under AddressSanitizer and UndefinedBehaviorSanitizer:

- **Embedded Event Logger:** Capped 25-event doubly linked list with safe oldest-node eviction and session export.
- **Command Registry & Audit Logger:** Binary search tree with Levenshtein edit-distance suggestions; logs all non-approved commands to `audit.log`.
- **Server Dependency Analyzer:** Directed graph (adjacency lists + live adjacency matrix) tracking service relationships.
- **Medical Supply Router:** Weighted graph using Dijkstra’s algorithm over an adjacency matrix.
- **Firmware Log Compressor:** Custom binary format (`HF` header + pre-order Huffman tree) for lossless compression and round-trip verification.

🔗 [GitHub Repository](https://github.com/N-Iregi/DSA_C_Summative_Project)

---

### 🔹 Low-Level Programming in C — Systems Components
**C · GDB · Linux · x86 Assembly**

A series of systems-level components built from scratch: custom string libraries, dynamic memory allocators, linked list structures, and bit manipulation utilities. Applied pointer arithmetic, recursion, and manual memory management to solve complex systems challenges — the same foundations that underpin OS internals, exploit development, and vulnerability research.

🔗 [GitHub Repository](https://github.com/N-Iregi/alu-low_level_programming)

---

### 🔹 System Engineering & DevOps — Linux Server Administration
**Linux · Bash · HAProxy · NGINX · UFW · iptables · SSH**

Hands-on Linux server administration: SSH access controls, firewall rules (UFW/iptables), user permission management, HAProxy load balancing, reverse proxy configuration, and DNS setup for live web deployments. Automated recurring administration tasks — log rotation, service monitoring, directory management — using Bash scripting.

🔗 [GitHub Repository](https://github.com/N-Iregi/alu-system_engineering-devops)

---

### 🔹 Linux File Backup & Recovery Manager
**Bash · tar · Coreutils**

An interactive Bash CLI for creating timestamped `.tar.gz` or directory backups, restoring archives, checking disk space with `df`, and deleting old backups with confirmation prompts. Every operation (success or failure) is recorded to `~/backups/activity.log` for a full audit trail.

🔗 [GitHub Repository](https://github.com/N-Iregi/Linux-File-Backup-and-Recovery-Manager)

---

### 🔹 Quick-Open Vote System
**Node.js · Express · SQLite · React**

A secure full-stack voting platform with session management, duplicate-prevention logic, multiple voting modes, and an admin dashboard for result management. Built with input sanitization and session handling to prevent common web vulnerabilities — an exercise in applying security-first thinking to application design from the ground up rather than retrofitting it later.

🔗 [GitHub Repository](https://github.com/MichaelAngelo-11/Quick-Open-Vote-system)

---

### 🔹 Enterprise MoMo SMS Processing App
**Python · SQLite · RESTful API · Basic Authentication**

An ETL pipeline that parses, cleans, and stores Mobile Money SMS transaction data in SQLite. Includes a Python REST API backend with Basic Authentication and a frontend analytics dashboard for transaction visualization and reporting.

🔗 [GitHub Repository](https://github.com/Masalale/group_3_project)

---

### 🔹 Regex Data Extraction Tool
**Python**

A modular CLI tool for extracting structured data — emails, URLs, phone numbers, and credit card patterns — from raw text using regex. Designed as a reusable component that could slot into larger data processing or OSINT pipelines.

🔗 [GitHub Repository](https://github.com/N-Iregi/alu_regex-data-extraction-N-Iregi)
