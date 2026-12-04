---
layout: post
title: "Frappe HRMS"
date: 2026-12-04 00:00:00 +0000
categories: ["Business & ERP"]
tags: [frappe-hrms, lxc, business-erp, updateable, dev]
description: "Frappe HRMS is an open source HR and payroll system built on the Frappe framework. It covers employee management, onboarding, leave, attendance, recruitment, payroll, taxation and expense claims, with a mobile app."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/frappe.webp"
#image:
#  path: /assets/img/frappe-hrms.png
#  alt: Frappe HRMS
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/frappe-hrms.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 4 cores</span>
  <span class="res-pill res-ram">RAM: 8192 MB</span>
  <span class="res-pill res-disk">Disk: 20 GB</span>
  <span class="res-pill res-os">OS: Debian 13</span>
</div>

## Default Credentials

<div class="styled-table">
  <table>
    <thead><tr><th>Username</th><th>Password</th></tr></thead>
    <tbody><tr><td><code>Administrator</code></td><td><code>None</code></td></tr></tbody>
  </table>
</div>

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>The site name defaults to site1.local; set var_hrms_site (e.g. the public hostname) before running the script to change it. The site answers on any host, so the container IP works too.</div>
</div>

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>The admin password is in /opt/frappe-bench/.env inside the container.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 80</span></div>

## Links

- [Official Website](https://frappe.io/hr)
- [Documentation](https://docs.frappe.io/hr/introduction)

---