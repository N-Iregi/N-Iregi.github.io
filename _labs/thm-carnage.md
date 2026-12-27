---
title: "TryHackMe: Carnage — Malware PCAP & Cobalt Strike C2 Analysis"
layout: single
permalink: /labs/thm-carnage/
author_profile: true
---

Full network forensics and incident response report for the **TryHackMe Carnage** room, analyzing `carnage.pcap` in Wireshark with VirusTotal threat intelligence.

- **Full Report:** [Download TryHackMe – Carnage (PDF)](/assets/reports/TryHackMe%20-%20Carnage.pdf)
- **Tools Used:** Wireshark, VirusTotal, Python (`http.server` over OpenVPN)
- **Key Findings:**
  - Initial malicious archive delivery (`documents.zip` / `chart-1530076591.xls`) from `attirenepal.com`
  - Secondary TLS payload downloads (`finejewels.com.au`, `thietbiagt.com`, `new.americold.com`)
  - Cobalt Strike C2 beaconing (`survmeter.live`, `securitybusinpuff.com`) with spoofed `Host: ocsp.verisign.com` headers and Base64-encoded HTTP POST check-ins
  - Post-infection public IP reconnaissance (`api.ipify.org`)
  - Outbound SMTP malspam campaign (1,439 packets, initial sender `farshin@mailfa.com`)
- **Includes:** Executive summary, timeline of events, Wireshark filter walkthrough, IOC table, containment actions, and SIEM/IDS detection logic.

<iframe src="/assets/reports/TryHackMe%20-%20Carnage.pdf" width="100%" height="800px" style="border: 1px solid #444;">
  This browser does not support embedded PDFs. <a href="/assets/reports/TryHackMe%20-%20Carnage.pdf">Download the PDF</a>.
</iframe>
