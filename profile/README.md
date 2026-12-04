<p align="center">
  <a href="https://opscrew.dev">
<img width="1280" height="440" alt="opscrew-org-hero" src="https://github.com/user-attachments/assets/1e7224e5-6081-470e-8bce-05b00fe12afc" />
  </a>
</p>


# OpsCrew: open-source AI DevOps CLI and MCP server

<p align="center">
  <a href="https://github.com/opscrew-hub/opscrew"><img src="https://img.shields.io/github/stars/opscrew-hub/opscrew?style=flat&logo=github&label=opscrew" alt="OpsCrew GitHub Repository"></a>
  <a href="https://www.npmjs.com/package/opscrew"><img src="https://img.shields.io/npm/v/opscrew?label=npm" alt="OpsCrew on npm"></a>
  <a href="https://github.com/opscrew-hub/opscrew/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="Apache-2.0 License"></a>
  <a href="https://docs.opscrew.dev/"><img src="https://img.shields.io/badge/docs-docs.opscrew.dev-2ea44f" alt="OpsCrew Documentation"></a>
  <a href="https://opscrew.dev/blog/"><img src="https://img.shields.io/badge/guides-opscrew.dev%2Fblog-informational" alt="OpsCrew Engineering Blog"></a>
</p>

OpsCrew deploys a repository on GitHub, GitLab, Gitea, Forgejo, Bitbucket or Azure DevOps to a hardened production environment with zero downtime, on your own cloud account or VPS. Everything it creates is a plain file committed to your repository: OpenTofu or Terraform, Docker Compose, Caddy or nginx, and the CI/CD workflows.

There's no control-plane server to look after, and nothing locks you in. Every change to your infrastructure waits for your approval of its exact plan, identified by the plan's hash.


https://github.com/user-attachments/assets/bd6fda60-2d52-4cdc-8992-e0de5798e7b8

> [!TIP]
> Prefer working in a browser? [Create a free account on opscrew.dev](https://opscrew.dev/) to try the OpsCrew dashboard: connect a repository, compare priced cloud architectures and run free security scans, with no credit card.

## Get started

```bash
# 1. Free repository secret & Supabase/Firebase security scan (no AI key needed)
npx opscrew scan

# 2. Deploy any repo from your terminal (add --no-ai to run completely free)
npx opscrew init && npx opscrew analyze && npx opscrew interview

# 3. Install OpsCrew's MCP server across Claude Code, Codex, Cursor & VS Code
npx opscrew mcp install
```

In Claude Code or OpenAI Codex, install the plugin, which adds OpsCrew's workflow skills and its MCP tools:

```bash
# Claude Code
/plugin marketplace add opscrew-hub/opscrew
/plugin install opscrew@opscrew

# OpenAI Codex (CLI & ChatGPT Desktop)
codex plugin marketplace add opscrew-hub/opscrew
codex plugin add opscrew@opscrew
```

## What OpsCrew automates

| Area | What you get |
| --- | --- |
| Clouds and other targets | Cloud server providers, built in: [Hetzner](https://docs.opscrew.dev/hetzner/), [DigitalOcean](https://docs.opscrew.dev/digitalocean/), [Contabo](https://docs.opscrew.dev/contabo/), [OVHcloud](https://docs.opscrew.dev/ovhcloud/), [Kamatera](https://docs.opscrew.dev/kamatera/), [Akamai Cloud (Linode)](https://docs.opscrew.dev/linode/), [Vultr](https://docs.opscrew.dev/vultr/), [Scaleway](https://docs.opscrew.dev/scaleway/), [UpCloud](https://docs.opscrew.dev/upcloud/) and [IONOS Cloud](https://docs.opscrew.dev/ionos/). Official plugins for [AWS](https://docs.opscrew.dev/aws/), [Google Cloud](https://docs.opscrew.dev/gcp/) and [Azure](https://docs.opscrew.dev/azure/). Also [your own VPS](https://docs.opscrew.dev/own-server/), [a computer at home](https://docs.opscrew.dev/home-hosting/), [Portainer](https://docs.opscrew.dev/portainer-target/), [Cloudflare](https://docs.opscrew.dev/cloudflare-hosting/), [GitHub Pages](https://docs.opscrew.dev/github-pages/), and [cPanel, Plesk, DirectAdmin or SFTP](https://docs.opscrew.dev/hosting-accounts/) hosting accounts |
| Deploys with zero downtime | [`kamal-proxy`](https://docs.opscrew.dev/zero-downtime/) behind Caddy, nginx or OpenLiteSpeed switches to a new release only once it passes its health check, after one-off migrations. `npx opscrew rollback` puts the previous image back by digest |
| Security and hardening | A free secret scanner (`npx opscrew scan`); SSH, firewall and `fail2ban` hardening (`npx opscrew secure`); a [WireGuard private network](https://docs.opscrew.dev/private-network/) that lets you close public SSH; Cloudflare origin protection; SBOM and provenance; an encrypted SOPS recovery copy of your secrets; and credential rotation (`npx opscrew rotate`) |
| Databases, queues and monitoring | PostgreSQL, MySQL, MariaDB, MongoDB, SQLite, Valkey or Redis, RabbitMQ, NATS, Kafka, background workers and cron jobs, logs with secrets masked (`opscrew logs`), free uptime, TLS and disk alerts, and optional Prometheus, Loki and Grafana or Beszel |
| AI assistants and MCP | An [MCP server and plugins](https://docs.opscrew.dev/mcp-clients/) for Claude Code, OpenAI Codex, Claude Desktop, Cursor and VS Code (GitHub Copilot), with approval dialogs in the chat, changes bound to their plan hash, and no extra model key |
| Your files, your cloud | Everything is a plain file in your repo: `opscrew/plan.yaml`, OpenTofu, Docker Compose, CI/CD workflows and `RUNBOOK.md`. [`npx opscrew retarget --to <provider>`](https://docs.opscrew.dev/retarget/) moves you to another cloud, and if you remove OpsCrew your stack keeps running |

## How OpsCrew compares

| Capability | OpsCrew | Coolify / Dokploy | Kamal | Vercel / Render / Heroku |
| --- | --- | --- | --- | --- |
| Always-on control-plane server | No (local CLI, CI or MCP) | Yes | No | Run by the vendor |
| Plain IaC and CI/CD in your Git repo | Yes (OpenTofu, Docker and CI) | Kept in the panel's database | Config YAML only | Managed by the platform |
| Deploys with zero downtime | Built in (`kamal-proxy` with Caddy) | Built in | Built in | Built in |
| Hardening, WireGuard and secret scan | Built in (`scan` and `secure`) | Basic | Manual | Managed |
| Claude Code, Codex and MCP server | Yes | No | No | Partly |
| Lock-in if you stop using it | None | Medium | Low | High |

## Security by default

Security in OpsCrew is not a paid add-on. The secret scanner, the hardening audit and the security report are free, need no AI key, and write plain files you can inspect into your Git repository, whether it's a side project, a startup's production or a client's infrastructure you'll hand over.

### 1. Before deploying: secret scanning and approval by plan hash

Before any server exists, `npx opscrew scan` checks your repository for leaked API keys, hard-coded credentials and exposed Supabase or Firebase configuration. Secrets never appear in plain text in plans, logs, pull requests or AI prompts, and every OpenTofu or MCP change stops until a person approves the exact plan, by its hash.

<p align="center">
  <a href="https://docs.opscrew.dev/security/">
    <img src="https://raw.githubusercontent.com/opscrew-hub/.github/main/profile/opscrew-security-1-predeploy.svg" alt="OpsCrew security, stage 1: a free secret scanner before deploying, no secret in plain text, and a person's approval by plan hash" width="100%">
  </a>
</p>

### 2. Edge, server and private network: no public SSH

When OpsCrew provisions or hardens a server (`npx opscrew secure`), it closes it layer by layer: Cloudflare origin protection with TLS and CAA, key-only SSH for a dedicated `deploy` user, a strict host firewall with `fail2ban`, and a WireGuard private network. That network lets you close public SSH (port 22) entirely while dashboards and read-only access to the production database stay private.

<p align="center">
  <a href="https://docs.opscrew.dev/private-network/">
    <img src="https://raw.githubusercontent.com/opscrew-hub/.github/main/profile/opscrew-security-2-network.svg" alt="OpsCrew security, stage 2: Cloudflare origin lock, a hardened host firewall with fail2ban, and a WireGuard private network with public SSH closed" width="100%">
  </a>
</p>

### 3. Running: supply chain, recovery and credential rotation

Apps run in non-root, pinned containers with SBOM and provenance, on database networks that stay internal, and `npx opscrew rollback` returns to the previous image by digest. Your repository keeps an encrypted recovery copy of the secrets in `secrets.sops.json`, encrypted to your own key. `npx opscrew rotate` changes credentials, and every repository has a current `SECURITY_REPORT.md` and `RUNBOOK.md`.

<p align="center">
  <a href="https://docs.opscrew.dev/credential-rotation/">
    <img src="https://raw.githubusercontent.com/opscrew-hub/.github/main/profile/opscrew-security-3-lifecycle.svg" alt="OpsCrew security, stage 3: container supply chain integrity, an encrypted SOPS recovery copy of secrets, and credential rotation" width="100%">
  </a>
</p>

### Who it's for

| For | How OpsCrew protects the stack |
| --- | --- |
| Solo developers | It catches leaked API keys and exposed Supabase or Firebase configuration before you deploy (`npx opscrew scan`), hardens SSH, the firewall, `fail2ban` and TLS (`npx opscrew secure`), and lets you restore secrets from your own encrypted `secrets.sops.json`. |
| Startups | Nothing changes in production without approval by plan hash. Public SSH can close behind a WireGuard private network with read-only database access, images carry an SBOM and provenance, and `npx opscrew rotate` changes credentials. |
| Agencies and client teams | You hand over infrastructure the client owns: each repository has its own OpenTofu, `SECURITY_REPORT.md` and `RUNBOOK.md`, apps run in separate containers, and no shared control plane connects one client to another. |

### What OpsCrew never does

- It never stores secrets in plain text in plans, AI prompts, logs (`opscrew logs` masks them), pull requests or Git.
- It never changes infrastructure without asking: every OpenTofu apply and MCP change needs a person's approval of the exact plan hash.
- It never keeps permanent access to your servers. It runs on your computer, in your own CI or as a version-pinned MCP server (`npx -y opscrew@<version> mcp`), and your servers keep running if you remove it.

> Read more in the [security hardening guide](https://docs.opscrew.dev/security/), [WireGuard private networking](https://docs.opscrew.dev/private-network/), [Cloudflare origin protection](https://docs.opscrew.dev/origin-protection/) and [credential rotation](https://docs.opscrew.dev/credential-rotation/), or run `npx opscrew scan` in any repository, free.

## Explore OpsCrew

- [opscrew-hub/opscrew](https://github.com/opscrew-hub/opscrew): the open-source CLI, MCP server and plugins (Apache-2.0).
- [docs.opscrew.dev](https://docs.opscrew.dev/): cloud provider guides, the CLI reference, security hardening and MCP setup.
- [opscrew.dev](https://opscrew.dev/): the website and the optional hosted dashboard.
- [`opscrew` on npm](https://www.npmjs.com/package/opscrew).

### Tested guides and benchmarks

- [How to deploy a web app to a VPS: the complete guide](https://opscrew.dev/blog/deploy-web-app-to-a-vps/)
- [Zero-downtime deployment with Docker Compose (tested)](https://opscrew.dev/blog/zero-downtime-deployment-docker-compose/)
- [Deploy Next.js to a VPS with Docker and HTTPS](https://opscrew.dev/blog/deploy-nextjs-to-a-vps/)
- [Hetzner vs DigitalOcean for a small production app](https://opscrew.dev/blog/hetzner-vs-digitalocean/)
- [Migrate a Heroku app and its Postgres database to a VPS](https://opscrew.dev/blog/migrate-heroku-app-to-a-vps/)

<p align="center">
  Apache-2.0 open source, for developers who want a PaaS's ease on their own cloud, with nothing locking them in.
</p>
