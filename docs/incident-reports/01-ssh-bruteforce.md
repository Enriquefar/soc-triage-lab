# Incident Report – SSH Brute Force Attempt

**Dates:** 11/30/2026 - 12/01/2026 
**Analyst:** Enrique Fernandes Alves Rodrigues
**Source:** Splunk (index=linux_lab, sourcetype=linux_secure)

## Summary
Multiple failed SSH authentication attempts were detected against host 192.168.56.101,
originating from 192.168.56.102, consistent with a brute-force attack.

## Timeline
- 11/30/2026 11:56 PM – First failed login attempt from 192.168.56.102
- 12/01/2026 03:30 AM – 340 failed login attempts recorded within ~3h34min

## MITRE ATT&CK Mapping
- Technique: T1110 – Brute Force
- Tactic: Credential Access
- Kill Chain Phase: Delivery / Exploitation

## Severity
Medium (lab environment, single target, no lateral movement observed)

## True/False Positive
True Positive – confirmed brute-force activity against SSH service.

## Containment & Recommendation
- Deploy Fail2ban to automatically block repeated failed login attempts
- Enforce SSH key-based authentication and disable password login
- Restrict SSH access by source IP via firewall rule

## Evidence
SPL query used: 
`dex=linux_lab sourcetype=linux_secure "Failed password" | stats count by src_ip, user, action`

![SSH brute force detection in Splunk](../screenshots/01-ssh-bruteforce/ssh-bruteforce-events-splunk.png)
![SSH brute force detection in Splunk](../screenshots/01-ssh-bruteforce/ssh-bruteforce-statistics-splunk.png)

## Notes
The attack rate was slow (~1.6 attempts/minute), consistent with SSH connection
throttling rather than a high-speed brute-force tool running unrestricted.