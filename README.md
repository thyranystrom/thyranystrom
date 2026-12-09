# Hi, I'm Thyra

I'm a 3rd-year Computer Science student (Karlstad University), focused on cybersecurity. I like understanding how systems break and then making sure they don't — from the application layer down to the network. My goal is to work as a security engineer, and to start a master's in cybersecurity.

Most of what I build follows one thread: find vulnerabilities, fix them, verify the fix, and make sure the next attack gets detected.

## Featured projects

- **[payment-detections](https://github.com/thyranystrom/payment-detections) - Woocommerce security project**

WooCommerce payment gateway with security telemetry shipped to Microsoft Sentinel, 7 KQL detections (threshold, NRT, anomaly, correlation) with ADS and runbooks, and automated rule tests in CI. Built during my internship at Krokedil.

**[ad-lab](https://github.com/thyranystrom/ad-lab) — Active Directory attack & detection lab**

Built a Windows AD domain from scratch, attacked it from Kali (BloodHound, Kerberoasting, password spraying), then detected each attack — on the DC and in **Microsoft Sentinel** with KQL analytics rules, including alert-grouping tuning. The whole Sentinel stack is managed as **detection-as-code** with Terraform and a GitHub Actions pipeline (OIDC, no stored secrets). Full write-ups with MITRE ATT&CK mappings and remediation.

**[scanner](https://github.com/thyranystrom/scanner) — SAST tool for WooCommerce/WordPress**

A static analysis tool with AST-based taint analysis and a WordPress-aware rule set (OWASP Top 10). Includes inter-procedural taint tracking, confidence scoring, an auto-fix engine, and CI that fails the build if detection regresses. I also turned it on itself and documented the security bugs it found in its own code.

**[home-lab](https://github.com/thyranystrom/home-lab) — SOC home lab**

A blue-team lab on Wazuh SIEM: simulating attacks, detecting them, and writing incident reports mapped to MITRE ATT&CK — including a full SQL injection → RCE chain and its remediation.

## Currently working on
- A firewall in C (NFQUEUE) that blocks the attacks from my labs and feeds alerts to Wazuh and Sentinel — low-level packet parsing, fuzz-tested.
- Working through 20+ Active Directory attack techniques in my lab, and writing detections for each in Microsoft Sentinel (KQL) and Splunk (SPL).

## Experience

Hands-on experience through an IT internship covering QA testing, penetration testing and software engineering.

## Tools & tech used across these projects

Python · C · PowerShell · Active Directory · Microsoft Sentinel · KQL · Azure · Terraform · GitHub Actions · Wazuh · BloodHound · Impacket · hashcat · Burp Suite · Docker · MITRE ATT&CK · OWASP · Linux
