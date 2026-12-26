# Kingdom Plugin — draft development plan

**Priority 4 · Draft for owner review · December 25, 2026**

## Vision

One Minecraft server plugin covering mining, farming, fishing, banking, trading, storage, land/claims and related kingdom management. The original concept references Pyro and Towny as inspiration, not code or assets to copy. See [the original planning note](planning.md). The result should feel cohesive in game rather than a set of incompatible plugins.

## Starting point and decisions

Repository baseline `5754297a7d9c23ab6f9bebb85611a0239bc3a376` contains the owner's concept note only. No implementation, build system, tests, game-server access or deployment is established. All assistant work belongs to `lfc-dot-kingdom-dev`; main remains unchanged.

The phrase “vanilla Minecraft server” is a requirement to clarify: a stock server does not load ordinary plugin binaries. Determine the exact server edition, version, permitted server distribution/plugin API, Java version, existing plugin compatibility, dependencies/licensing, and whether existing owner-authored farming work can be reused. Preserve vanilla gameplay where intended. Do not choose a platform or modify an actual server before the owner decides.

## Proposed build sequence

1. **Foundation v0.1.0.** Select the confirmed platform, establish modular project layout, deterministic build, plugin descriptor, configuration, permissions, lifecycle and local test fixtures. Implement a simple status command and help, and prove load/unload and config validation on an isolated compatible server.
2. **First playable vertical slice: farming.** Define crop/soil/sprinkler/fertilizer concepts with balanced fictional game items. Inventory and recipe rules, planted/grown/harvested lifecycle, ownership, permissions and restart persistence. Verify legitimate outcomes, duplicate-event prevention, disabled modules and restart without item loss. No monetization or real-world financial transactions.
3. **Gathering and economy.** Add mining and fishing through shared item/skill concepts. Introduce in-game accounts, trade and storage with deterministic inventory conservation, transaction records, clear limits and administrative review. Test failures and concurrent actions with synthetic players.
4. **Land and community.** Add land claim/ownership, kingdom roles, access policies and clear conflict rules. Test permitted/denied actions, transfer/disband preview and owner-approved administrative changes. Protect established claims and resources across migrations.
5. **Product polish.** In-game menus, accessible text help, configurable balancing, clear player error messages; server admin guide, backup/restore, safe schema migration and rollback. Preserve data during upgrades. Integrate the components through shared contracts and scoped persistent data, not independent monoliths.

## Acceptance

Each module must have a reproducible local build, a single working in-game use case, negative and restart tests, clear configuration and no changes to unrelated game behavior. Supply versioned artifacts and a tested rollback path before requesting owner approval for a real server test. Do not promise full parity with reference plugins or full functionality from a scaffold. No deployment, external plugin installation, GitHub Actions or destructive changes without separate approval.

## Owner decisions before implementation

Confirm the exact Minecraft edition/server/API and version; whether the owner wants single-server or multi-server play; intended economy, interaction and land-claim rules; whether to adapt owner-authored farming code; and the first gameplay module. The farming-first sequence is a recommendation, not approved scope.
