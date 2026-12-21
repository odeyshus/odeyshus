# Systems administration and network engineering

I'm learning to build and run office networks and servers, one project at a time. Together, these projects make up one small company network.

**[See it as a clickable network diagram](https://odeyshus.github.io)**

```mermaid
flowchart TD
    I((Internet)) --- F1[Head office firewall]
    I --- F2[Branch firewall]
    F1 <-. branch-vpn .-> F2
    F1 --- N[office-network-lab]
    F2 --- P[Branch staff PCs]
    N --- L[linux-server-baseline]
    N --- M[monitoring-stack]
    N --- B[backup-and-restore]
    N --- T[memo-bot]
```

| Project | What it shows | Status |
| --- | --- | --- |
| linux-server-baseline | Setting up and locking down a Linux server with a script | Planned, up next |
| office-network-lab | VLANs, routing and firewall rules across two offices | Planned |
| branch-vpn | A secure WireGuard link between two sites | Planned |
| monitoring-stack | Prometheus and Grafana, with alerts when a server goes down | Planned |
| backup-and-restore | Automatic backups, proven with a timed restore | Planned |
| memo-bot | A Telegram bot for drafting and signing office memos, built with AI assistance | Built, not live yet |

Each project will say what broke and how I fixed it, not just what worked.

**Earlier data work:** [SQL database project](https://github.com/odeyshus/sql-first-setup) and [BrightCart profitability analysis](https://github.com/odeyshus/brightcart-profitability-roas-portfolio)
