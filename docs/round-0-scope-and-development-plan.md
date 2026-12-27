# Kingdom Plugin — Round 0 scope and development plan (draft)

**Status: DRAFT FOR THOR'S REVIEW · 27 December 2026 · Priority 4**

Round 0 defines the complete Kingdom Plugin product boundaries and the first buildable foundation. It is not authorization to implement or install anything. Research, planning and draft approval remain separate gates. The proposal preserves Thor's goal: one cohesive Minecraft server plugin for mining, farming, fishing, banking, trading, storage, land and kingdoms.

# 1. Mission and design principles

- One installable plugin, one in-game identity, one consistent player experience, one coherent game economy. Internally, independent modules share common services rather than duplicating inventories, currencies and permissions.

- Preserve ordinary survival play wherever possible. Players should be able to join with a normal Java Edition client, without installing a bespoke client mod. Whether the server is literally stock vanilla is still an owner decision.

- Build original features. Pyro and Towny are references for functionality and player experience, not source or assets to copy.

- Start single-server and local-data-first; multi-server federation, live purchases and external services are later, separately reviewed decisions.

- One transaction at a time; complete and test the actual function before reporting closure. Record blocked dependencies and continue only on independent, approved work.

# 2. Verified starting point

The [owner's original concept note](https://github.com/Thorthedefender/Kingdom-Plugin/blob/5754297a7d9c23ab6f9bebb85611a0239bc3a376/docs/planning.md) identifies the seven core domains and Pyro/Towny inspirations. The current [pre-development plan](https://github.com/Thorthedefender/Kingdom-Plugin/blob/lfc-dot-kingdom-dev/docs/lfc-dot-draft-development-plan.md) records research approval. The only existing branch content is the two planning documents. No code, plugin descriptor, build system, automated tests, licensed third-party assets or server installation have been verified.

Dev branch: `lfc-dot-kingdom-dev` at `09452a4`. Main: `5754297`. All future authorized work stays on the existing dedicated branch. No new branches, PRs or Actions by default.

# 3. Round 0 — research, scope and design transactions

**K-R0-R01 — Original requirements.** Recover the owner's Minecraft discussions, confirm the purpose and legacy plugin references, and determine whether RKFarm source is actually available and owner-approved for reuse. Deliver a source inventory, confirmed requirements and unknowns.

**K-R0-R02 — Platform compatibility.** Record exact edition, server software, game build, Java runtime, plugin API and existing plugins. Compare standard server options, including whether the existing host can support plugin binaries without a client mod. Deliver a compatibility matrix and recommended platform.

**K-R0-R03 — Gameplay research.** Compare mining, farming, fishing, economy, storage, trading and claims systems using primary plugin documentation and public feedback. Record common usability, balance, performance and migration concerns. No copying premium assets or source.

**K-R0-R04 — Scope selection.** Recommend a cohesive first milestone, identify features that belong later, and document dependencies and unresolved owner decisions. Deliver a cited research packet. **Gate R: owner accepts research before planning.**

**K-R0-P01 — Modular architecture.** Define domain boundaries: shared core, item/skill catalog, gathering, economy/ledger, secure storage, trade, claims, kingdom membership, UI/help and administration. Define ownership of each record and interaction across domains.

**K-R0-P02 — Progression and economy.** Draft currencies, earning/sink policy, progression, recipes, rewards, storage capacity and transfer semantics. Establish a single game economy with no real-money rails. Demonstrate a sample player journey and a simple balance worksheet.

**K-R0-P03 — Permissions and world policy.** Define ordinary player, kingdom member, leadership and admin roles; claim permissions and world-specific rules. Document defaults for wilderness and shared land, opt-in rules and owner review of irreversible changes.

**K-R0-P04 — Persistence and integrity.** Define stable player/world IDs, versioned local store, migration policy, immutable transaction records, restart continuity, backups, and reconciliation of item/balance operations. Decide how disabled modules and incompatible saves behave.

**K-R0-P05 — Testing and phase plan.** Establish an isolated test world, synthetic players, measurable performance targets relative to the base server, build/packaging standards, acceptance scenarios and rollback requirements. **Gate P: owner approves the versioned plan before detailed design.**

**K-R0-D01 — Command/menu and player experience draft.** Produce proposed command tree, inventory-menu wireframes, guidebook pages and accessible text alternatives; test usability on paper before coding. The existing RKFarm menu concept is relevant but source and compatibility are unverified.

**K-R0-D02 — Data and interaction contracts.** Draw lifecycle diagrams for farm harvest, item transfer, virtual payment, storage deposit, claim creation and role changes. Define expected terms, outputs, denial cases and recovery paths, not runnable implementations.

**K-R0-D03 — Acceptance specification.** Define executable test cases for each future module (success, invalid input, failed atomic action, restart, concurrent use, permission denial and disabled module). Draft resource use budget and rollback test plan.

**K-R0-D04 — Implementation queue.** Produce ordered transaction IDs, dependencies, expected artifacts, acceptance gates and blocker register. **Gate D: owner reviews final design and explicitly authorizes foundation implementation.**

# 4. Proposed full product scope

## Core platform

- Plugin lifecycle, module registry and enable/disable configuration, player/world identity, versioned data, logging, diagnostics, permissions and administration.

- One `/kingdom` entry point with context-aware menus, commands, documentation, readable errors and optional module-specific shortcuts.

## Gathering and production

- Mining: configurable ore/resource progression, skill milestones, tools and recipes, optional custom rewards.

- Farming: seed and soil catalog, plant/growth/harvest cycle, fertilizer, sprinklers/spreaders, storage and crop sales. R0 should compare the familiar RKFarm workflow with a fresh standalone design.

- Fishing: fish catalog, location and season rules, catches, progression, rewards and processing. Keep normal fishing available by configuration.

- Shared item registry, recipe catalog, progression and balance model. Avoid separate competing currencies or parallel item definitions for each module.

## Economy and inventory

- Virtual bank: player and kingdom accounts, deposits, withdrawals, transfers, balances and receipts; no real-world finance.

- Trading: direct player trade, shops/market listings, explicit confirmation, cancellation and inventory conservation.

- Storage: personal and kingdom-owned containers, capacity, access rules, deposit/withdraw, audit history and recovery. Never make items disappear silently.

## Land and kingdoms

- Claim ownership, chunk/area membership, permissions, trust lists, limits, boundary indicators and configurable wilderness behavior.

- Kingdom creation, membership, roles, invitations, treasuries, shared land and storage; optional diplomacy and shared projects in later milestones.

- Destructive transfers/disbanding require clear preview and appropriate in-game authority. No default land destruction or involuntary forfeiture.

## Operations and quality

- Admin tooling for configuration, moderation support, player support, diagnostics, backups/restore and migration review; clearly separate ordinary players from admin functions.

- In-game editable help/guidebook, localization-ready strings, keyboard-friendly basic commands, and no mandatory resource pack unless the owner later chooses one.

# 5. Initial implementation after all R0 gates (proposed, locked)

**R1 — Foundation, v0.1.0 candidate.** A reproducible locally built plugin that loads/unloads cleanly on the owner-approved server, exposes a real status/help command, respects permissions, has explicit module enable/disable behavior, uses versioned persistent state, and can restart without data loss. All unimplemented modules are visibly unavailable.

**R2 — Farming-first playable slice.** A player selects a valid seed, plants in permitted soil, grows and harvests once, obtains the configured reward, and can restart safely. Test ordinary unmodified crops as well. Expand into soil, upgrades and irrigation only after the complete vertical slice works.

**R3 — Mining and fishing.** Extend the shared items/progression service with one working activity per module; then expand resource tiers and configurable balance.

**R4 — Economy, banking, trade and storage.** Introduce the virtual ledger and controlled item transfer, then connect gathered goods to a functional local marketplace.

**R5 — Land, claims and kingdoms.** Add scoped ownership, member roles, shared storage/treasury and permissions; integrate gathering and trade with agreed land policy.

**R6 — Full integration and alpha readiness.** Real vanilla-client playthrough, admin and player guides, load and restart tests, upgrade/rollback rehearsal, owner review and an approved server test. Subsequent features and public release remain subject to scope and approval.

These round numbers are provisional. The R0 scope and exact later transaction map require owner approval.

# 6. Initial research findings and platform recommendation

- **Paper** is the leading candidate if the aim is normal Java clients with a plugin-capable server. It provides documented lifecycle, commands, event and permission APIs. Its own documentation warns that server behavior is not identical to stock vanilla, so validate the owner's required farms, redstone and survival mechanics rather than promising exact parity. [Paper development guide](https://docs.papermc.io/paper/dev/how-do-plugins-work/) · [Vanilla-like experience](https://docs.papermc.io/paper/vanilla/) · [Java/server setup](https://docs.papermc.io/paper/getting-started/).

- **Stock Mojang server** is the alternative if literally unmodified server software is mandatory. Ordinary plugin jars are not supported there; a datapack-oriented approach would need a reduced or substantially different scope. Research other server-side mod approaches if necessary. The exact existing host/version is unknown, and a migration is not approved.

- **Towny** demonstrates why resident, settlement and nation relationships should be modeled coherently instead of separate permission systems. [Towny project portal](https://townyadvanced.github.io/).

- **PyroFishing and PyroMining** demonstrate deeper gathering progression through custom catch/resource content and skill or upgrade systems. Kingdom should use its own unified progression and reward loop so mining, farming and fishing feel like parts of one game. [PyroFishing concepts](https://pyrotempus.gitbook.io/pyro-plugins/pyrofishingpro/features/fishing-level) · [PyroMining overview](https://pyrotempus.gitbook.io/pyro-plugins/pyromining/splash-page).

These are initial research anchors, not a completed comparative research report. Public feedback, current platform compatibility, licenses, balance and the exact owner server still need R-phase verification.

# 7. Decisions and R0 exit criteria

**Recommended decisions:** Java Edition; single-server first; one modular plugin JAR; normal unmodified client; local persistence; optional enhanced features leave vanilla survival behavior intact where feasible; farming-first vertical slice after foundation. Exact API/runtime, storage engine and balance values remain decisions for the R/P gates, not assumptions.

**Owner questions:**

- Does 'vanilla' mean unmodified clients, or must the dedicated server also be stock Mojang software?

- What exact server distribution, game version and Java version are in use? Is RexKraft the target or a separate test environment?

- Is the existing RKFarm code available for review and possible adaptation, or should Kingdom build its own farming system?

- Which worlds and claim rules should govern the first test? Do you prefer farming first, or another activity?

R0 is complete only when research evidence, decisions, complete scope, design package, test/rollback plan and sequenced deliverables are accepted. No implementation, source publication, server installation, changes to production data, CI or monetization may be inferred from approving this draft. A blocked item remains documented, not closed. No other projects are resumed by this draft.
