# Combat Behaviour Enhancement (CBE)

Combat Behaviour Enhancement (CBE) is a standalone CBA mod for Arma 3 that makes AI aggressive, dynamic and
tactically sound. Its work stays bounded and locality-aware, and it always yields to Zeus and to
mission-authored orders.

Current builds are under development. The descriptions below state intended behaviour;
packaging and static validation do not establish physical acceptance. See the
[implementation progress](IMPLEMENTATION-PROGRESS) for recorded outcomes and pending tests.

## Get started

1. Load **Arma 3 2.18+**, **CBA_A3** and Combat Behaviour Enhancement (CBE) on the server and every client. ZEN is optional.
2. Open **CBA Addon Options** and review the Combat Behaviour Enhancement (CBE) pages: **General**, **Skills**,
   **Infantry**, **Coordination**, **Vehicles**, **Convoys**, **Aircraft** and **Support and civilians**.
   On each page the enable switches come first, then the tuning controls.
3. Play. Missions do not copy files or run an initialization script, because the addon registers its
   functions, settings and runtime entry points when it loads.

Every option, default and range is listed in the [settings reference](SETTINGS-REFERENCE).

## Find the right page

| I want to… | Read |
| --- | --- |
| Understand what the mod does and what it leaves to other systems | [Overview](Overview) |
| Make AI squads fight, move and support each other | [CBE Cortex](Smart-AI-Pass) |
| Tune AI skill, spotting and day/night behaviour | [Waldo's AI Tuning](Waldos-AI-Tweak) |
| Look up a CBA setting, its default or range | [Settings reference](SETTINGS-REFERENCE) |
| Give Zeus convoy orders or hand a unit to another system | [Overview](Overview#authority-and-zeus) and [CBE Cortex: orders](Smart-AI-Pass#orders) |
| Integrate a mission system with CBE | [Standalone boundary](EXTRACTION-BOUNDARY) and [addon lifecycle](ADDON-LIFECYCLE) |
| Migrate scripts from `Waldo_*` names | [API migration](API-MIGRATION) |
| Build, test or release the mod | [Mod build, testing and architecture](MODDING-AND-OPERATIONS) |
| See what is implemented and what still needs live acceptance | [Implementation progress](IMPLEMENTATION-PROGRESS) and [delivery goal](DELIVERY-GOAL) |

## How CBE behaves in multiplayer

- The server owns public settings and cross-group decisions, and replays them in order for JIP clients.
- The machine that owns a unit, group or vehicle runs its physical behaviour, including on headless clients.
- When Zeus directly selects, edits or gives waypoints to a unit, that interrupts Cortex control. CBE
  restores only the state it changed.
- Other systems take ownership through the public `Waldo_AI_ExternalControl` and
  `Waldo_AI_PrecisionExclude` flags.

## Status

Static and package validation runs on every change. Aircraft, convoy, CQB, performance and
multiplayer locality behaviour still need dedicated-server/client audit runs, and a passed static
check is not live acceptance. [Implementation progress](IMPLEMENTATION-PROGRESS) lists current
evidence and outstanding retests.

## Contributing

Read the [contribution and documentation requirements](https://github.com/AdamWaldie/CombatBehaviourEnhancement/blob/main/CONTRIBUTING.md). This wiki is
generated from the repository's `docs/` folder, so change the documentation there.
