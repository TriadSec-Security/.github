# TriadSec: Virtualized Network Attack & Defense Simulation Lab

TriadSec is a beginner-friendly, fully virtualized cybersecurity simulation environment built using VirtualBox/KVM.  
Three participants collaborate to design, attack, monitor, and defend a controlled network scenario.

This project is ideal for:
- Cybersecurity students
- Penetration testing beginners
- Network security researchers
- Academic group projects

---

## 🚀 Project Overview  
TriadSec simulates a **3-machine network**:

1. **Attacker Machine**  
   - Kali Linux / Parrot OS  
   - Performs scanning, exploitation, packet crafting, brute forcing  
   - Generates attack traffic for IDS testing  

2. **Victim / Target Machine**  
   - Metasploitable2 / DVWA / Vulnerable Ubuntu Box  
   - Hosts intentionally weak services for research  
   - Used for vulnerability assessment and exploitation practice  

3. **Monitor / IDS Machine**  
   - Security Onion / Snort / Suricata / Zeek  
   - Analyzes packets  
   - Detects suspicious activity  
   - Generates alerts  
   - Provides dashboards and logs  

---

## 🧩 What This Lab Teaches
- Basic to intermediate penetration testing  
- Network packet analysis  
- Setting up Snort/Suricata rules  
- Understanding traffic flow  
- CVE exploitation  
- Log analysis and incident response  
- Team-based cyber-operations  

---

## 🛠️ Tech Stack
**Virtualization:**  
- VirtualBox   

**Operating Systems:**  
- Kali Linux  
- Ubuntu / Metasploitable2  
- Security Onion / Snort VM  

**Tools:**  
- Nmap, Nikto, Burp Suite  
- Wireshark, TCPdump  
- Snort, Suricata  

---

## 👥 Team Structure

| Role | Member | Responsibilities |
|------|--------|------------------|
| **Network Architect / Infrastructure Lead** | Person A | Network design, VM setup, routing, NAT/Bridged configs |
| **Attack Simulation Engineer** | Person B | Running attacks, exploits, scans, generating alerts |
| **Defense / Monitoring Engineer** | Person C | IDS setup, rule writing, dashboard monitoring, log analysis |

---

## 🗂️ Repository Structure

```
/triadsec-lab
│── /docs
│   ├── network-diagrams/
│   ├── setup-guides/
│   └── attack-reports/
│
│── /config
│   ├── snort-rules/
│   ├── suricata-rules/
│   └── network-configs/
│
│── /scripts
│   ├── attacker/
│   ├── monitor/
│   └── utilities/
│
│── README.md
│── CONTRIBUTING.md
└── SECURITY.md
```

---

## 🧪 How to Contribute (Team Workflow)

1. Create a branch:
```
git checkout -b feature/your-task
```

2. Commit changes:
```
git commit -m "Added initial Snort rules for port scan detection"
```

3. Push changes:
```
git push origin feature/your-task
```

4. Create Pull Request → Assign reviewer  
5. Get approval → Merge into `dev`  
6. Lead merges `dev` → `main`

---

## 🔒 Security Note
This project involves:
- Exploit code  
- Vulnerable machines  
- Traffic logs  

---

## 🏁 Credits
TriadSec — A Virtual Cyber Range Project by  
**Hirusha Ranaweera**
**Akalanka Serasinghe**
**Sandaru Gunawardhana**
