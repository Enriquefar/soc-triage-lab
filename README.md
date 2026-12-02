# SOC Alert Triage Lab

A hands-on SOC lab simulating attacks against a Linux host (Ubuntu) from an
attacker machine (Kali), with detection, alerting, and incident response
performed in Splunk.

## Architecture
- Attacker: Kali Linux (192.168.56.102)
- Target: Ubuntu Server (192.168.56.101) — SSH, Apache, UFW
- SIEM: Splunk Enterprise, receiving logs via Universal Forwarder

## Scenarios
| # | Scenario | ATT&CK Technique | Severity | Report |
|---|----------|-------------------|----------|--------|
| 1 | SSH Brute Force | T1110 | Medium | [Link](docs/incident-reports/01-ssh-bruteforce.md) |
| 2 | Port Scan | T1046 | Low | [Link](docs/incident-reports/02-port-scan.md) |

## Stack
- VirtualBox (Kali Linux, Ubuntu Server)
- Splunk Enterprise + Universal Forwarder
- Hydra, Nmap
- UFW (firewall logging)

## How to reproduce
1. Set up two VMs (Kali and Ubuntu) on a host-only network
2. Install Splunk Enterprise + Universal Forwarder
3. Configure monitors for auth.log, apache logs, and ufw.log
4. Run the attack scenarios described in each report

## Skills Demonstrated
- SIEM log ingestion and configuration (Splunk)
- SPL query writing for detection (brute force, port scanning)
- Alert creation and tuning
- Incident documentation mapped to MITRE ATT&CK and the Cyber Kill Chain
- Network troubleshooting in a multi-VM lab environment