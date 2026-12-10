---
layout: post
title: "Chibisafe"
date: 2026-11-15 00:00:00 +0000
categories: ["Files & Downloads"]
tags: [chibisafe, lxc, files-downloads, updateable, dev]
description: "Chibisafe is a self-hosted file library and sharing service with resumable drag-and-drop uploads, folders, tags and a media gallery. It supports user accounts with roles and storage quotas, public or invite-only mode, passkeys and two-factor sign-in, share links for files and folders, S3 storage and uploads from ShareX or its API."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/chibisafe.webp"
#image:
#  path: /assets/img/chibisafe.png
#  alt: Chibisafe
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/chibisafe.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 2048 MB</span>
  <span class="res-pill res-disk">Disk: 8 GB</span>
  <span class="res-pill res-os">OS: Debian 13</span>
</div>

## Default Credentials

<div class="styled-table">
  <table>
    <thead><tr><th>Username</th><th>Password</th></tr></thead>
    <tbody><tr><td><code>admin</code></td><td><code>None</code></td></tr></tbody>
  </table>
</div>

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Log in as admin with the INSTANCE_ADMIN_PASSWORD from /opt/chibisafe_data/.env inside the container.</div>
</div>

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Chibisafe only works over HTTPS, so the container serves a self-signed certificate. Behind your own reverse proxy, point it at port 24424 and set PUBLIC_ORIGIN and TRUSTED_ORIGINS in the .env file to its address.</div>
</div>

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>Containers still on Chibisafe 6 are not updated: version 7 takes their data only through upstream's migration.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 443</span></div>

## Links

- [Official Website](https://chibisafe.app/)
- [Documentation](https://chibisafe.app/docs)

---