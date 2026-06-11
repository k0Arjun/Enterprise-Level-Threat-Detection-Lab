# Enterprise-Level-Threat-Detection-Lab
A hands-on SOC lab simulating enterprise threat detection and response workflows. This showcases SIEM integration, custom detection rules, incident response playbooks, and threat hunting mapped to MITRE ATT&amp;CK. Includes architecture diagrams, dashboards, and daily reports to demonstrate security operations from log ingestion to actionable response.


🏗️ Infrastructure Setup

    Windows Server: Active Directory, DNS, DHCP

    Linux Server: Web app + database

    pfSense Firewall: Perimeter security, VPN, IDS/IPS

    Endpoints: Windows & Linux clients

    Cloud Integration: AWS CloudTrail / Azure Security Center

📂 See infrastructure/ for setup guides and configs.
📥 Log Collection & SIEM Integration

    Wazuh Manager deployed as SIEM

    Logs forwarded from:

        pfSense (firewall, VPN, IDS/IPS)

        Windows Event Logs (authentication, PowerShell, Sysmon)

        Linux syslogs (SSH, sudo, Apache/Nginx)

        Cloud logs (AWS/Azure)

📂 See detection_rules/ for custom rules.
🎭 Threat Simulation

    Tools: Atomic Red Team, Caldera

    Simulated techniques:

        Phishing (malicious email logs)

        Brute-force login attempts

        Lateral movement in AD

        Data exfiltration via HTTP

📂 See threat_hunting/ for mapped hunts.
🛡️ Detection Engineering

Custom Wazuh rules/decoders for:

    Multiple failed logins

    Suspicious PowerShell commands

    Unauthorized firewall rule changes

    VPN misuse

📂 See detection_rules/ for YAML/JSON rules.
🚨 Incident Response Playbooks

Step-by-step responses for:

    Malware infection

    Insider threat

    Ransomware activity

    Privilege escalation

📂 See playbooks/ for detailed markdown docs.
🔍 Threat Hunting

Proactive hunts mapped to MITRE ATT&CK:

    Persistence mechanisms (registry changes, scheduled tasks)

    Anomalous outbound traffic

    Privilege escalation attempts

📂 See threat_hunting/ for reports.
📊 Dashboards & Reporting

    Dashboards: Authentication trends, firewall traffic, malware timeline

    Reports: Daily SOC reports, compliance mapping (PCI DSS, HIPAA, GDPR)

📂 See dashboards/ and reports/.
🖼️ Architecture Diagram

[Looks like the result wasn't safe to show. Let's switch things up and try something else!]
