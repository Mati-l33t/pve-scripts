---
layout: post
title: "Horilla HR"
date: 2026-12-02 00:00:00 +0000
categories: ["Business & ERP"]
tags: [horilla-hr, lxc, business-erp, updateable, dev]
description: "Horilla HR is an open source human resource management system. It covers employee records, attendance and leave, recruitment, payroll, performance, helpdesk tickets, and role-based dashboards with reports."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/horilla.webp"
#image:
#  path: /assets/img/horilla-hr.png
#  alt: Horilla HR
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/horilla-hr.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 4096 MB</span>
  <span class="res-pill res-disk">Disk: 12 GB</span>
  <span class="res-pill res-os">OS: Debian 13</span>
</div>

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>On first visit choose "Initialize Database" and enter DB_INIT_PASSWORD from /opt/horilla/.env to create the admin account.</div>
</div>

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>Served by gunicorn with DEBUG=False; put a reverse proxy with HTTPS in front before exposing it.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 8000</span></div>

## Links

- [Official Website](https://www.horilla.com/)
- [Documentation](https://docs.horilla.com/)

---