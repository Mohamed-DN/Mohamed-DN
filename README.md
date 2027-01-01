<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/identity-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/identity-light.svg">
  <img alt="Mohamed — databases, systems and infrastructure. Operate, explore, build." src="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/identity-light.svg" width="100%">
</picture>

# Building my dream, one system at a time.

**Mohamed Abou El Seod · Oracle & PostgreSQL Database Engineer · Cloud, Infrastructure & Rust Builder**

I'm Mohamed, an Oracle and PostgreSQL Database Engineer based in Milan, Italy. I work on enterprise database operations, high availability, backup/recovery, and cloud migrations across AWS and Oracle Cloud Infrastructure. Alongside work, I study Cyber Security and AI at the University of Milan (*La Statale*) and build security-focused, self-hosted systems in Rust, Go and Python on a large Proxmox homelab with cloud failover.

**[The NERO ecosystem](#different-projects-one-vision) · [Rust tools & desktop](#local-first-rust-tools--desktop) · [Database foundations](#the-foundations) · [Homelab & practice](#where-curiosity-becomes-practice)**

**Links:** [mohamed.darknero.com](https://mohamed.darknero.com) · [Oracle ZDM Showcase](https://zdm.darknero.com) · [LinkedIn](https://www.linkedin.com/in/mohamed-abouelseod)

---

## Different projects. One vision.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/ecosystem-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/ecosystem-light.svg">
  <img alt="NERO concept map: NeroNet explores private connectivity; NeroFS builds a Rust storage server; NERO AI is a self-hosted Rust AI OS; NeroOS is a long-term platform vision." src="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/ecosystem-light.svg" width="100%">
</picture>

| Project | Stack & Focus | Current state |
| --- | --- | --- |
| **[NERO AI](https://github.com/Mohamed-DN/nero-ai)** | Rust (13 crates, 7 binaries) · PG 19 + `FORCE RLS` · Valkey 9 · OPA v1 · `wasmi 2.0` Wasm sandbox · MCP · Podman | **v1.0.0 released.** Self-hosted personal AI OS for Blackwell RTX 5070 Ti with SSE streaming, 14 real tools, Ghost/Blackbox zero-SQL isolation and live multi-file Rust benchmarks. |
| **[NeroFS](https://github.com/Mohamed-DN/NeroFs)** | Rust · NFSv3 · crash-tested WAL journal · `redb` · deny-by-default network zones | **Beta (Phase 2 in progress).** Working NFSv3 server for Linux, offline backup/restore, health checks and metrics; experimental SMB bridge, web console, encryption and S3 object mode. [Status ledger](https://github.com/Mohamed-DN/NeroFs/blob/main/docs/PROJECT_STATUS.md). |
| **[NeroNet](https://github.com/Mohamed-DN/neronet-proxy)** | Go (`wireguard-go` + gVisor netstack) · Node.js control plane · React console · PG & Valkey | **In development (13-node dev fleet).** Overlay mesh VPN with packet-level ACL filtering, epoch PSK rotation, quarantine/revocation and fail-static/fail-closed behavior. Not externally security-audited. |
| **[NeroOS](https://github.com/Mohamed-DN/NeroOS)** | Modular, declarative Linux infrastructure | **Long-term dream and research vision.** Scope and architecture only; no operating system, installer or runtime exists yet. |

> *Also in the ecosystem: **NeroID** (private repository) — shared identity front-end and identity layer for NeroNet and NeroFS.*

**Your hardware. Your data. Your infrastructure.** Each component is designed to stay useful independently; dashed links describe future integrations to design and verify.

---

## Local-first Rust tools & desktop

Tools built from real operational, engineering and study pain points — all local-first and offline-capable.

| Project | Stack & Focus | Current state |
| --- | --- | --- |
| **[NERORUN](https://github.com/Mohamed-DN/nerorun)** | Rust · ed25519 · BLAKE3 · C2SP checkpoints · Tauri 2 · MCP · Turso | **M1 done, M2 in progress.** Local-first workspace for provable runbooks (migrations, cutovers, incident playbooks): hash-chained signed logs, human gates, constrained AI agents via MCP, and post-quantum encrypted offline sync. |
| **[Nero Hub](https://github.com/Mohamed-DN/nero-hub)** | Rust CLI · MCP server · SQLite · restricted OpenSSH | **v0.3.0 (experimental).** Local-first switchboard to coordinate coding agents across chats and machines via durable mailboxes, task claims and goal verification — without replaying conversations. |
| **[NeroMath](https://github.com/Mohamed-DN/NeroMath)** | ProseMirror · MathLive · Blood + WebView2 · VS Code extension | **v1.0.0-rc.4.** Visual A4 math notebook with 222 symbols, annotations, tables and function graphs. Four offline editions: Portable HTML, Windows standalone, Notepad++ plugin and VS Code extension. |

---

## The foundations

Availability, diagnostics, backup, recovery and controlled change are the foundation I bring from enterprise database work.

| Project | What to explore |
| --- | --- |
| **[Oracle ZDM Migration Showcase](https://zdm.darknero.com)** | Interactive step-by-step Zero Downtime Migration showcase documenting the full flow across 10 steps and 39 phases. |
| **[Oracle DBA Lab](https://github.com/Mohamed-DN/dba_oracle_lab)** | Practical Oracle lab and runbooks covering RAC, ASM, Data Guard, GoldenGate, ZDM, RMAN recovery scenarios and Ansible automation. |
| **[PG-DN scripts](https://github.com/Mohamed-DN/PG-DN_scripts)** | 100+ curated PostgreSQL diagnostic SQL scripts and operational runbooks with version/privilege guidance and a guarded runner. |
| **[DB-AI](https://github.com/Mohamed-DN/DB-AI)** | AI-assisted CMDB and DBA workflow prototype (Python collectors, FastAPI, MongoDB, Redis, diagnostic agents and dashboard). In development. |
| **[Oracle Data Pump Pipeline](https://github.com/Mohamed-DN/repjenk)** | Jenkins and Groovy workflows for Oracle Data Pump export, import and environment refresh on OCI. In development. |

---

## Where curiosity becomes practice

**[Sovereign Homelab](https://github.com/Mohamed-DN/Sovereign-Homelab)** (Version 2 in development) is the bridge between my day job and my personal engineering projects: a self-hosted Proxmox platform of 40+ VMs and 8 LXC containers (~28 always-on services), plus an Oracle Cloud second node with automatic NeroNet failover, observability and documented restore procedures — running NeroNet, NeroFS and NeroID underneath.

**[M-DNVault](https://github.com/Mohamed-DN/Password-manager)** explores database asset and credential management using TypeScript/Hono, React and PostgreSQL. It is **co-developed with a colleague**; my contribution includes architecture and product direction, and development credit is shared.

<details>
<summary><strong>More experiments and learning paths</strong></summary>

- **[Sovereign Guacamole RDP](https://github.com/Mohamed-DN/sovereign-guacamole-rdp)** — deployment automation and guides for browser-based Windows RDP access in a homelab (Docker + PostgreSQL).
- **[SkillForge](https://github.com/Mohamed-DN/skillforge)** — a learning project exploring data-intensive, event-driven architecture (PostgreSQL schemas, Kubernetes scaffolding, service skeletons).
- **[DBAdmin](https://github.com/Mohamed-DN/DBAdmin)** — administration notes for Oracle, PostgreSQL, SQL Server, MongoDB and Redis/KeyDB, forked from **[icyb3r-code/DBAdmin](https://github.com/icyb3r-code/DBAdmin)** (upstream authorship preserved).

</details>

---

## How I build

Start with a concrete problem. Make the result inspectable. Treat permissions, failure behavior and recovery as part of the design. Keep working code, experiments and future ambitions clearly separated, and acknowledge the people and upstream projects behind the work.

*One dream. Many projects. A lifetime of learning.*
