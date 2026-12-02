# Incident Report – Port Scan Detected

**Date:** 12/01/2026
**Analyst:** Enrique Fernandes Alves Rodrigues
**Source:** Splunk (index=linux_lab, sourcetype=ufw)

## Summary
Multiple blocked connection attempts to several destination ports on host 192.168.56.101
were detected, originating from 192.168.56.102, consistent with a network port scan.

## Timeline
- 12/01/2026 02:25 PM – First blocked connection attempt from 192.168.56.102
- 12/01/2026 03:27 PM – 23 blocked events recorded across multiple destination ports

## Evidence
SPL query used:
`index=linux_lab sourcetype=ufw "BLOCK" | stats count by DPT `

![Port scan detection in Splunk](../screenshots/02-Port-Scan/Port-Scan-events-splunk.png)
![Port scan detection in Splunk](../screenshots/02-Port-Scan/Port-Scan-statistics-splunk.png)

## MITRE ATT&CK Mapping
- Technique: T1046 – Network Service Scanning
- Tactic: Discovery
- Kill Chain Phase: Reconnaissance

## Severity
Low (reconnaissance activity only, no exploitation observed)

## True/False Positive
True Positive – confirmed port scanning activity.

## Containment & Recommendation
- Restrict unnecessary inbound ports via firewall rules (default deny already in place)
- Consider rate-limiting or fail2ban-style blocking for repeated scan attempts
- Monitor for follow-up exploitation attempts against discovered open ports