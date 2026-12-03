<p align="center">
  <a href="https://opscrew.dev">
<img width="1280" height="440" alt="opscrew-org-hero" src="https://github.com/user-attachments/assets/1e7224e5-6081-470e-8bce-05b00fe12afc" />
  </a>
</p>


# OpsCrew — Open-Source AI DevOps CLI & MCP Server

<p align="center">
  <a href="https://github.com/opscrew-hub/opscrew"><img src="https://img.shields.io/github/stars/opscrew-hub/opscrew?style=flat&logo=github&label=opscrew" alt="OpsCrew GitHub Repository"></a>
  <a href="https://www.npmjs.com/package/opscrew"><img src="https://img.shields.io/npm/v/opscrew?label=npm" alt="OpsCrew on npm"></a>
  <a href="https://github.com/opscrew-hub/opscrew/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="Apache-2.0 License"></a>
  <a href="https://docs.opscrew.dev/"><img src="https://img.shields.io/badge/docs-docs.opscrew.dev-2ea44f" alt="OpsCrew Documentation"></a>
  <a href="https://opscrew.dev/blog/"><img src="https://img.shields.io/badge/guides-opscrew.dev%2Fblog-informational" alt="OpsCrew Engineering Blog"></a>
</p>

**Deploy any Git repository (GitHub, GitLab, Gitea, or Forgejo) to a hardened, zero-downtime production environment on your own cloud or VPS—with plain OpenTofu/Terraform, Docker Compose, Caddy/nginx, and CI/CD workflows committed directly to your repository.**

No control-plane server to babysit. No vendor lock-in. Every infrastructure change is approved by its exact plan hash before anything is provisioned.


https://github.com/user-attachments/assets/bd6fda60-2d52-4cdc-8992-e0de5798e7b8

> [!TIP]
> **Prefer a visual workflow?** You can [**create a free account on opscrew.dev**](https://opscrew.dev/) and try the **OpsCrew Web Dashboard** right in your browser—connect a repo, preview priced cloud architectures, and run free security scans with no credit card required.

---

## Get Started in 30 Seconds

```bash
# 1. Free repository secret & Supabase/Firebase security scan (no AI key needed)
npx opscrew scan

# 2. Deploy any repo from your terminal (add --no-ai to run completely free)
npx opscrew init && npx opscrew analyze && npx opscrew interview

# 3. Install OpsCrew's MCP server across Claude Code, Codex, Cursor & VS Code
npx opscrew mcp install
```

Using **Claude Code** or **OpenAI Codex**? Install the native plugin (workflow skills + deterministic MCP tools):

```bash
# Claude Code
/plugin marketplace add opscrew-hub/opscrew
/plugin install opscrew@opscrew

# OpenAI Codex (CLI & ChatGPT Desktop)
codex plugin marketplace add opscrew-hub/opscrew
codex plugin add opscrew@opscrew
```

---

## What OpsCrew Automates (With Zero Lock-In)

| Area | What You Get Out of the Box |
| --- | --- |
| **10 Clouds + Any Target** | **Built-in VPS:** [Hetzner](https://docs.opscrew.dev/hetzner/), [DigitalOcean](https://docs.opscrew.dev/digitalocean/), [Contabo](https://docs.opscrew.dev/contabo/), [OVHcloud](https://docs.opscrew.dev/ovhcloud/), [Kamatera](https://docs.opscrew.dev/kamatera/), Linode, Vultr · **Official Plugins:** [AWS](https://docs.opscrew.dev/aws/), [GCP](https://docs.opscrew.dev/gcp/), [Azure](https://docs.opscrew.dev/azure/) · **Also supports:** [Own VPS](https://docs.opscrew.dev/own-server/), [Home Hosting](https://docs.opscrew.dev/home-hosting/), [Portainer](https://docs.opscrew.dev/portainer-target/), [Cloudflare](https://docs.opscrew.dev/cloudflare-hosting/), [GitHub Pages](https://docs.opscrew.dev/github-pages/), and [cPanel/Plesk/DirectAdmin/SFTP](https://docs.opscrew.dev/hosting-accounts/) |
| **Zero-Downtime Deploys** | [`kamal-proxy`](https://docs.opscrew.dev/zero-downtime/) behind Caddy, nginx, or OpenLiteSpeed with health-checked cutovers, one-off release migrations, and instant digest rollbacks (`npx opscrew rollback`) |
| **Automated SecOps & Hardening** | Free secret scanner (`npx opscrew scan`), SSH/firewall/`fail2ban` hardening (`npx opscrew secure`), [WireGuard private networking](https://docs.opscrew.dev/private-network/) (close public SSH port 22), Cloudflare origin protection, SBOM/provenance, SOPS encrypted recovery, and zero-downtime secret rotation (`npx opscrew rotate`) |
| **Databases, Queues & Monitoring** | PostgreSQL, MySQL, MariaDB, MongoDB, SQLite, Valkey/Redis, RabbitMQ, NATS, Kafka, background workers/cron, masked logs (`opscrew logs`), free uptime/TLS/disk alerts, plus opt-in Prometheus/Loki/Grafana & Beszel |
| **AI Assistants & MCP Server** | Deterministic [MCP server & native plugins](https://docs.opscrew.dev/mcp-clients/) for **Claude Code, OpenAI Codex, Claude Desktop, Cursor, and VS Code (GitHub Copilot)**—with in-chat approval dialogs, plan-hash guardrails, and no extra LLM API key required |
| **Cloud Mobility & Repo-First IaC** | Everything lives as plain files in your repo (`opscrew/plan.yaml`, OpenTofu HCL, Docker Compose, CI/CD workflows, `RUNBOOK.md`). Move clouds anytime with [`npx opscrew retarget --to <provider>`](https://docs.opscrew.dev/retarget/). Remove OpsCrew and your stack keeps running unchanged. |

---

## How OpsCrew Compares to Self-Hosted PaaS & Managed Clouds

| Capability | OpsCrew | Coolify / Dokploy | Kamal | Vercel / Render / Heroku |
| --- | --- | --- | --- | --- |
| **Always-on control-plane server** | **No** (local CLI / CI / MCP) | Yes | No | Managed by vendor |
| **Plain IaC & CI/CD in your Git repo** | **Yes** (OpenTofu + Docker + CI) | Stored in panel DB | Config YAML only | Platform-managed |
| **Zero-downtime Docker deploys** | Built-in (`kamal-proxy` + Caddy) | Built-in | Built-in | Built-in |
| **Built-in hardening, WireGuard & secret scan** | **Yes** (`scan` / `secure`) | Basic | Manual | Managed |
| **Native Claude Code, Codex & MCP server** | **Yes** | No | No | Partial |
| **Lock-in if you stop using it** | **None** | Medium | Low | High |

---

## Security by Default — Transparent, Auditable & Built for Teams

Security in OpsCrew isn't a paid enterprise add-on. Every secret scanner, server hardening audit, and security report runs **free**, requires **no AI key**, and commits **plain, inspectable files** directly into your Git repository—whether you're shipping a solo side project, scaling a startup, or handing off production infrastructure to an agency client.

### 1. Pre-Deploy Governance: Secret Scanning & Plan-Hash Approval

Before a single server is provisioned, `npx opscrew scan` checks your repository for leaked API keys, hardcoded credentials, and exposed Supabase or Firebase configurations. No plaintext secret is ever written into plans, logs, pull requests, or AI prompts—and every OpenTofu or MCP action stops for explicit **human approval tied to the exact plan hash**.

<p align="center">
  <a href="https://docs.opscrew.dev/security/">
    <img src="https://raw.githubusercontent.com/opscrew-hub/.github/main/profile/opscrew-security-1-predeploy.svg" alt="OpsCrew Security Stage 1: Free Pre-Deploy Secret Scanner, Zero Plaintext Secret Leakage, and Human Approval by Plan Hash" width="100%">
  </a>
</p>

### 2. Edge, Host & Private Networking: Hardened Servers with Zero Public SSH

When OpsCrew provisions or hardens a server (`npx opscrew secure`), it locks down every layer from the edge inward: Cloudflare origin protection with strict TLS 1.3 and CAA verification, key-only SSH on a dedicated `deploy` user, strict host firewall rules with `fail2ban`, and a **WireGuard private network** that lets you close public SSH (port 22) completely while keeping admin dashboards and read-only production database access private.

<p align="center">
  <a href="https://docs.opscrew.dev/private-network/">
    <img src="https://raw.githubusercontent.com/opscrew-hub/.github/main/profile/opscrew-security-2-network.svg" alt="OpsCrew Security Stage 2: Cloudflare Origin Lock, Hardened Host Firewall and fail2ban, and WireGuard Private Network with Closed Public SSH" width="100%">
  </a>
</p>

### 3. Runtime Supply Chain, SOPS Recovery & Zero-Downtime Rotation

Security continues well past Day 1. Applications run in non-root, pinned containers with SBOM and provenance tracking, internal-only database networks, and instant digest rollbacks (`npx opscrew rollback`). Recovery secrets live in your own Git repo via `secrets.sops.json` encrypted to your personal key, `npx opscrew rotate` swaps credentials with zero downtime, and every repo gets an up-to-date `SECURITY_REPORT.md` and `RUNBOOK.md`.

<p align="center">
  <a href="https://docs.opscrew.dev/credential-rotation/">
    <img src="https://raw.githubusercontent.com/opscrew-hub/.github/main/profile/opscrew-security-3-lifecycle.svg" alt="OpsCrew Security Stage 3: Container Supply Chain Integrity, SOPS Encrypted Secrets Recovery, and Zero-Downtime Credential Rotation" width="100%">
  </a>
</p>

### Built for Solo Developers, Startups & Agencies

| Built For | How OpsCrew Protects Your Stack |
| --- | --- |
| **Solo Developers** | Catch leaked API keys and exposed Supabase/Firebase configs before deploy (`npx opscrew scan`), harden SSH/firewall/`fail2ban`/TLS automatically (`npx opscrew secure`), and restore secrets anytime from your own encrypted `secrets.sops.json`. |
| **Startups** | Stop accidental production drift with **human approval by plan hash**, close public SSH port 22 behind a **WireGuard private network** (with read-only DB access), track SBOM & image provenance, and rotate credentials with zero downtime (`npx opscrew rotate`). |
| **Agencies & Client Teams** | Hand over clean, client-owned infrastructure—every repository includes its own OpenTofu HCL, `SECURITY_REPORT.md`, and `RUNBOOK.md` with per-app container isolation, **zero shared control-plane blast radius**, and zero OpsCrew lock-in. |

### Radical Transparency: What OpsCrew Never Does
- **Never stores plaintext secrets** in plans, AI prompts, logs (`opscrew logs` masks secrets automatically), pull requests, or Git.
- **Never mutates infrastructure silently**—every OpenTofu apply and MCP action requires explicit human approval tied to the exact plan hash.
- **Never holds permanent vendor root access**—run locally, in your own CI, or via version-pinned MCP (`npx -y opscrew@<version> mcp`); your servers keep running unchanged even if you remove OpsCrew.

> Explore the full [Security Hardening Guide](https://docs.opscrew.dev/security/), [WireGuard Private Networking](https://docs.opscrew.dev/private-network/), [Cloudflare Origin Protection](https://docs.opscrew.dev/origin-protection/), and [Zero-Downtime Credential Rotation](https://docs.opscrew.dev/credential-rotation/) docs—or run `npx opscrew scan` free in any repo right now.

---

## Explore OpsCrew

- **Main Repository:** [opscrew-hub/opscrew](https://github.com/opscrew-hub/opscrew) — Open-source CLI, MCP server, and plugins (Apache-2.0)
- **Full Documentation:** [docs.opscrew.dev](https://docs.opscrew.dev/) — Cloud provider guides, CLI reference, security hardening & MCP setup
- **Website & Optional Hosted Dashboard:** [opscrew.dev](https://opscrew.dev/)
- **npm Package:** [`npmjs.com/package/opscrew`](https://www.npmjs.com/package/opscrew)

### Tested Engineering Guides & Benchmarks

- [How to Deploy a Web App to a VPS: The Complete Guide](https://opscrew.dev/blog/deploy-web-app-to-a-vps/)
- [Zero-Downtime Deployment with Docker Compose (Tested)](https://opscrew.dev/blog/zero-downtime-deployment-docker-compose/)
- [Deploy Next.js to a VPS with Docker and HTTPS](https://opscrew.dev/blog/deploy-nextjs-to-a-vps/)
- [Hetzner vs DigitalOcean for a Small Production App](https://opscrew.dev/blog/hetzner-vs-digitalocean/)
- [Migrate a Heroku App and Its Postgres Database to a VPS](https://opscrew.dev/blog/migrate-heroku-app-to-a-vps/)

---

<p align="center">
  <strong>Apache-2.0 Open Source</strong> · Built for developers who want PaaS simplicity on their own cloud with zero lock-in.
</p>
