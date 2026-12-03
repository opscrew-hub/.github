<p align="center">
  <a href="https://opscrew.dev">
    <img src="https://raw.githubusercontent.com/opscrew-hub/opscrew/main/.github/assets/opscrew-architecture.jpg" alt="OpsCrew — Open-source AI DevOps CLI and MCP server deploying GitHub, GitLab, Gitea, and Forgejo repos to Hetzner, DigitalOcean, AWS, GCP, Azure, or your own VPS with OpenTofu, Docker, Caddy, and zero downtime" width="100%">
  </a>
</p>
<img width="1280" height="440" alt="opscrew-org-hero" src="https://github.com/user-attachments/assets/1e7224e5-6081-470e-8bce-05b00fe12afc" />


<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 440" width="1280" height="440" role="img" aria-label="OpsCrew Dashboard — Create a free account at opscrew.dev to deploy any Git repo to hardened, zero-downtime production on your own cloud">
  <defs>
    <!-- Background & Ambient Glows -->
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#141210"/>
      <stop offset="55%" stop-color="#191614"/>
      <stop offset="100%" stop-color="#131110"/>
    </linearGradient>

    <radialGradient id="amberGlow" cx="18%" cy="48%" r="48%">
      <stop offset="0%" stop-color="#F5A66C" stop-opacity="0.16"/>
      <stop offset="55%" stop-color="#B47CFF" stop-opacity="0.06"/>
      <stop offset="100%" stop-color="#141210" stop-opacity="0"/>
    </radialGradient>

    <radialGradient id="emeraldGlow" cx="80%" cy="50%" r="45%">
      <stop offset="0%" stop-color="#5CE09B" stop-opacity="0.14"/>
      <stop offset="55%" stop-color="#5EA8FF" stop-opacity="0.06"/>
      <stop offset="100%" stop-color="#141210" stop-opacity="0"/>
    </radialGradient>

    <!-- Border Gradients -->
    <linearGradient id="outerBorder" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#5EA8FF" stop-opacity="0.45"/>
      <stop offset="45%" stop-color="#B47CFF" stop-opacity="0.45"/>
      <stop offset="75%" stop-color="#F5A66C" stop-opacity="0.5"/>
      <stop offset="100%" stop-color="#5CE09B" stop-opacity="0.5"/>
    </linearGradient>

    <linearGradient id="dashBorder" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#B47CFF" stop-opacity="0.7"/>
      <stop offset="50%" stop-color="#F5A66C" stop-opacity="0.65"/>
      <stop offset="100%" stop-color="#5CE09B" stop-opacity="0.75"/>
    </linearGradient>

    <linearGradient id="ctaGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#F2D28B"/>
      <stop offset="50%" stop-color="#F5A66C"/>
      <stop offset="100%" stop-color="#E8B86D"/>
    </linearGradient>

    <linearGradient id="shimmerGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0"/>
      <stop offset="50%" stop-color="#FFFFFF" stop-opacity="0.48"/>
      <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0"/>
    </linearGradient>

    <linearGradient id="progressGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#5EA8FF"/>
      <stop offset="50%" stop-color="#B47CFF"/>
      <stop offset="100%" stop-color="#5CE09B"/>
    </linearGradient>

    <linearGradient id="traceGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#F5A66C" stop-opacity="0.25"/>
      <stop offset="50%" stop-color="#B47CFF" stop-opacity="0.85"/>
      <stop offset="100%" stop-color="#5CE09B" stop-opacity="0.9"/>
    </linearGradient>

    <!-- Subtle Dot Grid Pattern -->
    <pattern id="dotGrid" width="28" height="28" patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="1" fill="#F0EBE5" fill-opacity="0.06"/>
    </pattern>

    <!-- Clip Paths -->
    <clipPath id="ctaClip">
      <rect x="64" y="316" width="388" height="54" rx="12"/>
    </clipPath>
    <clipPath id="barClip">
      <rect x="688" y="318" width="500" height="8" rx="4"/>
    </clipPath>
  </defs>

  <style>
    .font-sans {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }
    .font-mono {
      font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
    }

    /* Live status dot pulse */
    @keyframes pulseRing {
      0%   { transform: scale(1);   opacity: 0.75; }
      70%  { transform: scale(2.3); opacity: 0; }
      100% { transform: scale(2.3); opacity: 0; }
    }
    .pulse-ring {
      transform-box: fill-box;
      transform-origin: center;
      animation: pulseRing 2.2s cubic-bezier(0.2, 0.8, 0.2, 1) infinite;
    }

    /* CTA button shimmer sweep */
    @keyframes shimmerSweep {
      0%   { transform: translateX(-180px); }
      35%  { transform: translateX(420px); }
      100% { transform: translateX(420px); }
    }
    .cta-shimmer {
      animation: shimmerSweep 3.8s ease-in-out infinite;
    }

    /* Subtle arrow nudge */
    @keyframes arrowNudge {
      0%, 100% { transform: translateX(0px); }
      50%      { transform: translateX(5px); }
    }
    .cta-arrow {
      animation: arrowNudge 1.8s ease-in-out infinite;
    }

    /* Animated flow line dashes */
    @keyframes dashFlow {
      to { stroke-dashoffset: -44; }
    }
    .flow-line {
      stroke-dasharray: 8 14;
      animation: dashFlow 1.6s linear infinite;
    }

    /* Sequential pipeline step highlight (8s loop) */
    @keyframes step1Glow {
      0%, 100% { stroke-opacity: 0.25; }
      6%, 22%  { stroke-opacity: 0.95; }
      30%      { stroke-opacity: 0.35; }
    }
    @keyframes step2Glow {
      0%, 22%  { stroke-opacity: 0.25; }
      28%, 46% { stroke-opacity: 0.95; }
      54%, 100%{ stroke-opacity: 0.35; }
    }
    @keyframes step3Glow {
      0%, 46%  { stroke-opacity: 0.25; }
      52%, 70% { stroke-opacity: 0.95; }
      78%, 100%{ stroke-opacity: 0.35; }
    }
    @keyframes step4Glow {
      0%, 70%  { stroke-opacity: 0.35; }
      76%, 96% { stroke-opacity: 1; }
      100%     { stroke-opacity: 0.35; }
    }

    .step-1 { animation: step1Glow 8s ease-in-out infinite; }
    .step-2 { animation: step2Glow 8s ease-in-out infinite; }
    .step-3 { animation: step3Glow 8s ease-in-out infinite; }
    .step-4 { animation: step4Glow 8s ease-in-out infinite; }

    /* Progress bar sweep */
    @keyframes progressSweep {
      0%   { transform: scaleX(0.08); }
      25%  { transform: scaleX(0.36); }
      50%  { transform: scaleX(0.68); }
      78%  { transform: scaleX(1.0); }
      94%  { transform: scaleX(1.0); }
      100% { transform: scaleX(0.08); }
    }
    .progress-fill {
      transform-box: fill-box;
      transform-origin: left center;
      animation: progressSweep 8s ease-in-out infinite;
    }

    /* Floating cube gentle hover */
    @keyframes floatCube {
      0%, 100% { transform: translateY(0px); }
      50%      { transform: translateY(-3px); }
    }
    .logo-cube {
      animation: floatCube 3.6s ease-in-out infinite;
    }
  </style>

  <!-- Main Canvas -->
  <rect x="2" y="2" width="1276" height="436" rx="20" fill="url(#bgGrad)" stroke="url(#outerBorder)" stroke-width="1.5"/>
  <rect x="2" y="2" width="1276" height="436" rx="20" fill="url(#dotGrid)"/>
  <rect x="2" y="2" width="1276" height="436" rx="20" fill="url(#amberGlow)"/>
  <rect x="2" y="2" width="1276" height="436" rx="20" fill="url(#emeraldGlow)"/>

  <!-- ==================== LEFT SIDE: BRAND + VALUE + CTA ==================== -->

  <!-- OpsCrew Isometric Cube Logo + Brand Name -->
  <g transform="translate(64, 52)">
    <g class="logo-cube">
      <!-- Top Face -->
      <polygon points="20,0 38,10 20,20 2,10" fill="#F2D28B"/>
      <!-- Left Face -->
      <polygon points="2,10 20,20 20,40 2,30" fill="#D4AF6A"/>
      <!-- Right Face -->
      <polygon points="38,10 20,20 20,40 38,30" fill="#9E7B44"/>
    </g>
    <text x="52" y="28" fill="#F4EFEA" font-size="26" font-weight="700" letter-spacing="-0.4" class="font-sans">OpsCrew</text>

    <!-- Badge Pill -->
    <rect x="176" y="7" width="198" height="26" rx="13" fill="#221E1B" stroke="#F2D28B" stroke-opacity="0.4" stroke-width="1"/>
    <circle cx="192" cy="20" r="3.5" fill="#5CE09B"/>
    <text x="204" y="24" fill="#E8DFD5" font-size="11.5" font-weight="600" letter-spacing="0.6" class="font-mono">FREE DASHBOARD · OSS</text>
  </g>

  <!-- Main Headline -->
  <text x="64" y="152" fill="#F4EFEA" font-size="40" font-weight="800" letter-spacing="-0.8" class="font-sans">Ship Any Git Repo to</text>
  <text x="64" y="200" fill="#F4EFEA" font-size="40" font-weight="800" letter-spacing="-0.8" class="font-sans">Hardened Production.</text>

  <!-- Subheadline -->
  <text x="64" y="242" fill="#B6ADA4" font-size="16" font-weight="400" class="font-sans">Deploy to Hetzner, AWS, GCP, Azure, or your own VPS</text>
  <text x="64" y="266" fill="#B6ADA4" font-size="16" font-weight="400" class="font-sans">with OpenTofu, Docker &amp; Caddy — zero lock-in.</text>

  <!-- Feature Pills -->
  <g transform="translate(64, 284)">
    <text x="0" y="14" fill="#5CE09B" font-size="13" font-weight="600" class="font-mono">✓ Free Account</text>
    <text x="134" y="14" fill="#5EA8FF" font-size="13" font-weight="600" class="font-mono">✓ Zero-Downtime</text>
    <text x="280" y="14" fill="#F5A66C" font-size="13" font-weight="600" class="font-mono">✓ MCP + CLI</text>
  </g>

  <!-- Animated Primary CTA Button -->
  <g>
    <!-- Soft outer glow behind CTA -->
    <rect x="62" y="314" width="392" height="58" rx="14" fill="#F5A66C" fill-opacity="0.18"/>
    <rect x="64" y="316" width="388" height="54" rx="12" fill="url(#ctaGrad)"/>
    <!-- Shimmer Sweep -->
    <g clip-path="url(#ctaClip)">
      <polygon points="0,316 90,316 55,370 -35,370" fill="url(#shimmerGrad)" class="cta-shimmer"/>
    </g>
    <text x="90" y="349" fill="#141210" font-size="16.5" font-weight="800" letter-spacing="-0.2" class="font-sans">Create Free Account on opscrew.dev</text>
    <g class="cta-arrow">
      <text x="418" y="350" fill="#141210" font-size="19" font-weight="800" class="font-sans">→</text>
    </g>
  </g>

  <!-- Micro Trust Note below CTA -->
  <text x="64" y="396" fill="#8C837A" font-size="12.5" class="font-mono">No credit card required · Free repo secret scanner included</text>

  <!-- ==================== CONNECTING ANIMATED DATA TRACES ==================== -->
  <path d="M 588 220 C 612 220, 624 220, 648 220" fill="none" stroke="url(#traceGrad)" stroke-width="2" class="flow-line"/>
  <path d="M 594 184 C 618 184, 624 206, 648 206" fill="none" stroke="#5EA8FF" stroke-opacity="0.45" stroke-width="1.2" class="flow-line"/>
  <path d="M 594 256 C 618 256, 624 234, 648 234" fill="none" stroke="#5CE09B" stroke-opacity="0.45" stroke-width="1.2" class="flow-line"/>

  <!-- ==================== RIGHT SIDE: ANIMATED DASHBOARD PREVIEW ==================== -->
  <g>
    <!-- Dashboard Window Container -->
    <rect x="652" y="36" width="572" height="368" rx="16" fill="#181513" stroke="url(#dashBorder)" stroke-width="1.5"/>

    <!-- Window Top Chrome Bar -->
    <path d="M 668 36 H 1208 A 16 16 0 0 1 1224 52 V 76 H 652 V 52 A 16 16 0 0 1 668 36 Z" fill="#211D1A"/>
    <line x1="652" y1="76" x2="1224" y2="76" stroke="#FFFFFF" stroke-opacity="0.08" stroke-width="1"/>

    <!-- Traffic lights -->
    <circle cx="674" cy="56" r="5" fill="#FF6B6B" fill-opacity="0.8"/>
    <circle cx="692" cy="56" r="5" fill="#F2D28B" fill-opacity="0.8"/>
    <circle cx="710" cy="56" r="5" fill="#5CE09B" fill-opacity="0.8"/>

    <!-- URL Pill -->
    <rect x="742" y="45" width="236" height="22" rx="6" fill="#141210" stroke="#FFFFFF" stroke-opacity="0.08" stroke-width="1"/>
    <text x="860" y="60" text-anchor="middle" fill="#A8A098" font-size="11.5" class="font-mono">opscrew.dev/dashboard</text>

    <!-- Live Status Pill -->
    <rect x="1116" y="45" width="90" height="22" rx="11" fill="#16281F" stroke="#5CE09B" stroke-opacity="0.5" stroke-width="1"/>
    <circle cx="1132" cy="56" r="4" fill="#5CE09B" class="pulse-ring"/>
    <circle cx="1132" cy="56" r="3.5" fill="#5CE09B"/>
    <text x="1144" y="60" fill="#5CE09B" font-size="11" font-weight="700" class="font-mono">LIVE</text>

    <!-- Dashboard Project Header -->
    <text x="688" y="108" fill="#F4EFEA" font-size="16" font-weight="700" class="font-sans">Production Pipeline · my-saas-app</text>
    <rect x="1050" y="92" width="138" height="24" rx="6" fill="#1C2634" stroke="#5EA8FF" stroke-opacity="0.45" stroke-width="1"/>
    <text x="1119" y="108" text-anchor="middle" fill="#7CC0FF" font-size="11" font-weight="600" class="font-mono">Hetzner · €4.35/mo</text>

    <!-- Step 1: Secret Scan -->
    <rect x="688" y="126" width="500" height="40" rx="9" fill="#1F1B18" stroke="#5CE09B" stroke-width="1.2" class="step-1"/>
    <circle cx="710" cy="146" r="9" fill="#162B20"/>
    <text x="710" y="150" text-anchor="middle" fill="#5CE09B" font-size="12" font-weight="700" class="font-sans">✓</text>
    <text x="732" y="150" fill="#F4EFEA" font-size="13.5" font-weight="600" class="font-mono">1. scan &amp; analyze</text>
    <text x="1172" y="150" text-anchor="end" fill="#5CE09B" font-size="12" class="font-mono">0 leaked secrets · Next.js + PG</text>

    <!-- Step 2: Architecture & Pricing -->
    <rect x="688" y="174" width="500" height="40" rx="9" fill="#1F1B18" stroke="#5EA8FF" stroke-width="1.2" class="step-2"/>
    <circle cx="710" cy="194" r="9" fill="#172536"/>
    <text x="710" y="198" text-anchor="middle" fill="#5EA8FF" font-size="12" font-weight="700" class="font-sans">✓</text>
    <text x="732" y="198" fill="#F4EFEA" font-size="13.5" font-weight="600" class="font-mono">2. design &amp; adapt PR</text>
    <text x="1172" y="198" text-anchor="end" fill="#7CC0FF" font-size="12" class="font-mono">OpenTofu + Docker + Caddy</text>

    <!-- Step 3: Human Approval by Hash -->
    <rect x="688" y="222" width="500" height="40" rx="9" fill="#1F1B18" stroke="#F5A66C" stroke-width="1.2" class="step-3"/>
    <circle cx="710" cy="242" r="9" fill="#2E2216"/>
    <text x="710" y="246" text-anchor="middle" fill="#F5A66C" font-size="12" font-weight="700" class="font-sans">✓</text>
    <text x="732" y="246" fill="#F4EFEA" font-size="13.5" font-weight="600" class="font-mono">3. human approval</text>
    <text x="1172" y="246" text-anchor="end" fill="#F5A66C" font-size="12" class="font-mono">plan hash #a9f4c2 verified</text>

    <!-- Step 4: Zero-Downtime Deploy -->
    <rect x="688" y="270" width="500" height="40" rx="9" fill="#1F1B18" stroke="#5CE09B" stroke-width="1.4" class="step-4"/>
    <circle cx="710" cy="290" r="9" fill="#162B20"/>
    <circle cx="710" cy="290" r="4" fill="#5CE09B" class="pulse-ring"/>
    <circle cx="710" cy="290" r="3.5" fill="#5CE09B"/>
    <text x="732" y="294" fill="#F4EFEA" font-size="13.5" font-weight="600" class="font-mono">4. zero-downtime live</text>
    <text x="1172" y="294" text-anchor="end" fill="#5CE09B" font-size="12" font-weight="600" class="font-mono">kamal-proxy · 0 dropped reqs</text>

    <!-- Animated Deployment Progress Bar -->
    <rect x="688" y="318" width="500" height="8" rx="4" fill="#2A2521"/>
    <g clip-path="url(#barClip)">
      <rect x="688" y="318" width="500" height="8" rx="4" fill="url(#progressGrad)" class="progress-fill"/>
    </g>

    <!-- Bottom Dashboard Metrics Strip -->
    <g transform="translate(688, 342)">
      <rect x="0" y="0" width="158" height="42" rx="8" fill="#141210" stroke="#FFFFFF" stroke-opacity="0.07" stroke-width="1"/>
      <text x="14" y="17" fill="#8C837A" font-size="10.5" class="font-mono">SECURITY</text>
      <text x="14" y="33" fill="#5CE09B" font-size="12.5" font-weight="700" class="font-mono">TLS 1.3 · fail2ban</text>

      <rect x="171" y="0" width="158" height="42" rx="8" fill="#141210" stroke="#FFFFFF" stroke-opacity="0.07" stroke-width="1"/>
      <text x="185" y="17" fill="#8C837A" font-size="10.5" class="font-mono">NETWORK</text>
      <text x="185" y="33" fill="#7CC0FF" font-size="12.5" font-weight="700" class="font-mono">WireGuard Private</text>

      <rect x="342" y="0" width="158" height="42" rx="8" fill="#141210" stroke="#FFFFFF" stroke-opacity="0.07" stroke-width="1"/>
      <text x="356" y="17" fill="#8C837A" font-size="10.5" class="font-mono">ROLLBACK</text>
      <text x="356" y="33" fill="#F2D28B" font-size="12.5" font-weight="700" class="font-mono">Instant by Digest</text>
    </g>
  </g>
</svg>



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
