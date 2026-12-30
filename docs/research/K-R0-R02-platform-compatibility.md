# K-R0-R02 — Server platform and Java compatibility research

**Research evidence, 30 December 2026.** This is the platform investigation
for Kingdom Plugin Round 0. It is not a platform selection, server migration,
build authorization or completed R0 research gate.

## What the owner has actually established

The [original concept](../planning.md) says that Kingdom should be one
plugin for a vanilla Minecraft server. In separate RKFarm discussions,
Thor reported Minecraft Java 26.3, but the server distribution, exact build
and Java runtime were not established. Those are distinct version numbers.
The current repository has three planning documents and no code, plugin
descriptor, dependencies, tests or release. No existing server was accessed.

## Platform comparison

| Platform | Fit | Conditions |
|---|---|---|
| Stock Mojang Java server | Literal vanilla server and ordinary clients; not a Bukkit/Paper plugin host | If this is mandatory, redesign as a data-pack/commands-oriented product and separately review scope limitations; do not assume native plugin features are available. |
| Paper | Leading candidate for one coherent server-side Java plugin and unmodified clients | Match the exact game and API version. Confirm survival behavior, existing plugins and disposable-world acceptance before selection. |
| Spigot/CraftBukkit | Alternative for a host already using the Bukkit API | Establish its exact supported version first; avoid Paper-exclusive APIs if both platforms are required. |
| Folia | Later candidate only where genuine scale justifies it | Requires deliberate region-aware scheduling design and tests, not simply a compatibility flag. |
| Fabric/Forge | Separate mod architecture rather than a Paper plugin target | Do not assume a Paper JAR can run there. Client mod requirements depend on the selected implementation. |

The version reported by Thor is technically plausible: Mojang's official
[Java Edition 26.3 release notes](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3)
exist, and Paper's [26.3 announcement](https://papermc.io/news/26-3/)
confirms support for that game release. The current
[Paper download catalogue](https://papermc.io/downloads/paper) showed
26.3 build 278 and the [versioned API reference](https://jd.papermc.io/paper/26.3/overview-tree.html)
identifies paper-api 26.3.build.278-stable. This is an observed research
candidate, not evidence of the build running on RexKraft or an instruction
to install it. Reverify the actual approved build and its provenance when
the owner chooses the target.

Paper's [runtime requirements](https://docs.papermc.io/paper/getting-started/#requirements)
list Java 25 for Paper versions 26.1 and later; Java 21 is recommended for
the older 1.20–1.21.11 range. Thus a 26.3 Paper candidate should be planned
around Java 25, not a presumed Java 21 runtime. The actual server Java
version is still unknown.

The [plugin descriptor reference](https://docs.papermc.io/paper/dev/plugin-yml/#api-version)
explains that older server versions reject a plugin that declares a newer
API version. Consequently the exact target API is a required build input;
a current documentation example for 26.4.1 is not a compatible default
for a 26.3 target. The [Paper development setup](https://docs.papermc.io/paper/dev/project-setup/)
describes standard Java build systems. We recommend a pinned toolchain and
exact API dependency selected only after platform approval. Do not use
dynamic newest-version dependency resolution.

Paper explicitly [documents differences from stock vanilla](https://docs.papermc.io/paper/vanilla/).
For Kingdom, test familiar farming, redstone, hoppers, fishing, mining,
world transitions and inventory behavior in an isolated world before
claiming that the playing experience is unchanged. Do not disable
safety or stability protections to force parity.

The [Spigot overview](https://www.spigotmc.org/wiki/about-spigotmc/)
describes its Bukkit-compatible modified server and the
[Spigot BuildTools documentation](https://www.spigotmc.org/wiki/buildtools/)
provides version-specific build information. Paper's
[Folia support guidance](https://docs.papermc.io/paper/dev/folia-support/)
requires explicit architecture work for region-aware scheduling.
Its [migration documentation](https://docs.papermc.io/paper/migration/)
distinguishes Paper plugins from Fabric/Forge mods. These are constraint
comparisons, not installation instructions.

## Owner decision and evidence intake

Before choosing an actual build, collect only the following nonsecret
observations from Thor's existing server or a designated isolated test
instance, with his authorization:

- Is vanilla intended to mean the actual Mojang server, or normal
  unmodified players connecting to a plugin-capable server?
- Is the target RexKraft or a separate test world?
- Exact game release and server distribution/build as shown by the
  server version/about output; exact Java runtime version from its
  own runtime context, not the unrelated host shell.
- Installed plugin names and versions, whether the host supports the
  selected plugin format, and the existing world/storage backup boundary.
- Confirm whether the prior RKFarm source can be reviewed separately;
  its observed in-game use does not establish code access or reuse rights.

Do not request credentials, full configuration dumps or player data.
If the answer is Paper 26.3, select the exact approved Paper and Java 25
builds for a disposable local test world. If it is stock Mojang, return
to scope review rather than promise one Bukkit plugin. If already
Spigot/Folia/Fabric/Forge, re-evaluate platform-specific dependencies
before authoring anything.

## R0 recommendation

Keep the initial architecture platform-neutral at the domain level,
with one explicit approved server adapter at the boundary. Prefer
documented public APIs over Minecraft internals. Start with ordinary
Java clients and a plugin-capable server only if Thor confirms that this
matches his meaning of vanilla.

K-R0-R02 public evidence is prepared; actual target compatibility remains
held on owner observations. K-R0-R01 requirements and K-R0-R03 detailed
gameplay research remain separate. Gate R, P and D are not passed.
No dependencies, files on the actual server, game worlds, code, builds,
installation, Actions or deployment were changed.
