# Intrusion Detection & Prevention System Lab

**Type:** Network Security · IDS/IPS · Attack Simulation  
**Tools:** Suricata · Wazuh · Wireshark · Metasploit · pfSense · Kali Linux  
**Attacks Simulated:** 5 real-world cyberattacks with full detection and prevention

---

## Overview

Designed and deployed a full virtual company network environment to simulate  
real-world cyberattacks and test intrusion detection and prevention systems.  
Custom Suricata rules were written for each attack type to detect and block threats in real time.

---

## Network Architecture

| Machine | Role |
|---|---|
| pfSense | Router / Firewall |
| Kali Linux | Attacker machine |
| Windows Server 2016/2019 | Domain Controller |
| Ubuntu Desktop | Vulnerable Linux machine |
| Windows 10 | Vulnerable Windows machine |
| Suricata | IDS/IPS engine |
| Wazuh | SIEM — Security Information & Event Management |
| Wireshark | Network traffic capture and analysis |

All machines ran inside a virtualised environment with a private internal network.  
Network connectivity verified using ping tests and Netdiscover.

---

## Attack 1 — DDoS / SYN Flood

**Tool:** hping3 from Kali Linux  
**Target:** Windows 10 victim machine

**What I did:**
- Launched a SYN flood attack generating high-volume traffic to overwhelm the target
- Captured the flood traffic in Wireshark — confirmed abnormal packet volume
- Suricata IDS triggered alert on SYN flood signature
- Suricata IPS rule blocked the attacker's IP automatically
- Wazuh SIEM logged the security event with full alert details

---

## Attack 2 — SSH Brute Force

**Tool:** Metasploit Framework (`ssh_login` module) from Kali Linux  
**Target:** Ubuntu vulnerable machine

**What I did:**
- Used Metasploit to run a dictionary-based SSH brute force attack
- Successfully logged in after password was found in wordlist
- Wazuh detected multiple failed SSH login attempts and triggered alert
- Wireshark confirmed high volume of SSH authentication packets
- Suricata IPS rule written to detect and block repeated SSH failures from same IP

---

## Attack 3 — ARP Spoofing

**Tool:** arpspoof / ettercap from Kali Linux  
**Target:** Internal network between victim and gateway

**What I did:**
- Launched ARP poisoning to intercept traffic between victim and gateway
- Captured intercepted packets using Wireshark — confirmed man-in-the-middle position
- Wrote custom Suricata rule to detect ARP reply anomalies
- IPS blocked the attack source after detection threshold was hit
- Wazuh logged ARP spoofing event with source and target details

---

## Attack 4 — Reverse Shell

**Tool:** Metasploit Framework (`msfvenom` payload) from Kali Linux  
**Target:** Windows 10 victim machine

**What I did:**
- Generated a reverse shell payload using msfvenom
- Delivered payload to victim and established remote shell connection
- Set up Netcat listener on attacker machine to receive the connection
- Suricata IDS detected outbound connection matching reverse shell signature
- Wazuh logged the suspicious process execution event
- IPS rule configured to block the callback connection

---

## Attack 5 — Network Enumeration

**Tool:** Nmap · smbclient · dnsrecon from Kali Linux  
**Target:** Entire virtual network

**What I did:**
- Performed full network scan using Nmap to discover live hosts and open ports
- Enumerated SMB shares using smbclient to list accessible network folders
- Performed DNS enumeration using dnsrecon to map internal domain structure
- Wazuh detected the scanning activity and raised security alerts
- Suricata IPS rule blocked the scanner's IP after threshold exceeded
- Verified detection by re-running scan and confirming it was blocked

---

## Detection & Prevention Summary

| Attack | IDS Detection | IPS Blocking | SIEM Alert |
|---|---|---|---|
| DDoS / SYN Flood | ✅ Suricata | ✅ Blocked | ✅ Wazuh |
| SSH Brute Force | ✅ Suricata | ✅ Blocked | ✅ Wazuh |
| ARP Spoofing | ✅ Suricata | ✅ Blocked | ✅ Wazuh |
| Reverse Shell | ✅ Suricata | ✅ Blocked | ✅ Wazuh |
| Enumeration | ✅ Suricata | ✅ Blocked | ✅ Wazuh |

---

## Skills Demonstrated

- Virtual network design and deployment
- Firewall configuration (pfSense)
- IDS/IPS rule writing (Suricata)
- SIEM monitoring and alert analysis (Wazuh)
- Attack simulation using Metasploit and Kali Linux tools
- Packet capture and traffic analysis (Wireshark)
- Incident detection and response

---

## Files in This Repository

- `ids_ips_project_report.docx` — Full project report 
- `README.md` — This file

---

*Built in a virtualised lab environment for cybersecurity training purposes.*  
*All attacks were conducted in an isolated private network — no real systems were targeted.*
