---
layout: post
title: "Kali Linux"
date: 2026-12-18 00:00:00 +0000
categories: [Operating Systems]
tags: [kalilinux, lxc, operating-systems, updateable]
description: "Kali Linux is a Debian-based distribution for penetration testing, security research and digital forensics, maintained by OffSec. This creates a Kali rolling container with the Kali top 10 tools, such as nmap, Metasploit, Burp Suite, sqlmap and hydra."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/kali-linux.webp"
#image:
#  path: /assets/img/kalilinux.png
#  alt: Kali Linux
---

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/kalilinux.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 2048 MB</span>
  <span class="res-pill res-disk">Disk: 16 GB</span>
  <span class="res-pill res-os">OS: Kali current</span>
</div>

## Default Credentials

<div class="styled-table">
  <table>
    <thead><tr><th>Username</th><th>Password</th></tr></thead>
    <tbody><tr><td><code>root</code></td><td><code>None</code></td></tr></tbody>
  </table>
</div>

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Only the Kali top 10 tools are preinstalled. Add more with apt, e.g. apt install kali-linux-headless.</div>
</div>

## Links

- [Official Website](https://www.kali.org/)
- [Documentation](https://www.kali.org/docs/)

---