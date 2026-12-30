# K-R0-R01 — Original requirements and provenance

**Research checkpoint · 30 December 2026 · PARTIAL, pending owner decisions**

This is a research traceability record, not an implementation specification. It supplements the Round 0 draft and R02/R03 dossiers. The original concept is preserved without changes.

## Public baseline and requirement map

Source: [owner concept note, exact original commit](https://github.com/Thorthedefender/Kingdom-Plugin/blob/5754297a7d9c23ab6f9bebb85611a0239bc3a376/docs/planning.md), Git blob `c8d8916c1d07bdc0fedad1c50ed64e260ae205f4`. The repository's main tree contains only this note. The author wants a single plugin with multiple parts, for a vanilla Minecraft server, with Pyro and Towny as example plugins. The seven domains are explicit; no detailed mechanics or version/API selection is specified.

| Requirement | Owner concept | Design implication (proposed, not yet adopted) |
|---|---|---|
| K-V01 | One plugin | One installable product and unified UX; internally modular domain boundaries. |
| K-V02 | Vanilla Minecraft server | Clarify literal stock server versus ordinary unmodified clients; platform choice remains open. |
| K-V03 | Mining, farming, fishing | Shared item/progression vocabulary instead of independent incompatible catalogs. |
| K-V04 | Banking and trading | One fictional game economy; transfers and inventory conservation; no real-money rails in R0. |
| K-V05 | Storage | Personal and shared storage with persistent identity and explicit capacity and permissions. |
| K-V06 | Land/claim owning | Shared ownership model; prevent unexpected removal or loss of player property. |
| K-V07 | Pyro and Towny examples | Comparative functionality reference only; original design, independently verified licensing for any later reuse. |

The [Round 0 scope draft](../round-0-scope-and-development-plan.md) expands these concepts into proposed rounds, not confirmed additional requirements. In particular, kingdom roles, commands, farming-first sequencing, virtual ledger semantics, and storage engine remain design choices. The source's open-ended list is not blanket authorization for unlisted features.

## Source and reuse boundary

- Current Kingdom branch contains research and planning documents only; no plugin implementation, build descriptor or runtime evidence.
- The existing draft identifies RKFarm as a potentially relevant farming workflow. The underlying farming plugin source and permissions for reuse have not been verified. A companion guidebook or screenshots are not evidence of access to its underlying implementation. Do not infer that a separate existing plugin can be migrated, replaced, or incorporated.
- Related owner context was reviewed for project relevance. Private conversation contents, attachments, source links and server-specific information are deliberately excluded from this public repository. No private material is needed to preserve the public requirement map.
- [R02 platform review](K-R0-R02-platform-compatibility.md) supplies conditional compatibility research, not a confirmed target server build.
- [R03 gameplay review](K-R0-R03-gameplay-reference-research.md) supplies original-design comparison and acceptance concerns, not copied behavior or code.

## Unresolved decisions and gate evidence

| Decision | Evidence needed | Consequence while pending |
|---|---|---|
| K-D01 Server target and meaning of vanilla | Owner's intended target, exact software/version/runtime | No server API or binary committed to the design. |
| K-D02 Existing plugin reference | Owner-selected source or permissible behavioral reference; explicit reuse scope and relevant license | Independent design only; no import, modification or replacement. |
| K-D03 First playable domain | Owner accepts farming-first or names another priority | Do not treat proposed R2 order as mandated. |
| K-D04 Shared progression and economy | Owner-approved gameplay goals and ordinary survival expectations | No final mechanics, currency rates, or reward tables. |
| K-D05 Ownership and existing world compatibility | Owner-selected test world and claim/ownership policy | No existing world migration, destructive behavior, or installation. |

**R01 remains partial**: the public original concept has been reconciled; original source completeness, target server identity and reuse decisions are unresolved. The R02/R03 dossiers remain usable research. R04 may assemble a research-review packet when appropriate; Gate R requires owner acceptance before planning. Gates P/D still precede implementation. No source code, engine, live server, private data, workflow or deployment changes were made.
