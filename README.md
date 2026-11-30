<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/identity-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/identity-light.svg">
  <img alt="Mohamed â€” databases, systems and infrastructure. Operate, explore, build." src="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/identity-light.svg" width="100%">
</picture>

# Building my dream, one system at a time.

**Oracle & PostgreSQL DBA Â· Infrastructure enthusiast Â· University student**

I'm Mohamed. Databases are where my professional journey began; curiosity keeps taking me further. I work with Oracle and PostgreSQL, database operations, cloud migrations across AWS and Oracle Cloud Infrastructure, and automation. I care about understanding failures, protecting data and making recovery repeatable.

Alongside work, I study computer science, with interests in cybersecurity and artificial intelligence. My homelab is where I connect that learning to real systems: networking, virtualization, identity, observability and the small operational details that make a service usable.

My personal projects grow from those questions. How do devices connect privately? How should storage behave when something fails? Could these pieces eventually become an infrastructure platform of my own?

**[Database work](#the-foundations) Â· [Homelab & experiments](#where-curiosity-becomes-practice) Â· [The NERO vision](#different-projects-one-vision)**

## Different projects. One vision.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/ecosystem-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/ecosystem-light.svg">
  <img alt="NERO concept map: NeroNet explores private connectivity; NeroFS builds storage foundations; NeroOS is a long-term platform vision. Dashed connections are future integrations, not delivered features." src="https://raw.githubusercontent.com/Mohamed-DN/Mohamed-DN/main/assets/ecosystem-light.svg" width="100%">
</picture>

| Project | The question I'm exploring | Current state |
| --- | --- | --- |
| **[NeroNet](https://github.com/Mohamed-DN/neronet-proxy)** | How can devices connect through a private, self-hosted network? | Overlay mesh VPN with Go nodes, a Node.js control plane and a React console. **In development; not production-ready or externally security-audited.** |
| **[NeroFS](https://github.com/Mohamed-DN/NeroFs)** | How can one storage core serve different devices with clear permissions and durability? | Rust core, journal and metadata foundations. **No working file service or protocol implementation yet.** [Status ledger](https://github.com/Mohamed-DN/NeroFs/blob/main/docs/PROJECT_STATUS.md). |
| **[NeroOS](https://github.com/Mohamed-DN/NeroOS)** | Could modular, declarative infrastructure bring these ideas together? | **A long-term dream and research vision.** No operating system, installer or runtime exists yet. |

**Your hardware. Your data. Your infrastructure.** That is the direction. Each component should remain useful independently; the connections above describe an intention to design and verify.

## The foundations

Availability, diagnostics, backup, recovery and controlled change are the foundation I bring from database work.

| Project | What to explore |
| --- | --- |
| **[Oracle DBA Lab](https://github.com/Mohamed-DN/dba_oracle_lab)** | RAC, Data Guard, RMAN recovery scenarios, operational runbooks and Ansible automation. Results apply to the documented lab. |
| **[PG-DN scripts](https://github.com/Mohamed-DN/PG-DN_scripts)** | Curated PostgreSQL diagnostics and procedures, with version and privilege guidance, a guarded runner and separate upstream references. |
| **[Oracle Data Pump Pipeline](https://github.com/Mohamed-DN/repjenk)** | Jenkins and Groovy workflows for Oracle export, import and refresh on OCI. A personal automation project in development. |
| **[DB-AI](https://github.com/Mohamed-DN/DB-AI)** | Database inventory and AI-assisted DBA workflows: collectors, orchestration, MongoDB and a dashboard. In development; autonomous production operation is a goal, not an established capability. |

## Where curiosity becomes practice

**[Sovereign Homelab](https://github.com/Mohamed-DN/Sovereign-Homelab)** is the bridge between my day job and my personal engineering projects: a Proxmox environment documented through runbooks for private access, identity, observability and recovery. It records a specific personal environment, with its own limits and open operational work.

**[M-DNVault](https://github.com/Mohamed-DN/Password-manager)** explores database asset and credential management using TypeScript/Hono, React and PostgreSQL. It is **co-developed with a colleague**; my contribution includes architecture and product direction, and development credit is shared.

<details>
<summary><strong>More experiments and learning paths</strong></summary>

- **[Sovereign Guacamole RDP](https://github.com/Mohamed-DN/sovereign-guacamole-rdp)** â€” deployment automation and guides for browser-based Windows RDP access in a homelab; target-host assumptions need review.
- **[SkillForge](https://github.com/Mohamed-DN/skillforge)** â€” a learning project about data-intensive architecture and AI-assisted career learning. Schemas, infrastructure scaffolding and service skeletons exist; the platform is not implemented end to end.
- **[DBAdmin](https://github.com/Mohamed-DN/DBAdmin)** â€” reference material I learn from, forked from **[icyb3r-code/DBAdmin](https://github.com/icyb3r-code/DBAdmin)**. Upstream authorship remains with its original contributors.

</details>

## How I build

Start with a concrete problem. Make the result inspectable. Treat permissions, failure behavior and recovery as part of the design. Keep working code, experiments and future ambitions clearly separated, and acknowledge the people and upstream projects behind the work.

If you're exploring my work, start with **Oracle and PostgreSQL** for my DBA foundations, **Sovereign Homelab** for infrastructure operations, and **NeroNet â†’ NeroFS â†’ NeroOS** for the direction I want to grow.

*One dream. Many projects. A lifetime of learning.*
