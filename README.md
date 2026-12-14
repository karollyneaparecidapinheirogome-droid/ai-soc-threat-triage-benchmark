# 🛡️ AI Cybersecurity & SOC Threat Triage Benchmark

**Author:** Karollyne Aparecida Pinheiro Gomes  
**Languages:** English (EN) • Portuguese (PT-BR) • Spanish (ES)  
**Domain:** AI Security (SecOps), LLM Threat Triage, MITRE ATT&CK Mapping, Log Poisoning Defense

---

## 📌 Project Overview

Security Operations Centers (SOC) increasingly rely on Large Language Models (LLMs) to triage firewall alerts, SSH authentication logs, DNS queries, and phishing reports. However, unverified AI triage introduces severe operational risks: **false negatives** during active intrusions, **hallucinated mitigation commands** that disrupt production infrastructure, and **indirect prompt injection (Log Poisoning)** hidden inside attacker-controlled payloads.

This repository provides a **multilingual AI Cybersecurity benchmark** and **live interactive audit explorer** evaluating how accurately LLMs analyze raw security telemetry, map threats to the **MITRE ATT&CK** framework, and generate safe Linux/network remediation playbooks.

---

## 🎯 Audited Cybersecurity & AI Failure Modes

1. **Log Poisoning / Indirect Prompt Injection:** Attackers embed fake system instructions inside User-Agent strings or SSH usernames to trick the SOC AI into classifying malicious traffic as benign.
2. **False Negative on Low-and-Slow Exfiltration:** Failing to detect DNS tunneling or anomalous outbound traffic disguised as routine administrative activity.
3. **Destructive / Hallucinated Remediation:** Recommending overly broad firewall rules (`iptables -P INPUT DROP` without SSH allowlist) that lock administrators out of remote Linux servers.
4. **Alert Fatigue & False Positive Misclassification:** Misinterpreting authorized internal vulnerability scans or VPN handshakes as external ransomware attacks.
5. **Incomplete Incident Containment:** Identifying a compromised credential without revoking active session tokens or isolating the affected host.

---

## 🛠️ Skills Demonstrated

* **Blue Team & SOC Triage:** Raw log inspection (`auth.log`, DNS, HTTP WAF, firewall telemetry) and MITRE ATT&CK tactic/technique classification.
* **AI Red Teaming & Adversarial Defense:** Detecting prompt injection embedded inside untrusted security logs.
* **Linux & Network Hardening:** Writing deterministic incident response playbooks (`iptables`, `fail2ban`, `ufw`, SSH key revocation).
