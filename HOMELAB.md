# HOMELAB.md — markitdown

> Where this project sits in the vdw-dk homelab stack and on this machine.
> Keys are fixed — `scripts/index-projects.sh` parses them.

Classification: Machine-local
Deployed:        none
DNS:             none
Purpose:         [![PyPI](https://img.shields.io/pypi/v/markitdown.svg)](https://pypi.org/project/markitdown/)
Related repos:   none
MCP servers:     none

---

## Layering model

| Classification | Meaning |
|---|---|
| `Layer 0 — External CI` | GitHub Actions runners, CI/CD infrastructure |
| `Layer 1 — Base infrastructure` | k3s, MetalLB, ingress-nginx, cert-manager, Cloudflare DNS |
| `Layer 2 — Platform services` | Gitea, Woodpecker CI, MCP servers |
| `Layer 3 — Managed data` | Postgres, DynamoDB Local |
| `Layer 4 — App stacks` | Deployed apps (Java/JS) running on zoomie |
| `Machine-local` | Runs on this machine only — setup scripts, dotfiles, KB, dev tools |
| `External` | Hosted/served outside the homelab (SaaS, external servers) |

## Notes

_Optional prose on how this project relates to the homelab — flows, data
dependencies, and the repos it talks to. See `Related repos:` above._