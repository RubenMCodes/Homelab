# Homelab
This project demonstrates how exposed network services can be discovered, attacked, monitored, and defended in a controlled lab environment.

Lab Architecture
- Kali Linux (Attacker)
- Ubuntu Server (Target)
- VirtualBox NAT Network (Isolated)
- FTP service (vsftpd)

Objectives
- Practice service enumeration
- Simulate brute-force attacks
- Observe authentication logging
- Implement network-layer defense
- Understand real-world security risks

Tools Used
- Nmap
- Hydra
- UFW Firewall
- vsftpd
- Linux system logs

Attack Phase
- Discovered FTP service using Nmap
- Performed credential brute-force attempts with Hydra
- Observed repeated authentication failures in real time

Defense Phase
- Enabled UFW firewall
- Blocked attacker IP from accessing FTP
- Confirmed attack traffic was dropped before reaching the service

Key Security Lessons
- Exposed services increase attack surface
- Plaintext protocols like FTP are high risk
- Network-layer defenses stop attacks before authentication
- Firewall rules are more effective than reactive monitoring alone

Future Improvements
- Automate blocking with Fail2Ban
- Replace FTP with SFTP/SSH
- Add IDS monitoring (Snort/Suricata)
