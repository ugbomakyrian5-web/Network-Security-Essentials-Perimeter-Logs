# 🔍 SOC Lab: Network Security Essentials - Perimeter Logs Analysis

[![Platform](https://img.shields.io/badge/Platform-TryHackMe-black?style=flat&logo=tryhackme)](https://tryhackme.com)
[![Path](https://img.shields.io/badge/Path-SOC%20Level%201-blue?style=flat)](https://tryhackme.com/path/outline/soclevel1)
[![Topic](https://img.shields.io/badge/Topic-Perimeter%20Security%20%26%20Log%20Analysis-007ACC?style=flat)](https://tryhackme.com/room/networksecurityessentials)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=flat)](https://tryhackme.com/room/networksecurityessentials)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=flat)]()

**Perimeter log analysis lab** Performed a full perimeter log analysis on a simulated breach at Initech Corp.
Reviewed one month of Firewall, WAF, VPN, and IDS logs to detect, correlate, and reconstruct an advanced attack chain from initial reconnaissance all the way to data exfiltration.

**Observed attack chain:**  
Reconnaissance → VPN Brute-force → Authenticated access → SMB lateral movement → C2 beaconing → Data exfiltration

Reconstructed the complete intrusion path:  
**External recon → VPN brute-force → Authenticated access → SMB lateral movement → C2 beaconing → Data exfiltration.**

## 📌 Investigation Summary
**Scenario**: Initech Corp detected suspicious perimeter activity. Tasked with determining if a breach occurred and mapping the attacker’s actions.

**Key Findings**:
- External reconnaissance and port scanning detected
- Successful VPN brute-force leading to credential compromise
- Lateral movement inside the network via SMB
- Establishment of Command & Control (C2) communication
- Attempted data exfiltration from an internal host

This lab demonstrates my ability to hunt through raw logs, correlate events across multiple sources, and reconstruct attacker TTPs — core skills for Tier-1/2 SOC Analyst and Threat Hunting roles.

**Key Deliverables**:
- Identified port scanning and reconnaissance activity
- Detected VPN brute-force attacks and successful credential compromise
- Tracked lateral movement via SMB
- Discovered C2 beaconing and data exfiltration attempts
- Answered all 12 questions with annotated evidence

## 🎯 Objectives & Achievements
✅ Analyzed real Firewall, WAF, VPN, and IDS logs using terminal commands  
✅ Identified attacking IPs and mapped the full attack chain  
✅ Detected brute-force attempts and successful VPN compromise  
✅ Tracked lateral movement and C2 communication  
✅ Identified data exfiltration behavior  
✅ Delivered structured findings with MITRE ATT&CK mapping

## 🛠 Tools & Workflow
- Ubuntu VM with logs in `/Desktop/Perimeter_logs/`
- Terminal analysis (`grep`, `cut`, `sort`, `uniq`, `wc`)
- Pattern recognition and log pivoting

**Example commands used:**

grep "BLOCK" firewall.log | cut -d' ' -f5 | sort | uniq -c
grep "FAILED_AUTH" vpn_auth.log | wc -l

## 🔎 Detailed Analysis & Findings

### Firewall Log Analysis
- IP performing port scan: **203.0.113.10**
- External IP with most reconnaissance: **203.0.113.45**
- Internal host most targeted: **10.0.0.20**

### WAF Log Analysis
- Single source IP responsible for all blocked web attacks: **198.51.100.12**

### VPN Log Analysis
- Number of failed brute-force attempts: **90**
- Suspicious IP brute-forcing VPN: **45.137.22.13**
- Username heavily targeted (most frequent in failed attempts): **svc_backup**
- Internal IP assigned after successful VPN login: **10.8.0.23**

### Lateral Movement & IDS Analysis
- Port used for SMB lateral movement: **445**
- Host beaconing to C2: **10.0.0.60**
- IP associated with C2 server: **198.51.100.77**
- Host showing exfiltration attempts: **10.0.0.51**

## 🔎 Evidence – Lab Screenshots
**All 12 annotated screenshots** from the investigation:

### 1. Port Scan Detection in Firewall Logs
<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/5987d7d0-2725-4f21-af79-f1aea683901b" />

### 2. External IP Performing Most Reconnaissance
<img width="1366" height="735" alt="image" src="https://github.com/user-attachments/assets/825ba585-287c-4334-bb88-c90e2d799e15" />

### 3. Source IP Responsible for Blocked Web Attacks (WAF)
<img width="1366" height="727" alt="image" src="https://github.com/user-attachments/assets/824a5024-b8de-4bec-8b12-19de7f4e0f39" />

### 4. Brute-force Attempts in VPN Logs
<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/fb207283-0b13-4bf4-a65b-468c4e7e63a7" />

### 5. Suspicious IP Brute-forcing VPN Gateway
<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/2d7b8d8a-b750-4489-8dea-7392bc156697" />

### 6. Internal Host Targeted by Scans
<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/fa196a41-3044-4ff7-b8e1-8d5a5abcbd45" />

### 7. Username Targeted in VPN Logs
<img width="1366" height="724" alt="image" src="https://github.com/user-attachments/assets/b5e1975e-ce43-4c46-a376-02fd27b9a446" />

### 8. Internal IP Assigned After Successful VPN Login
<img width="1366" height="724" alt="image" src="https://github.com/user-attachments/assets/dc208a41-dc6b-4794-b275-670353ec2567" />

### 9. Port Used for Lateral SMB Attempts
<img width="1366" height="722" alt="image" src="https://github.com/user-attachments/assets/92c4da4b-79b3-4008-8bf8-15d89082e6af" />

### 10. Host Beaconing to C2 Server
<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/9db5978f-6e02-4ae8-932b-ac4ed6d8eabb" />

### 11. IP Associated with C2
<img width="1366" height="729" alt="image" src="https://github.com/user-attachments/assets/1ed18207-71af-4804-a2fc-d7e038585984" />

### 12. Host Showing Exfiltration Attempts
<img width="1366" height="731" alt="image" src="https://github.com/user-attachments/assets/bd267311-644a-4001-b49a-ef0ad9fdd59f" />


## 🧠 MITRE ATT&CK Mapping
Mapped observed activity to MITRE ATT&CK to align findings with industry-standard threat classification.

| Tactic                | Technique                    | ID      | Observed in Lab                     |
|-----------------------|------------------------------|---------|-------------------------------------|
| Reconnaissance        | Active Scanning              | T1595   | Port scanning from external IPs     |
| Credential Access     | Brute Force                  | T1110   | VPN brute-force attempts            |
| Lateral Movement      | Exploitation of Remote Services | T1210 | SMB lateral movement                |
| Command and Control   | Application Layer Protocol   | T1071   | C2 beaconing                        |
| Exfiltration          | Exfiltration Over C2 Channel | T1041   | Data exfiltration attempts          |

## 🛡 Defensive Recommendations
- Block known scanning IPs at the firewall level
- Implement account lockout and rate limiting on VPN services
- Alert on SMB (port 445) connections between non-administrative internal hosts
- Monitor for repetitive C2 beaconing patterns and large outbound transfers
- Combine perimeter logs with endpoint visibility for faster detection

## 📌 Key Takeaway
A single compromised VPN credential can enable full network compromise if lateral movement and outbound traffic are not properly monitored.

**Hands-on perimeter log analysis and attack chain reconstruction** — demonstrates practical readiness for SOC Analyst and entry-level Threat Hunting responsibilities.

Feel free to fork, star, or reach out with questions. Open to feedback!

**Completed:** April 2026

MIT License – see the [LICENSE](LICENSE) file for details.

