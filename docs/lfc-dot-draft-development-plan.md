# Kingdom Plugin — draft development plan

**Priority 4 · Owner approved pre-development gate sequence · December 25, 2026**

## Vision

One Minecraft server plugin covering mining, farming, fishing, banking, trading, storage, land/claims and related kingdom management. The original concept references Pyro and Towny as inspiration, not code or assets to copy. See [the original planning note](planning.md). The result should feel cohesive in game rather than a set of incompatible plugins.

## Starting point and decisions

Repository baseline `5754297a7d9c23ab6f9bebb85611a0239bc3a376` contains the owner's concept note only. No implementation, build system, tests, game-server access or deployment is established. All assistant work belongs to `lfc-dot-kingdom-dev`; main remains unchanged.

The phrase “vanilla Minecraft server” is a requirement to clarify: a stock server does not load ordinary plugin binaries. Determine the exact server edition, version, permitted server distribution/plugin API, Java version, existing plugin compatibility, dependencies/licensing, and whether existing owner-authored farming work can be reused. Preserve vanilla gameplay where intended. Do not choose a platform or modify an actual server before the owner decides.

## Mandatory pre-development gates

**No implementation begins before all three phases have been completed, documented, and separately reviewed by the owner.** The original concept is preserved; implementation phases below are preliminary candidates, not accepted scope.

### R — Research phase (OPEN — owner approved to proceed)

Owner approval recorded December 25, 2026. Research only; later phase gates remain locked. No research deliverable is implied complete.

- Recover original project discussions and compare the repository concept with owner-authored examples. Identify exact server edition/version, compatible plugin APIs, Java/build tools, ownership/licensing and existing server constraints. Confirm whether “vanilla” means client gameplay compatibility or a server without a plugin loader.
- Research how relevant server plugins and player communities approach gathering, farming, fishing, economy, trade, storage, claims and kingdoms. Compare official docs, public player/admin feedback, feature gaps, usability, balancing, compatibility, accessibility and performance. Do not copy protected code/assets or assume access to existing servers.
- Inventory any existing owner-authored plugin materials only when accessible and authorized. Separate source evidence from recommendations and unverified assumptions.
- Deliver: cited research report, comparison of concrete alternatives, compatibility matrix, owner questions, and recommended scope boundaries. Research approval is the gate into planning, not implementation.

### P — Planning phase (LOCKED pending R)

Use the approved findings to define platform choice, intended gameplay loop, module boundaries and interfaces, in-game economy/permission model, persistence/upgrade strategy, test fixtures, development phases, dependency order, acceptance criteria and non-goals. Compare simple farming-first and alternative first vertical slices, tradeoffs and prerequisites. Deliver a versioned project plan and scope/risk register for owner approval.

### D — Draft phase (LOCKED pending P)

Prepare the actual draft design package: module diagrams, event/data model, proposed configuration and command/menu mockups, sample non-runnable contracts, progression and balance design, test/rollback plan, and implementation transaction/slice breakdown. Review examples with the owner before any production-quality coding, server installation or data changes. Deliver the complete draft specification and obtain explicit approval to start implementation.

## Candidate implementation sequence (LOCKED pending draft approval)

1. **Foundation v0.1.0.** Select the confirmed platform, establish modular project layout, deterministic build, plugin descriptor, configuration, permissions, lifecycle and local test fixtures. Implement a simple status command and help, and prove load/unload and config validation on an isolated compatible server.
2. **First playable vertical slice: farming.** Define crop/soil/sprinkler/fertilizer concepts with balanced fictional game items. Inventory and recipe rules, planted/grown/harvested lifecycle, ownership, permissions and restart persistence. Verify legitimate outcomes, duplicate-event prevention, disabled modules and restart without item loss. No monetization or real-world financial transactions.
3. **Gathering and economy.** Add mining and fishing through shared item/skill concepts. Introduce in-game accounts, trade and storage with deterministic inventory conservation, transaction records, clear limits and administrative review. Test failures and concurrent actions with synthetic players.
4. **Land and community.** Add land claim/ownership, kingdom roles, access policies and clear conflict rules. Test permitted/denied actions, transfer/disband preview and owner-approved administrative changes. Protect established claims and resources across migrations.
5. **Product polish.** In-game menus, accessible text help, configurable balancing, clear player error messages; server admin guide, backup/restore, safe schema migration and rollback. Preserve data during upgrades. Integrate the components through shared contracts and scoped persistent data, not independent monoliths.

## Acceptance

Each module must have a reproducible local build, a single working in-game use case, negative and restart tests, clear configuration and no changes to unrelated game behavior. Supply versioned artifacts and a tested rollback path before requesting owner approval for a real server test. Do not promise full parity with reference plugins or full functionality from a scaffold. No deployment, external plugin installation, GitHub Actions or destructive changes without separate approval.

## Owner decisions before implementation

Confirm the exact Minecraft edition/server/API and version; whether the owner wants single-server or multi-server play; intended economy, interaction and land-claim rules; whether to adapt owner-authored farming code; and the first gameplay module. The farming-first sequence is a preliminary recommendation, not approved scope. Research, planning and draft gates must be completed before implementation.
