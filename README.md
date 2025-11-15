# Brute Force Attacks – Security Testing Lab

This repository contains a security testing project demonstrating brute-force attacks against intentionally vulnerable web applications. The work was performed in an isolated lab environment using Kali Linux, OWASP BWA, Burp Suite, and Hydra.  
The goal is to showcase authentication weaknesses and highlight secure development practices.

---

## 🧪 Project Overview

This lab focuses on identifying weaknesses in web authentication mechanisms by performing:

- Burp Suite Intruder brute-force attack  
- Hydra brute-force attack  
- Analysis of authentication responses  
- Identification of weak login validation mechanisms  
- Mitigation strategies based on OWASP recommendations  

All testing was performed ethically and only against intentionally vulnerable systems.

---

## 🛠 Tools & Environment

- **Operating System: Kali Linux 2025.2  
- **Target Application: OWASP BWA (bWAPP)  
- **Network Mode: Host-only  
- **Tools Used:
  - Burp Suite Community Edition
  - Hydra v9.5
  - Firefox ESR
  - Linux command line utilities

---

## 📁 Repository Structure

bruteforce-attacks-security-lab/
│
├── docs/
│ └── Brute-force Attacks.pdf
│
├── artifacts/
│ ├── hydra/
│ │ └── hydra_output.txt
│ ├── burp/
│ │ └── burp_success_request.txt
│ └── screenshots/
│ ├── intruder_positions.png
│ ├── intruder_success.png
│ ├── hydra_success.png
│ ├── manual_login.png
│ └── environment_setup.png
│
└── README.md

---

## 🎯 Summary of Findings

- Weak login form allowed unlimited brute-force attempts  
- No rate-limiting, CAPTCHA, or account lockout  
- Response length differences exposed valid credentials  
- Hydra and Burp Suite successfully discovered working login credentials  
- Passwords stored in weak form (educational lab application)

---

## 🛡 Mitigation Strategies

- Implement rate-limiting & progressive delays  
- Enforce account lockout after repeated failures  
- Add CAPTCHA on login pages  
- Use MFA for sensitive accounts  
- Apply strong password policies  
- Monitor and alert on failed login patterns  
- Use uniform response messages to prevent enumeration  

---

## ⚠ Ethical Disclaimer

This project was conducted solely within a controlled lab environment.  
No external systems were targeted.  
Techniques shown here must never be used on unauthorized systems.

---

## 📄 Full Report

The complete PDF report is available inside the `/docs` directory:

👉 [Brute-force Attacks.pdf](docs/Brute-force Attacks.pdf)

---

## 👤 Author

Shashank
Ethical Hacking Intern  
(2025)

