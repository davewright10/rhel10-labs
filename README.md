# RHEL 10 Labs

This repo holds hands-on Linux system administration and infrastructure projects built in a two-node RHEL 10 lab. The lab is set up to work like a small enterprise environment: separate dev and "prod" nodes, SSH key-only access, a snapshot before every change, and a write-up for every project.

> **Scope:** This is a home lab and not an employer environment. Each project follows the workflow I would use on a production system: requirement, change plan, implementation, verification, and rollback.

## Lab Environment
| Node | Role | OS | Notes |
|---|---|---|---|
| `rhel-dev` | Dev / admin node | RHEL 10 (aarch64) | Changes are tested here first |
| `rhel-cont` | "Prod" / target node | RHEL 10 (aarch64) | Gets a change only after it passes on dev |

Host: MacBook Air (M-series, 16 GB) running VMware Fusion · Access: Ed25519 keys only · Baseline snapshot before every project

## Skills Demonstrated
<!-- Add a skill only after a finished project shows it. -->
- RHEL 10 administration

## Projects

<!--
Rename these categories to fit your projects. Add or delete categories as needed.
Example row:
| [RHEL-001](projects/RHEL-001-short-name.md) | Title of the project | ✅ Done |
-->

### 🔐 Access & Security
| ID | Project | Status |
|---|---|---|

### 💾 Storage & File Services
| ID | Project | Status |
|---|---|---|

### ⚙️ Services & Automation
| ID | Project | Status |
|---|---|---|

➡️ For upcoming work, see [BACKLOG.md](BACKLOG.md). Each project uses [TEMPLATE.md](projects/TEMPLATE.md).
