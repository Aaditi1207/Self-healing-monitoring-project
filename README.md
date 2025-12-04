# 🚨 Self-Healing Monitoring System

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Prometheus](https://img.shields.io/badge/Prometheus-2.50-orange.svg)](https://prometheus.io/)
[![Alertmanager](https://img.shields.io/badge/Alertmanager-0.25-red.svg)](https://prometheus.io/docs/alerting/latest/alertmanager/)
[![Nginx](https://img.shields.io/badge/Nginx-1.25-green.svg)](https://nginx.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🌟 Overview

This **Self-Healing Monitoring System** automates server health monitoring and remediation.  
Whenever critical services fail (like Nginx), the system detects it via Prometheus & Blackbox Exporter and automatically triggers an **Ansible-based remediation** via a Flask Webhook.

**Key Components:**
- **Prometheus** – Monitoring & metrics collection
- **Alertmanager** – Alerts aggregation
- **Blackbox Exporter** – HTTP/service probes
- **Flask Webhook** – Receives alerts & triggers Ansible playbooks
- **Ansible** – Automates recovery tasks (restart Nginx, reboot, log high CPU usage)

---

## 🏗 Architecture

```text
+-----------------+          +-------------------+
|                 |          |                   |
|  Prometheus     |          |  Blackbox Exporter|
|  (scrape metrics)| <------ |  (probe HTTP/other|
|                 |          |  services)        |
+--------+--------+          +-------------------+
         |
         v
+-----------------+
|                 |
| Alertmanager    |
| (alert rules)   |
+--------+--------+
         |
         v
+-----------------+
|                 |
| Flask Webhook   |
| (self-heal)     |
+--------+--------+
         |
         v
+-----------------+
|                 |
| Ansible Playbooks|
| (restart Nginx, |
| reboot, logging)|
+-----------------+

