# K-R0-R03 — Gameplay reference research and design lessons

**Research draft, 30 December 2026.** The purpose is to compare established
gameplay patterns for Kingdom's seven original domains, not to reproduce
commercial code, art, recipes or proprietary progression. No referenced
plugin has been acquired, installed or benchmarked. Supported versions,
licenses and runtime compatibility of other plugins are not inferred from
their features.

## Comparative findings

| Domain | Reference observation | Kingdom's proposed lesson |
|---|---|---|
| Mining | [PyroMining overview](https://pyrotempus.gitbook.io/pyro-plugins/pyromining/splash-page) shows layered mining rewards and enhancements. Its [vessels description](https://pyrotempus.gitbook.io/pyro-plugins/pyromining/features/vessels) differentiates naturally occurring ore from player-placed material. | Recognize legitimate resource acquisition as a distinct gameplay event; keep normal resource drops and avoid awarding the same progression twice. Begin with one resource path, later deepen it. |
| Farming | [AuraSkills sources](https://wiki.aurelium.dev/auraskills/sources) separates gameplay XP sources from the skill model, while its [skills](https://wiki.aurelium.dev/auraskills/skills/) can be enabled independently. Thor's RKFarm menu already reflects seeds, farmland, irrigation and fertilizer. | Treat crop type, soil, growth stage and harvest as explicit state. A shared progression service means crop upgrades and mining/fishing rewards can coexist without competing level systems. Do not assume RKFarm source or reuse rights. |
| Fishing | [PyroFishing basics](https://pyrotempus.gitbook.io/pyro-plugins/pyrofishingpro/features/fishing-level) documents catches tied to a catalog and progression. [Skills](https://pyrotempus.gitbook.io/pyro-plugins/pyrofishingpro/features/skills) illustrates diminishing returns on upgrades. | Start with one optional catch collection and predictable progression; show conditions and next unlock. More elaborate crafting, rarity and upgrades should follow a complete basic loop. |
| Banking | The [official Towny guide](https://github.com/TownyAdvanced/Towny/wiki/How-Towny-Works) describes local group treasuries, restricted withdrawals, records and recurring costs. | One fictional currency and ledger across personal and kingdom accounts, with separate ownership and permission; receipts and balances visible to authorized players. No real currency, cash-out or financial service. |
| Trading | [QuickShop-Hikari project readme](https://github.com/QuickShop-Community/QuickShop-Hikari/blob/hikari/README.md) describes chest-based shops and accounting for failed operations. Its [history documentation](https://github.com/QuickShop-Community/QuickShop-Hikari-Documents/blob/master/docs/modules/shops/shop-history.md) describes item-level transaction history. | Prefer simple price/quantity/stock review and explicit confirmation. One atomic result governs items and virtual balance; clear failure messages and accessible history rather than hidden intermediate transactions. |
| Storage | [PlayerVaults project description](https://github.com/Epicc78/PlayerVaults) illustrates virtual personal containers that persist between sessions. | Distinguish personal and kingdom containers, finite capacity, owner permissions, successful deposit/withdrawal, and restart continuity. Any future capacity reduction must preserve existing items and require review. |
| Land and kingdoms | [Towny Advanced's portal](https://townyadvanced.github.io/) describes the hierarchy of residents, towns and nations. Its guide separates build, break and interaction permissions, group membership, claim boundaries and costs. | Model player/claim/kingdom ownership once. All activities consult the same land policy; claim changes must show implications and not automatically destroy land or confiscate goods. Introduce diplomacy/upkeep later, after owner policy review. |

For additional leveling UX, [AuraSkills menus](https://wiki.aurelium.dev/auraskills/menus)
show progression and sources in inventories. Kingdom should expose one
consistent menu tree with a clear text-command alternative and show
why the next activity is unavailable. Avoid copying menu layouts or
balancing constants from existing products.

## Public feedback and reliability signals

These individual reports are examples of requirements to test, not an
estimate of how common a problem is:

- [AuraSkills issue 481](https://github.com/Archy-X/AuraSkills/issues/481)
  describes a player's intermittent farming XP feedback. The maintainer's
  response suggests a policy interaction as a possible explanation.
  **Kingdom implication:** distinguish an ineligible action, pending
  progress and a display refresh, and explain reasons without reducing
  server safeguards.
- [AuraSkills issue 479](https://github.com/Archy-X/AuraSkills/issues/479)
  describes an incompatibility with another plugin's use of a disabled
  skill. The maintainer identified that cause. **Kingdom implication:**
  a disabled module should have defined read behavior and reject new
  activity mutations cleanly, including at module boundaries.
- [QuickShop release discussion 1560](https://github.com/QuickShop-Community/QuickShop-Hikari/discussions/1560)
  records historical storage/GUI corrections associated with chunk
  boundaries and restart. **Kingdom implication:** verify cross-chunk
  inventory continuity and reopening history after a server restart.
  A successful first display does not establish persisted data integrity.

Documentation describes intended functions, not performance on Thor's
host. No actual comparative benchmark was run. Build and measure on a
separate approved test world before adopting any performance budget.

## Research recommendations for a cohesive first product

1. One identity and stable catalog of resources, skills and recipes. A
   player learns one vocabulary across digging, growing and fishing.
2. Keep completion of a normal survival activity and reward eligibility
   distinct. A canceled or disallowed activity must not earn progression.
   Separately account for legitimate base game rewards and Kingdom rewards.
3. Begin with one vertical farming slice: select seed, plant in permitted
   soil, observe growth, harvest, record one reward, reopen after restart.
   A simple existing-crop case should still work without special
   Kingdom progression.
4. Add shared storage and fictional accounting before expanding specialized
   economies. Use transparent costs and sinks; avoid multiplying separate
   rewards from each module without a combined balance review. Observe
   how quickly ordinary players earn virtual coins and how much is spent,
   rather than copying competitors' numbers.
5. Add land/kingdom rules through a shared policy boundary. No automatic
   confiscation, destructive town removal, or paid privilege in the first
   pilot. Optional upkeep, grace periods and diplomacy require explicit
   owner decisions.

The intended later acceptance matrix should include normal play,
full capacity, unavailable item/skill, invalid or canceled interaction,
two players acting simultaneously, reload/restart, world boundary and
scope denial. Test base-game behavior alongside enabled and disabled
modules. Storage and fictional currency must reconcile before and after
each completed action or failure. Versioned saves, backup and a documented
recovery plan precede an upgrade; test in a disposable copy, never first
on the live world.

## Research gate status

K-R0-R03 comparative public evidence prepared; K-R0-R02 actual target
compatibility remains unresolved. The scope choice, progression values,
claim policy, test-world selection and whether existing RKFarm material
can be reused remain Thor's decisions. Research alone is not Gate R
acceptance, the planning gate or the implementation gate. No game source,
assets, plugin jars, dependencies, game world, server state, CI or code
were changed by this research.
