# SOC Log Analysis & Network Reconnaissance Lab

## Overview
This project demonstrates a basic Security Operations Center (SOC) workflow by simulating SSH brute-force login attempts on a Linux system and analyzing authentication logs to detect suspicious activity.

## Lab Setup
- Attacker Machine: Kali Linux
- Target Machine: Ubuntu Linux
- Virtualization: VMware

## Tools Used
- Nmap
- OpenSSH
- Linux authentication logs (/var/log/auth.log)
- grep, wc

## Project Workflow
1. Performed network reconnaissance on the target system using Nmap.
2. Identified exposed services and open ports.
3. Simulated failed SSH login attempts from Kali Linux.
4. Analyzed authentication logs on Ubuntu to detect failed login activity.
5. Filtered and counted security-relevant events using Linux command-line tools.

## Evidence
- `nmap_scan.txt`: Nmap scan results of the target system.
- Authentication logs showing failed SSH login attempts.

## Key Learning
- Basics of SOC-style log analysis
- Understanding SSH authentication failures
- Using Linux tools to investigate security events
