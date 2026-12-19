<h1 align="center">Moshe Mitchell</h1>

<p align="center"><b>Network and Security Engineer</b><br>Enterprise networking · Security hardening · Infrastructure automation</p>

<p align="center">
<a href="https://www.linkedin.com/in/moshe-mitchell-474893284/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
<a href="https://github.com/hbkmoshe/homelab-journey"><img src="https://img.shields.io/badge/Homelab-Case%20Study-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Homelab case study"></a>
</p>

## About

Five years of running and securing large multi-site enterprise networks. I build encrypted site-to-site connectivity, harden infrastructure, and automate the repetitive work. At home I run an enterprise-style lab where I test the same ideas end to end, with approval gates, backups and a rollback plan for every change.

## Skills I have built

| Area | What I do |
|---|---|
| Routing and VPN | Built and maintain DMVPN spoke tunnels (IPsec/GRE) and site-to-site IPsec for remote and mobile sites |
| Switching | Configure and upgrade Cisco Catalyst 3000 and 9000 Layer 3 switches and routers |
| Access control and voice | Cisco ISE network access control and Cisco Unified Call Manager VoIP |
| Security hardening | Baseline-driven hardening (CIS/STIG-style), vulnerability scanning, secret scanning |
| Change management | Lead a small team through planned network changes and site surveys |
| Mentoring | Trained 20 technicians on configuration and troubleshooting |

## Home lab

| Area | What I run |
|---|---|
| Segmentation | 7 VLANs behind a zone-based firewall with least-privilege policies, each verified by scripted test clients |
| Virtualization and backup | 3-node Proxmox cluster with nightly Proxmox Backup Server jobs and automated health checks |
| DNS | Redundant DNS with zone transfer, DNS-over-HTTPS and DNSSEC |
| Automation | Ansible roles and Python against the UniFi REST API, with backups before every change |
| Monitoring | HBK NetOps: a nightly agent scans each VLAN, redraws the topology and logs new devices and drift |
| Labs | OSPF and routing labs, plus a cyber range for hands-on security practice |
| AI-assisted operations | AI agents and a custom MCP server with read-only access, under guardrails I set: approval gates, least privilege, no secrets in prompts |

## Featured

**[homelab-journey](https://github.com/hbkmoshe/homelab-journey)**: a phased, documented before/after rebuild of my homelab into a segmented, hardened, monitored and backed-up environment, run like a project with approval gates, a risk register and measured results.

## Tech stack

<p>
<img src="https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible">
<img src="https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox">
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash">
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/UniFi-0559C9?style=for-the-badge&logo=ubiquiti&logoColor=white" alt="UniFi">
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark">
<img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" alt="Nmap">
<img src="https://img.shields.io/badge/Cisco%20ISE-1BA0D7?style=for-the-badge" alt="Cisco ISE">
<img src="https://img.shields.io/badge/DMVPN%20%2F%20IPsec-555555?style=for-the-badge" alt="DMVPN and IPsec">
</p>

## Certifications and education

<p>
<img src="https://img.shields.io/badge/Cisco-CCNA-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="CCNA">
<img src="https://img.shields.io/badge/CompTIA-Security%2B-C8202F?style=for-the-badge&logo=comptia&logoColor=white" alt="Security+">
<img src="https://img.shields.io/badge/CompTIA-CySA%2B-C8202F?style=for-the-badge&logo=comptia&logoColor=white" alt="CySA+">
<img src="https://img.shields.io/badge/B.S.-Information%20Technology-444444?style=for-the-badge" alt="B.S. IT">
</p>

## Notes

Real homelab configs live in a private repository. Everything public here is sanitized, and a secret scan runs before every push. I am happy to discuss the architecture and design.
