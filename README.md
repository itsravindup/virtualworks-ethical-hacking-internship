<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,100:2c5364&height=200&section=header&text=Ethical%20Hacking%20Internship&fontSize=40&fontColor=ffffff&desc=VirtualWorks%20%7C%20Kali%20%7C%20Nmap%20%7C%20Metasploit&descSize=16&descAlignY=70" alt="Ethical Hacking Internship banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Internship-VirtualWorks-0A66C2?style=for-the-badge" alt="Internship: VirtualWorks" />
  <img src="https://img.shields.io/badge/Field-Ethical%20Hacking-critical?style=for-the-badge" alt="Field: Ethical Hacking" />
  <img src="https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="OS: Kali Linux" />
  <img src="https://img.shields.io/badge/Tasks-1%2F6%20Approved-success?style=for-the-badge" alt="Tasks: 1/6 approved" />
  <img src="https://img.shields.io/badge/Lab-Isolated%20Only-informational?style=for-the-badge" alt="Lab: isolated only" />
</p>

---

# Ethical Hacking Internship: VirtualWorks

My work for the **Ethical Hacking Internship** at **VirtualWorks**. Each task has its own folder with a full write-up, commands, outputs and screenshots.

**Intern:** [Your Name]
**Program:** Ethical Hacking
**LinkedIn:** [your LinkedIn profile URL]

---

## Disclaimer

All testing in this repository was done **only** in my own isolated virtual lab (Kali Linux and Metasploitable 2 on a host-only network) or against `scanme.nmap.org`, which the Nmap project allows for practice. OSINT work covers only my own digital footprint or a fictional practice target. Nothing here should be used against systems without written permission.

---

## Progress

| # | Task | Status | Folder |
|---|------|--------|--------|
| 0 | Offer Letter Acceptance | Done | LinkedIn post |
| 1 | Cybersecurity Fundamentals | In progress | [task1](./task1-cybersecurity-fundamentals) |
| 2 | Virtual Lab Setup | Not started | [task2](./task2-virtual-lab-setup) |
| 3 | Networking & Reconnaissance | Not started | [task3](./task3-networking-recon) |
| 4 | Penetration Testing Simulation | Not started | [task4](./task4-pentest-simulation) |
| 5 | OSINT Investigation | Not started | [task5](./task5-osint-investigation) |

---

## Task Summaries

### Task 1: Cybersecurity Fundamentals
Types of hackers and what makes ethical hacking legal, the CIA Triad, malware, phishing and ransomware, a case study of the WannaCry attack (2017), and 5 safety tips for students.

### Task 2: Virtual Lab Setup
A safe, isolated Kali Linux lab in VirtualBox, with NAT vs host-only vs bridged networking explained and a "clean install" snapshot.

### Task 3: Networking & Reconnaissance
IP addresses, DNS, ports and protocols, passive reconnaissance (`nslookup`/`dig`, `whois`) and active reconnaissance (`nmap -sV`) against my own lab and `scanme.nmap.org`.

### Task 4: Penetration Testing Simulation
A small penetration test against Metasploitable 2 on a host-only network, ending in a report with scope, method, findings, severity ratings and fixes.

### Task 5: OSINT Investigation
An investigation of my own digital footprint using Google operators, Have I Been Pwned and EXIF metadata, with a risk level and fix for each finding. Personal details are blurred.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| VirtualBox | Virtualization |
| Kali Linux | Attacker machine |
| Metasploitable 2 | Deliberately vulnerable target |
| Nmap | Scanning and service detection |
| Metasploit | Exploitation inside the lab |
| netdiscover | Host discovery |
| dig / nslookup / whois | Passive reconnaissance |
| Have I Been Pwned | Breach checking |

---

## Repository Structure

```
ethical-hacking-internship/
├── README.md
├── .gitignore
├── assets/
├── task1-cybersecurity-fundamentals/
├── task2-virtual-lab-setup/
├── task3-networking-recon/
├── task4-pentest-simulation/
└── task5-osint-investigation/
```

Each task folder contains a `README.md` (the full report) and an `images/` folder for screenshots.

---

## Key Takeaways

- [Add 2-3 lines after you finish, e.g. what you learned about permission and scope, lab isolation, and reporting findings clearly.]

---

## Contact

- LinkedIn: [your profile URL]
- Email: [your email]

## Tools Used

**Lab and Virtualization**

<p>
  <img src="https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white" alt="VirtualBox" />
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Metasploitable%202-C0392B?style=for-the-badge&logo=linux&logoColor=white" alt="Metasploitable 2" />
</p>

**Scanning and Exploitation**

<p>
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="Nmap" />
  <img src="https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white" alt="Metasploit" />
  <img src="https://img.shields.io/badge/netdiscover-8E44AD?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="netdiscover" />
</p>

**Reconnaissance and OSINT**

<p>
  <img src="https://img.shields.io/badge/dig%20%2F%20nslookup-16A085?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="dig and nslookup" />
  <img src="https://img.shields.io/badge/whois-D35400?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="whois" />
  <img src="https://img.shields.io/badge/Google%20Dorking-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Dorking" />
  <img src="https://img.shields.io/badge/Have%20I%20Been%20Pwned-1B1B1B?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" alt="Have I Been Pwned" />
</p>

**Documentation and Workflow**

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
</p>
