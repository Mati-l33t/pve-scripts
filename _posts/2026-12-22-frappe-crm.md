---
layout: post
title: "Frappe CRM"
date: 2026-12-22 00:00:00 +0000
categories: ["Business & ERP"]
tags: [frappe-crm, lxc, business-erp, updateable, dev]
description: "Frappe CRM is an open source sales CRM built on the Frappe framework. It tracks leads, deals, contacts and organizations through a kanban pipeline, with email, call logs, notes, tasks and WhatsApp/Twilio integrations."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/frappe-crm.webp"
#image:
#  path: /assets/img/frappe-crm.png
#  alt: Frappe CRM
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/frappe-crm.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 6144 MB</span>
  <span class="res-pill res-disk">Disk: 15 GB</span>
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
  <div>The CRM is at http://[IP]/crm. Log in as Administrator with ADMIN_PASSWORD from /opt/frappe-bench/.env inside the container.</div>
</div>

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>The site name defaults to site1.local; set var_crm_site (e.g. the public hostname) before running the script to change it. The site answers on any host, so the container IP works too.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 80</span></div>

## Links

- [Official Website](https://frappe.io/crm)
- [Documentation](https://docs.frappe.io/crm)

---