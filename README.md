# Systems administration and network engineering

I'm learning to build and run office networks and servers, one project at a time. Together, these projects make up one small company network.

**[See it as a clickable network diagram](https://odeyshus.github.io)**

<a href="https://odeyshus.github.io"><img src="https://odeyshus.github.io/network.svg" width="480" alt="Network diagram of my projects. Dashed boxes are planned, outlined ones are in progress, solid yellow ones are finished."></a>

Dashed boxes are planned, outlined ones are in progress, and solid yellow ones are finished and tested. The diagram updates itself.

## Systems administration

1. **Linux server baseline:** a script that sets up and locks down a fresh server
2. **DNS and DHCP server:** gives every machine an address and a name
3. **Central staff login:** one account per person across every server
4. **Monitoring and logs:** dashboards, and an alert when something breaks
5. **Backup and restore:** automatic backups, proven with a timed restore
6. **Rebuild everything with Ansible:** the whole setup written as code

## Networking and automation

- **Office network lab:** separate staff, guest and server networks
- **Branch office VPN:** an encrypted link between two offices
- **Office memo bot:** a Telegram bot for drafting and signing memos, built with AI assistance

## Small tools

Separate from the network above.

- **[Certificate expiry checker](https://github.com/odeyshus/cert-expiry-checker):** warns before a website's security certificate expires. Finished and tested, [version 1.0.0](https://github.com/odeyshus/cert-expiry-checker/releases/tag/v1.0.0). It runs every morning with Windows Task Scheduler.

Each project will say what broke and how I fixed it, not just what worked.

**Earlier data work:** [SQL database project](https://github.com/odeyshus/sql-first-setup) and [BrightCart profitability analysis](https://github.com/odeyshus/brightcart-profitability-roas-portfolio)
