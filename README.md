<div align="center">

![Jithin A M — Linux Infrastructure, Automation & Networking](./assets/hero.svg)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0b1820?style=for-the-badge&logo=githubpages&logoColor=78f5ce)](https://jthhn.github.io/Portfolio/)
[![Repositories](https://img.shields.io/badge/Repositories-0b1820?style=for-the-badge&logo=github&logoColor=56d4f5)](https://github.com/jthhn?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-Linux_Infra_%7C_DevOps_%7C_Net-0b1820?style=for-the-badge&logo=linux&logoColor=78f5ce)](#01--how-i-think-about-systems)

</div>

> *"I like building things that work beyond `localhost` — combining software engineering with Linux infrastructure, networking, and security."*

I'm **Jithin A M**, a **Computer Science graduate (2023)** and **Linux Developer Trainee** (since February 2026). I started my career in **Python and Django** backend development before transitioning toward **Linux infrastructure engineering, DevOps, and automation** — focusing on understanding how systems work internally, eliminating manual toil, and keeping production services reliable and secure.

---

### `01` — how I think about systems

![End-to-end systems architecture and traffic flow](./assets/system.svg)

| Engineering Domain | Core Stack & Approach |
| :--- | :--- |
| **Certificate Lifecycle & PKI** | Python, Ansible, HashiCorp Vault (AppRole), Certbot, `acme.sh`, DNS-01 & Systemd |
| **High-Availability Delivery** | Nginx reverse proxies, SSL/TLS termination, Keepalived VIPs & rate limiting |
| **L4 Networking & eBPF/XDP** | Meta Katran L4 LB, Linux network namespaces, IP-in-IP tunneling & DSR |
| **Virtualization & Storage** | Proxmox VE, KVM, QEMU, iPXE, Apache Guacamole, Ceph, ZFS, RAID & NFS |
| **Observability & Patching** | Prometheus, Grafana, Blackbox Exporter, PatchMon & custom SSL dashboards |
| **Mail & Restricted Networks** | Postfix, Dovecot, iRedMail, Roundcube, SOGo, Unbound DNS & Squid Proxy |
| **Software & Automation** | Python (primary), Bash, Django, React, TypeScript, Tailwind CSS & Docker |

---

### `02` — engineering labs & production work

![Infrastructure labs and production projects UI](./assets/projects.svg)

<details>
<summary><strong>Explore detailed project breakdowns (9 workstreams)</strong></summary>
<br/>

1. **Automated SSL/TLS Certificate Lifecycle Management** (`Python`, `Ansible`, `Vault`, `Certbot`, `acme.sh`, `OpenSSL`, `Systemd`)
   - Built and extended automation workflows using Vault AppRole authentication for secure credential retrieval.
   - Implemented expiry detection, chain validation, key-to-cert matching, wildcard/SAN validation, local/remote fingerprint comparison, deployment authorization checks, read-only inspection, and isolated fixture testing.
2. **SSL Certificate Monitoring Dashboard** (`Python`, `Tailwind CSS`, `HTML`, `Docker`, `Nginx`, `Bash`, `SSH`)
   - Centralized visibility into healthy, expiring, and expired certificates with inventory classification and freshness tracking.
   - Retains cached state during sync failures and refreshes via `systemd` without transferring private keys or credentials.
3. **Centralized High-Availability Reverse Proxy** (`Nginx`, `Keepalived`, `TLS`, `Docker`)
   - Centralized SSL/TLS termination, reusable upstream/security configs, VIP failover with Keepalived, containerized monitoring proxy deployment, and inter-subnet troubleshooting.
4. **Katran eBPF/XDP Layer 4 Load Balancer Lab** (`Katran`, `eBPF/XDP`, `NetNS`, `IP-in-IP`, `DSR`, `Nginx`)
   - Built Katran from source and benchmarked an isolated network-namespace topology with virtual interfaces, VIPs, IP-in-IP tunneling, and Direct Server Return.
   - Completed **40,000 concurrent HTTP requests with 0 failures** at **~16,700 req/s**; currently exploring health checks and backend failover recovery.
5. **Legacy Mail Server Modernization (`14.04 LTS` → `22.04 LTS`)** (`Postfix`, `Dovecot`, `iRedMail`, `Roundcube`, `SOGo`, `ClamAV`, `MySQL`)
   - Audited legacy mail infrastructure under restricted repository/proxy conditions, resolved dependency/service conflicts, migrated Roundcube & databases, and preserved backups and service availability.
6. **Infrastructure Monitoring Stack** (`Prometheus`, `Grafana`, `Blackbox Exporter`, `Nginx`)
   - Containerized endpoint availability and infrastructure health monitoring behind HTTPS reverse proxies.
7. **Patch Management Infrastructure** (`PatchMon`, `Docker Compose`, `PostgreSQL`, `Redis`, `Git`)
   - Deployed containerized patch visibility with PostgreSQL/Redis integration, health checks, database backup workflows, and environment-based configs.
8. **Restricted Network & Offline Proxy Infrastructure** (`Squid`, `HTTPS CONNECT`, `APT Proxy`)
   - Maintained systems without direct internet access via Squid forward proxies, internal package repos, certificate trust debugging, and offline deployment workflows.
9. **Linux Development Environment & Dotfiles** (`Neovim`, `LazyVim`, `Kitty`, `Yazi`, `Oh My Posh`, `Btop`, `GNU Stow`, `SSHFS`, `VS Code`)
   - Version-controlled terminal environment with SSH/SSHFS workflows for editing and managing remote infrastructure seamlessly.

</details>

---

### `03` — technical toolbox & proficiency

![Technical toolbox and proficiency matrix UI](./assets/stack.svg)

```text
PRIMARY STRENGTHS   Linux · Python · Troubleshooting · Reverse Proxies · SSL/TLS · Automation
WORKING KNOWLEDGE   Docker · Ansible · Vault · Proxmox · Networking · Bash · Git · Nginx · Monitoring
DEV BACKGROUND      Python Backend · Django · React · TypeScript · Tailwind CSS · REST APIs
DEEPENING NEXT      CCNA Networking · Kubernetes · Podman · CI/CD Pipelines · IaC · eBPF/XDP · SRE
```

<details>
<summary><strong>Full technical inventory & troubleshooting scope</strong></summary>
<br/>

- **Linux & SysAdmin:** Ubuntu/Debian administration, `systemd` services & timers, SSH hardening, users/permissions, storage/filesystems, OS upgrades, offline/restricted-internet package management.
- **Networking:** TCP/IP, IPv4 subnetting, DNS, DHCP, VLANs, NAT, routing/switching, L4/L7 load balancing, VIPs, network namespaces, `veth`, IP-in-IP, DSR, WireGuard, NetBird.
- **Virtualization & Containers:** Proxmox VE, KVM, QEMU, iPXE, Apache Guacamole, Ceph/ZFS/RAID/NFS, Docker, Docker Compose, container networking & healthchecks.
- **Web, Proxy & Security:** Nginx, Apache, Squid, Keepalived, HashiCorp Vault (AppRole), PKI/TLS, Certbot, `acme.sh`, Authentik SSO, YubiKey, FIDO2, OpenPGP.
- **Troubleshooting:** Linux service failures, DNS/TLS/SSH errors, HTTP `502`/`504` & proxy timeouts, inter-subnet routing/firewall issues, container networking, and legacy dependency conflicts.

</details>

---

### `04` — engineering principles & career direction

- **Automation-first & security-conscious** — read-only inspection before production changes, isolated environment testing, backups before critical operations, and zero plaintext secret sprawl.
- **Software + Systems mindset** — writing clean Python/Bash tooling, modular Ansible roles, and maintainable web dashboards alongside deep Linux & network troubleshooting.
- **Target paths** — Linux Infrastructure Engineering, DevOps, Platform Engineering, Site Reliability Engineering (SRE), Network & Infrastructure Security.

---

> *Note: Most of my production infrastructure work takes place in private environments. This GitHub profile showcases personal experiments, learning labs, and independent implementations rather than internal company systems.*

<div align="center">

<sub>Understand first. Automate second. Keep improving.</sub>

</div>
