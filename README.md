# CyberianPacketRoot — Lab 01: Enterprise Segmentation & SIEM Telemetry

## Executive Summary
Simulated enterprise network for **CyberianPacketRoot** separating Corporate, SOC, Security Testing, Target, and remote branch/web infrastructure behind a central firewall and Splunk SIEM.

## Architecture & Subnet Plan
| Zone | Subnet / Link | Key Hosts | Role |
| :--- | :--- | :--- | :--- |
| WAN / Uplink | Lab LAN / NAT | `Netgate-Firewall` | Upstream gateway & segmentation boundary |
| Edge / DMZ | IdeaPad / Mesh Link | Ubuntu VM (OWASP Juice Shop) | Simulated external/branch web application |
| Corp (`CPR-CORP`) | `10.20.10.0/24` | `WinServer-2025-Lab`, `windows enterprise` | Domain, DNS/DHCP, corporate endpoint |
| SOC (`CPR-SOC`) | `10.20.20.0/24` | `Splunk-Ubuntu-2604` | Central SIEM & log analysis |
| Security (`CPR-SEC`) | `10.20.30.0/24` | `kali-linux-2026.2-virtualbox-amd64` | Vulnerability assessment & testing |
| Target (`CPR-TGT`) | `10.20.40.0/24` | `metasploitable7`, `Metasploitable3-ub1404` | Controlled vulnerable internal targets |

## Key Findings & Artifacts
- **Topology Diagram:** `diagrams/`
- **Firewall Rule Rationale:** `configs/firewall-rules.md`
- **Sanitized Splunk Queries:** `logs-and-queries/splunk-queries.md`
- **Remediation & Lessons Learned:** `remediation/hardening-notes.md`
