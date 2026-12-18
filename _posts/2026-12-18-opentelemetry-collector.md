---
layout: post
title: "OpenTelemetry Collector"
date: 2026-12-18 00:00:00 +0000
categories: ["Monitoring & Analytics"]
tags: [opentelemetry-collector, addon, monitoring-analytics, updateable, dev]
description: "The OpenTelemetry Collector receives, processes and exports traces, metrics and logs in a vendor-neutral way. This addon installs the contrib distribution into an existing Debian, Ubuntu or Alpine LXC, receives OTLP on ports 4317 and 4318, collects host metrics and forwards everything to an OTLP endpoint of your choice."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/opentelemetry.webp"
#image:
#  path: /assets/img/opentelemetry-collector.png
#  alt: OpenTelemetry Collector
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/tools/addon/opentelemetry-collector.sh)"
```

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Without an OTLP endpoint the data only goes to the collector log. Add exporters or receivers like filelog in <code>/etc/otelcol-contrib/config.yaml</code>, then restart the service.</div>
</div>

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>Ports 4317 (gRPC) and 4318 (HTTP) accept data without authentication, keep them inside your network.</div>
</div>

## Links

- [Official Website](https://opentelemetry.io/docs/collector/)
- [Documentation](https://opentelemetry.io/docs/collector/)

---