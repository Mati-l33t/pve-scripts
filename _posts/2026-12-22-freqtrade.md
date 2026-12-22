---
layout: post
title: "Freqtrade"
date: 2026-12-22 00:00:00 +0000
categories: ["Finance & Budgeting"]
tags: [freqtrade, lxc, finance-budgeting, updateable, dev]
description: "Freqtrade is a crypto trading bot written in Python that runs your own strategies against all major exchanges. It supports dry-run paper trading, backtesting, hyperparameter optimisation and machine-learning based strategies. FreqUI, its web interface, shows open trades, profit and charts and lets you control the bot."
icon: "https://cdn.jsdelivr.net/gh/freqtrade/freqtrade@develop/docs/images/logo.png"
#image:
#  path: /assets/img/freqtrade.png
#  alt: Freqtrade
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/freqtrade.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 2048 MB</span>
  <span class="res-pill res-disk">Disk: 4 GB</span>
  <span class="res-pill res-os">OS: Debian 13</span>
</div>

## Default Credentials

<div class="styled-table">
  <table>
    <thead><tr><th>Username</th><th>Password</th></tr></thead>
    <tbody><tr><td><code>freqtrader</code></td><td><code>None</code></td></tr></tbody>
  </table>
</div>

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Log in to FreqUI with the api_server username and password from /opt/freqtrade_data/config.json.</div>
</div>

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>The bot starts in dry-run mode with SampleStrategy on Binance. Exchange API keys go into the exchange section of config.json; set dry_run to false only after testing your own strategy.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 8080</span></div>

## Links

- [Official Website](https://www.freqtrade.io/)
- [Documentation](https://www.freqtrade.io/en/stable/)

---