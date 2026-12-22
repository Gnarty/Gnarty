<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Gnarty · Trever López — Backend &amp; Systems Developer (Costa Rica · UTC-6)" src="./assets/banner-dark.svg" width="100%" />
</picture>

Backend & Systems Developer based in **Costa Rica (UTC-6)** — building reliable, production-hardened tools, backends, native desktop applications, and real-time systems.

**Available for paid development bounties and contracts (USDC / USDT)** — including Superteam Earn and direct engineering engagements.

Full case studies & architecture notes: **[gnarty.github.io](https://gnarty.github.io)**

---

## Core Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Backend & Systems** | `Rust`, `PostgreSQL 17`, `OpenAPI`, `Docker` |
| **Web & Bot Services** | `TypeScript`, `Node.js` |
| **Native Desktop** | `GPUI` (Rust), `Electron` |
| **Automation & QA** | `Python`, `CLI Automation`, structured specs, static & visual QA gates |
| **Game Systems** | `Luau`, `Roblox Studio`, `Rojo`, deterministic economy simulation |

---

## Selected Systems & Production Work

### 1. Production Community Backend & Discord Bot Migration
- **Role:** Solo architect and developer (API design, schema migrations, test harness, bot engineering)
- **Status:** Rust/PostgreSQL backend in production; live Discord bot running in TypeScript while the Rust rewrite completes parity testing before cutover.
- **Technical focus:** Versioned `OpenAPI` contract over a standalone `Rust` core and `PostgreSQL 17` with ephemeral Docker-based migration verification. Enforces fail-closed write fencing, additive migrations (zero destructive `ON DELETE CASCADE` on core user records), strict `clippy -D warnings`, and release-mode `overflow-checks = true` for safe cutover and rollback.
- *Private codebase; architecture walkthrough available on request.*

### 2. Native Broadcast & Live Stream Alert Suite (Electron → Rust + GPUI)
- **Role:** Solo systems and desktop engineer
- **Status:** Node.js + Electron bridge frozen and running in production; native Rust + GPUI Windows release binary (~19.6 MiB) compiled and verified ahead of full user migration.
- **Technical focus:** Unified Rust backend (sessions, OAuth, event ledger) paired with a pure Rust + `GPUI` desktop client built with `#![forbid(unsafe_code)]`, zero production `unwrap`/`expect`, release `overflow-checks = true`, 180+ automated local/PostgreSQL integration tests, built-in updater, and isolated OBS browser overlay preview.
- *Private codebase; architecture walkthrough available on request.*

### 3. Multi-Model AI Engineering & Quality-Gate Control Plane
- **Role:** System designer and tooling developer
- **Status:** Active internal daily engineering workflow used across backend, desktop, web, and game projects.
- **Technical focus:** Bounded spec cards with risk tiers (`R1`–`R3`), isolated implementation lanes, and independent cross-family reviewers running pre-flight and post-build audits. Enforces deterministic Python/Node.js CLI scripts (leak/link scanners, quota routing, and visual capture checks) instead of prose self-assessments.
- *Private codebase; architecture walkthrough available on request.*

### 4. Roblox Systems & Economy Engineering (`Chop It!`)
- **Role:** Systems, economy, and UI/UX gameplay engineer
- **Status:** Initial Pets Update published on Roblox; Rework v2.0 core loop and progression math validated in CLI simulation and awaiting live playtest & release.
- **Technical focus:** Modular `Rojo`-synced `Luau` client/server architecture paired with a standalone deterministic simulator (`Simulate.luau`), soft-wall damage curves, conserved Rebirth/Skill Tree bonus math (~49 min target pacing across 9 Rebirths), and cross-device HUD support (desktop, mobile, console gamepad).
- *Private codebase; architecture walkthrough available on request.*

---

## Public Game Modding & Open-Source

- **[eboi-s-rules](https://github.com/Gnarty/eboi-s-rules)** (`Lua`) — Custom challenge mod for *The Binding of Isaac* implementing custom rule modifiers (trinket/consumable overrides, room-entry dice triggers, movement constraints, and conditional item mechanics). **Co-developed with `smol`** for creator `eevee28`.
- **[Gnarty-UHC_datapack](https://github.com/Gnarty/Gnarty-UHC_datapack)** + **[Gnarty_UHC_resourcepack](https://github.com/Gnarty/Gnarty_UHC_resourcepack)** (`mcfunction`) — Lightweight Minecraft Ultra Hardcore (UHC) datapack and companion resource pack for custom match setup *(in development)*.
- **[minecraft-al-desnudo](https://github.com/Gnarty/minecraft-al-desnudo)** (`mcfunction`) — Custom Minecraft gameplay datapack built for a creator event.

---

## Contact

- **X (Twitter):** [@Gnarty_](https://x.com/Gnarty_)
- **Discord:** `gnarty`
- **GitHub:** [github.com/Gnarty](https://github.com/Gnarty)
