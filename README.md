# 🏠 Aventra Home Lab

Personal home lab running on ThinkPad T440p with Ubuntu Server 24.04.

## Stack
- **Monitoring**: Prometheus + Grafana (Central — monitors HomeLab + OrangeVPS)
- **Containers**: Docker + Portainer
- **Access**: Tailscale (private) + Cloudflare Tunnel (public)
- **OS**: Ubuntu Server 24.04 LTS

## Services
| Service | URL | Port |
|---|---|---|
| Grafana Central | lab-grafana.aventra.my.id | 3000 |
| Portainer | lab-portainer.aventra.my.id | 9000 |
| Prometheus | lab-prometheus.aventra.my.id | 9090 |

## Architecture
Internet → Cloudflare Tunnel → ThinkPad T440p
├── Grafana (monitors all)
├── Prometheus (HomeLab metrics)
├── Node Exporter
└── cAdvisor
OrangeVPS → Tailscale → Prometheus (scraped by HomeLab Grafana)

## Author
Chaisar Abi Prasetyo — [@ChaisarAbi](https://github.com/ChaisarAbi)
