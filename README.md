# Cybersecurity_mini_project

Reconnaissance, service discovery and vulnerability research in a lab setting.

## Objectives

- Practise basic Linux commands
- Gather public domain information using WHOIS and DNS lookups
- Identify open ports, services and versions with Nmap
- Research related vulnerabilities and recommend fixes

## Lab Setup

| Item | Details |
|---|---|
| Attacker | Online Kali Linux simulator (CertInstructor Nmap lab) |
| Target | Simulated Metasploitable 2, `10.10.10.11` |
| Tools | Nmap, WHOIS and DNS lookup websites, NIST NVD |

## Exercises

| No. | Exercise | Work done |
|---|---|---|
| S1 | Basic commands | `pwd`, `whoami`, `ls`, `ip addr` |
| S2 | Passive reconnaissance | WHOIS, A, MX and NS records of `nmap.org` |
| S3 | Nmap scanning | `nmap`, `nmap -sV`, `nmap -p-` |
| S4 | Vulnerability analysis | Two CVEs researched in NVD |
| S5 | Challenge services | NFS (2049), MySQL (3306), VNC (5900) |
| S6 | Final evidence | Final version scan |

## Key Findings

The simulated target showed 23 open TCP ports.

| CVE | Affected software | CVSS | Fix |
|---|---|---|---|
| CVE-2011-2523 | vsftpd 2.3.4 (backdoored copies) | 9.8 Critical (v3.1) | Install a trusted, current version |
| CVE-2007-2447 | Samba 3.0.0 to 3.0.25rc3 | 6.0 Medium (v2.0) | Upgrade and review configuration |

The findings are based on version matching and research. No exploitation was performed.

## Recommendations

- Disable unused services such as Telnet
- Restrict database, file sharing and remote desktop ports with a firewall
- Use strong authentication and keep software updated

## Report

Explore [Cybersecurity_Project_Report.pdf](Cybersecurity_Project_Report.pdf) for full details and screenshots.

## Disclaimer

This project is for educational purposes only. Scan only systems you own or have permission to test.
