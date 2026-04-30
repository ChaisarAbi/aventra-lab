# 🏠 Aventra Home Lab

A low-power, production-style home lab running 24/7 on a ThinkPad T440p using Ubuntu Server 24.04 LTS.  
Built to simulate real-world DevOps practices with a focus on monitoring, security, and remote infrastructure management.

---

## ⚙️ Tech Stack

- **Monitoring**: Prometheus + Grafana  
  Centralized observability for HomeLab and external VPS

- **Containerization**: Docker + Portainer  
  Lightweight container orchestration and management

- **Networking & Access**:  
  - Tailscale (private secure network)  
  - Cloudflare Tunnel (public exposure without open ports)

- **Operating System**: Ubuntu Server 24.04 LTS

---

## 🚀 Services

| Service    | URL                          | Port |
|------------|------------------------------|------|
| Grafana    | lab-grafana.aventra.my.id    | 3000 |
| Portainer  | lab-portainer.aventra.my.id  | 9000 |
| Prometheus | lab-prometheus.aventra.my.id | 9090 |

---

## 🏗️ Architecture Overview

```
Internet
   │
   ▼
Cloudflare Tunnel
   │
   ▼
ThinkPad T440p (Home Lab)
├── Grafana (central dashboard)
├── Prometheus (metrics collection)
├── Node Exporter (system metrics)
└── cAdvisor (container metrics)

Orange VPS
   │
   ▼
Tailscale (private network)
   │
   ▼
Prometheus (scraped by HomeLab)
```

---

## 🔍 Key Features

- Centralized monitoring across multiple environments (HomeLab + VPS)
- Secure private networking using Tailscale
- Public access without exposing ports (Cloudflare Tunnel)
- Lightweight always-on infrastructure (~15W power usage)
- Fully containerized services for easy scaling and portability

---

## 📌 Roadmap

- [ ] Infrastructure as Code (Terraform + Ansible)
- [ ] CI/CD pipeline integration
- [ ] Alerting system (Grafana Alerts / Alertmanager)
- [ ] Log aggregation (Loki / ELK Stack)
- [ ] Security hardening & audit logging

---

## 👤 Author

**Chaisar Abi Prasetyo**  
Web Portfolio : portfolio.aventra.my.id
