# Hi, I'm Thyra

**3rd-year Computer Science student (Karlstad University) · aiming for SOC / Detection Engineering, planning to start a Master's in Cybersecurity in autumn 2027**

- Built **14 KQL detections** in Microsoft Sentinel across two projects, mapped to MITRE ATT&CK
- Attack → detect → test: AD attacks (Kerberoasting, Pass-the-Hash, DCSync…) and payment-fraud attacks
- **Detection-as-code**: Terraform + GitHub Actions (OIDC), automated rule tests in CI
- IT internship at Krokedil: pentest, QA and security monitoring
- Värmland, Sweden · open to part-time **remote or hybrid** SOC roles now, full-time summer 2027
- [LinkedIn](https://linkedin.com/in/thyranystrom)

Most of what I build follows one thread: find vulnerabilities, fix them, verify the fix, and make sure the next attack gets detected.

## Featured projects

**[payment-detections](https://github.com/thyranystrom/payment-detections) — Detection engineering for a WooCommerce payment gateway**

Attacked the gateway with my own scripts (replay, card testing, signature tampering, race conditions), then built security telemetry shipped to Microsoft Sentinel, 7 KQL detections (threshold, NRT, anomaly, correlation) with ADS and runbooks, and automated rule tests in CI. Built during my internship at Krokedil.

**[ad-lab](https://github.com/thyranystrom/ad-lab) — Active Directory attack & detection lab**

Built a Windows AD domain from scratch, attacked it from Kali (BloodHound, Kerberoasting, password spraying, Pass-the-Hash, DCSync, NTLMv1 downgrade), then detected the credential-access and lateral-movement techniques — on the DC and in **Microsoft Sentinel** with KQL analytics rules, including alert-grouping tuning. The whole Sentinel stack is managed as **detection-as-code** with Terraform and a GitHub Actions pipeline (OIDC, no stored secrets). Full write-ups with MITRE ATT&CK mappings and remediation.

**[scanner](https://github.com/thyranystrom/scanner) — SAST tool for WooCommerce/WordPress**

A static analysis tool with AST-based taint analysis and a WordPress-aware rule set (OWASP Top 10). Includes inter-procedural taint tracking, confidence scoring, an auto-fix engine, and CI that fails the build if detection regresses. I also turned it on itself and documented the security bugs it found in its own code.

**[home-lab](https://github.com/thyranystrom/home-lab) — SOC home lab**

A blue-team lab on Wazuh SIEM: simulating attacks, detecting them, and writing incident reports mapped to MITRE ATT&CK — including a full SQL injection → RCE chain and its remediation.

## Currently working on
- TryHackMe SOC Level 1, then SOC Level 2
- Deepening my AD lab: one attack technique per week – attack → detect → harden → re-test
- Preparing for SC-200 (Microsoft Security Operations Analyst)

## Experience

IT internship at Krokedil (WooCommerce payments): QA testing, penetration testing, software engineering, and building security monitoring with Microsoft Sentinel.

## Tools & tech used across these projects

Python · C · PowerShell · Active Directory · Microsoft Sentinel · KQL · Azure · Terraform · GitHub Actions · Wazuh · BloodHound · Impacket · hashcat · Burp Suite · Docker · MITRE ATT&CK · OWASP · Linux · PHP
