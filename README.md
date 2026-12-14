# Ethical Hacking Internship: VirtualWorks

My work for the **Ethical Hacking Internship** at [VirtualWorks](https://github.com/virtualworks-lab). Each task has its own folder with a full write-up, commands, outputs and screenshots.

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
| 0 | Offer Letter Acceptance | Done | (LinkedIn post) |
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
