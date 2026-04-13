# 🔐 PCAP Analysis - DGA & C2 Detection

## 📌 Overview
This project presents a detailed analysis of a PCAP file to identify suspicious network activity, focusing on DNS traffic and potential malware behavior using Domain Generation Algorithm (DGA).

---

## 🎯 Objectives
- Analyze network traffic using Wireshark  
- Identify Indicators of Compromise (IOCs)  
- Detect DGA-based domain patterns  
- Investigate potential Command & Control (C2) communication  

---

## 🛠 Tools Used
- Wireshark  
- DNS Analysis  
- Network Forensics Techniques  

---

## 🔍 Key Findings

### 🚨 Suspicious Activity
- High volume of DNS queries from a single host  
- Random, non-human readable domain names  
- Repetitive request patterns  

### 🧠 DGA Detection
Example suspicious domain:va872g.g90e1h.b8.642b63u.j985a2.v33e.37.pa269cc.e8mfzdgrf7g0.groupprograms.in


### 🔁 Beaconing Behavior
- Repeated DNS queries at short intervals  
- Indicates possible malware trying to connect to C2 server  

---

## 🌐 Normal vs Malicious Domains

### Legitimate:
- runlove.us  
- comarksecurity.com  

### Suspicious:
- *.groupprograms.in  
- Random generated subdomains  

---

## 📊 Indicators of Compromise (IOCs)
- Suspicious domains  
- Abnormal DNS patterns  
- Automated traffic behavior  

---

## 🔐 Security Impact
- Potential malware infection  
- Risk of data exfiltration  
- Unauthorized remote control  

---

## 📌 Conclusion
The analysis confirms DGA-based malicious activity and possible Command & Control (C2) communication, indicating a compromised system.

---

## 📸 Key Analysis Screenshots

### 🔍 DNS Query Analysis
![DNS](screenshots/dns_analysis.png)

### 🌐 Endpoint Communication
![Endpoints](screenshots/endpoints.png)

### 🚨 DGA Suspicious Domain
![DGA](screenshots/dga_domains.png)

---

## 🚀 Author
**Atul Paswan** 
 SOC Analyst | Cybersecurity Enthusiast
