# Hi, I'm Mohamed

**Oracle & PostgreSQL DBA · Infrastructure Engineer**

I work with databases, cloud infrastructure and automation. My starting point is always practical: understand a failure, protect the data, make recovery repeatable, and document what the next operator needs to know.

My personal projects take that work further—from Oracle labs and PostgreSQL diagnostics to private networking, storage systems and the long-term idea of an operating platform of my own.

## The NERO ecosystem

**NeroNet** explores how devices connect through a private, self-hosted network.  
**NeroFS** is the storage layer I am building toward, with Rust foundations already in place.  
**NeroOS** is my long-term dream: a modular Linux-based platform bringing infrastructure roles together.  
These are projects at different stages, with **future integrations to design and verify**.

| Project | Focus | Where it stands |
| --- | --- | --- |
| [NeroNet](https://github.com/Mohamed-DN/neronet-proxy) | Overlay mesh VPN, Go nodes, a Node.js control plane and React management console | Under active development; not production-ready or externally security-audited. The repository retains its original `neronet-proxy` name. |
| [NeroFS](https://github.com/Mohamed-DN/NeroFs) | A planned private, multiprotocol storage server in Rust | Phase 1 foundations: core types, journal and metadata engine. No working file service or protocol implementation yet; see the [status ledger](https://github.com/Mohamed-DN/NeroFs/blob/main/docs/PROJECT_STATUS.md). |
| [NeroOS](https://github.com/Mohamed-DN/NeroOS) | Declarative infrastructure, modular node roles and a possible home for NeroNet and NeroFS | **Vision only.** A provisional home for scope, architecture questions and research. No OS, installer or runtime is implemented. |

The direction is **your hardware, your data, your infrastructure**. Each component should remain useful independently; an ecosystem diagram is a design intention, not proof of integration.

## The database foundations

Database operations are the foundation of this work: availability, diagnostics, backup, recovery and controlled change.

| Repository | What you will find |
| --- | --- |
| [Oracle DBA Lab](https://github.com/Mohamed-DN/dba_oracle_lab) | My Oracle RAC and Data Guard lab, operational runbooks, recovery scenarios and Ansible automation. Lab evidence applies to the documented environment. |
| [PG-DN scripts](https://github.com/Mohamed-DN/PG-DN_scripts) | Curated PostgreSQL diagnostics and procedures, a guarded runner and a separate upstream reference collection. Check each query's version and privileges. |
| [Oracle Data Pump Pipeline](https://github.com/Mohamed-DN/repjenk) | A Jenkins and Groovy project for repeatable Oracle export, import and refresh workflows. Under development; operational validation remains environment-specific. |
| [DB-AI](https://github.com/Mohamed-DN/DB-AI) | Database inventory and AI-assisted DBA workflows, with collectors, orchestration, MongoDB and a dashboard. An engineering project in development, not an autonomous production DBA. |

## From the lab to the wider system

| Repository | Focus and context |
| --- | --- |
| [Sovereign Homelab](https://github.com/Mohamed-DN/Sovereign-Homelab) | Runbooks and automation for my personal Proxmox environment: private access, identity, observability and recovery. A documented personal deployment with open operational gates. |
| [Sovereign Guacamole RDP](https://github.com/Mohamed-DN/sovereign-guacamole-rdp) | Apache Guacamole deployment and Windows RDP configuration for a homelab. Deployment scripts and guides require review for the target host. |
| [M-DNVault](https://github.com/Mohamed-DN/Password-manager) | Database asset and credential-management project, **co-developed with a colleague**. My contribution includes architecture and product direction; development credit is shared. |
| [SkillForge](https://github.com/Mohamed-DN/skillforge) | A learning project exploring data-intensive architecture and AI-assisted career learning. Architecture, schemas, infrastructure scaffolding and service skeletons; the platform is not implemented end to end. |

### References I learn from

[DBAdmin](https://github.com/Mohamed-DN/DBAdmin) is a fork of [icyb3r-code/DBAdmin](https://github.com/icyb3r-code/DBAdmin). It is reference material with upstream authorship, separate from my original projects.

## How I approach engineering

- Start with a concrete operational problem and make the result inspectable.
- Treat recovery, permissions and failure behavior as part of the design.
- Keep implemented behavior, experiments and future goals clearly separated.
- Preserve upstream attribution and acknowledge shared work.

If you are exploring my work, start with the **Oracle and PostgreSQL repositories** for my DBA foundations, **Sovereign Homelab** for infrastructure operations, and **NeroNet → NeroFS → NeroOS** for the direction I want to grow.
