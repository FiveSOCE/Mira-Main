# Mira Ecosystem — Version Compatibility Tracker

Checkpoint: **27 November 2026**, FiveSOCE Mira plugin suite. **20 plugin repositories now have both version-named build assets.**

## Rules for the compatibility rollout

- Maintain source for **Paper 1.18.2 / Java 17** separately from the modern build.
- Release names: `Plugin_1.18.2.jar` and a specific, **actually verified** modern compatibility range, currently `Plugin_1.21.11-26.2.jar`.
- Each plugin README must describe its mechanics, true hard/soft dependencies, commands, permissions and direct verified JAR assets.
- CI must compile, inspect `plugin.yml`, validate Java bytecode and publish on success; verify the GitHub release asset afterwards.
- **Compilation does not establish runtime compatibility or 1:1 feature parity.** Real server tests and cross-plugin integration checks remain required.
- **Paper 1.19–1.21.10 remain unverified.** The modern artifacts above do not presently certify that full intermediate range.
- A single JAR filename is not a guarantee of the full version range. Do not advertise unsupported intermediate versions.
- "Standalone JAR" means a separate installable artifact, **not necessarily dependency-free**. Dependencies (e.g. Vault, MiraCore, MiraBackpacks) must remain documented.
- Don't mark a repository complete without successful, verified versioned assets; don't mark production support without runtime tests.

## Status and direct assets

| Repository | Status | Paper 1.18.2 | Modern 1.21.11–26.2 |
| --- | --- | --- | --- |
| [Mira-Enchants](https://github.com/FiveSOCE/Mira-Enchants) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Enchants/releases/download/dev-1.18.2/MiraEnchantments_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Enchants/releases/download/compat-modern-1.21.11-26.2/MiraEnchantments_1.21.11-26.2.jar) |
| [Mira-core](https://github.com/FiveSOCE/Mira-core) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-core/releases/download/dev-1.18.2/MiraCore_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-core/releases/download/compat-modern-1.21.11-26.2/MiraCore_1.21.11-26.2.jar) |
| [Mira-Spawners](https://github.com/FiveSOCE/Mira-Spawners) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Spawners/releases/download/dev-1.18.2/MiraSpawners_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Spawners/releases/download/compat-modern-1.21.11-26.2/MiraSpawners_1.21.11-26.2.jar) |
| [Mira-Crates](https://github.com/FiveSOCE/Mira-Crates) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Crates/releases/download/dev-1.18.2/MiraCrates_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Crates/releases/download/compat-modern-1.21.11-26.2/MiraCrates_1.21.11-26.2.jar) |
| [Mira-Combat](https://github.com/FiveSOCE/Mira-Combat) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Combat/releases/download/dev-1.18.2/MiraCombat_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Combat/releases/download/compat-modern-1.21.11-26.2/MiraCombat_1.21.11-26.2.jar) |
| [Mira-Tags](https://github.com/FiveSOCE/Mira-Tags) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Tags/releases/download/dev-1.18.2/MiraTags_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Tags/releases/download/compat-modern-1.21.11-26.2/MiraTags_1.21.11-26.2.jar) |
| [Mira-Tab](https://github.com/FiveSOCE/Mira-Tab) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Tab/releases/download/dev-1.18.2/MiraTab_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Tab/releases/download/compat-modern-1.21.11-26.2/MiraTab_1.21.11-26.2.jar) |
| [Mira-Items](https://github.com/FiveSOCE/Mira-Items) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Items/releases/download/dev-1.18.2/MiraItems_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Items/releases/download/compat-modern-1.21.11-26.2/MiraItems_1.21.11-26.2.jar) |
| [Mira-Kits](https://github.com/FiveSOCE/Mira-Kits) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Kits/releases/download/dev-1.18.2/MiraKits_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Kits/releases/download/compat-modern-1.21.11-26.2/MiraKits_1.21.11-26.2.jar) |
| [Mira-Redeem](https://github.com/FiveSOCE/Mira-Redeem) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Redeem/releases/download/dev-1.18.2/MiraRedeem_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Redeem/releases/download/compat-modern-1.21.11-26.2/MiraRedeem_1.21.11-26.2.jar) |
| [Mira-Fly](https://github.com/FiveSOCE/Mira-Fly) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Fly/releases/download/dev-1.18.2/MiraFly_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Fly/releases/download/compat-modern-1.21.11-26.2/MiraFly_1.21.11-26.2.jar) |
| [Mira-AuctionHouse](https://github.com/FiveSOCE/Mira-AuctionHouse) | Not yet ported to 1.18.2 | — | — |
| [Mira-NPC](https://github.com/FiveSOCE/Mira-NPC) | Not yet ported to 1.18.2 | — | — |
| [Mira-shop](https://github.com/FiveSOCE/Mira-shop) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-shop/releases/download/dev-1.18.2/MiraShop_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-shop/releases/download/compat-modern-1.21.11-26.2/MiraShop_1.21.11-26.2.jar) |
| [Mira-Warps](https://github.com/FiveSOCE/Mira-Warps) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Warps/releases/download/dev-1.18.2/MiraWarps_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Warps/releases/download/compat-modern-1.21.11-26.2/MiraWarps_1.21.11-26.2.jar) |
| [Mira-Homes](https://github.com/FiveSOCE/Mira-Homes) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Homes/releases/download/dev-1.18.2/MiraHomes_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Homes/releases/download/compat-modern-1.21.11-26.2/MiraHomes_1.21.11-26.2.jar) |
| [Mira-Withdraw](https://github.com/FiveSOCE/Mira-Withdraw) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Withdraw/releases/download/dev-1.18.2/MiraWithdraw_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Withdraw/releases/download/compat-modern-1.21.11-26.2/MiraWithdraw_1.21.11-26.2.jar) |
| [Mira-Pinata](https://github.com/FiveSOCE/Mira-Pinata) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Pinata/releases/download/dev-1.18.2/MiraPinata_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Pinata/releases/download/compat-modern-1.21.11-26.2/MiraPinata_1.21.11-26.2.jar) |
| [Mira-Factions](https://github.com/FiveSOCE/Mira-Factions) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Factions/releases/download/dev-1.18.2/MiraFactions_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Factions/releases/download/compat-modern-1.21.11-26.2/MiraFactions_1.21.11-26.2.jar) |
| [Mira-Bounties](https://github.com/FiveSOCE/Mira-Bounties) | Not yet ported to 1.18.2 | — | — |
| [Mira-Events](https://github.com/FiveSOCE/Mira-Events) | Not yet ported to 1.18.2 | — | — |
| [Mira-Boosters](https://github.com/FiveSOCE/Mira-Boosters) | Not yet ported to 1.18.2 | — | — |
| [Mira-Seasons](https://github.com/FiveSOCE/Mira-Seasons) | Not yet ported to 1.18.2 | — | — |
| [Mira-Leaderboards](https://github.com/FiveSOCE/Mira-Leaderboards) | Not yet ported to 1.18.2 | — | — |
| [Mira-Playtime](https://github.com/FiveSOCE/Mira-Playtime) | Not yet ported to 1.18.2 | — | — |
| [Mira-Daily](https://github.com/FiveSOCE/Mira-Daily) | Not yet ported to 1.18.2 | — | — |
| [Mira-Punishments](https://github.com/FiveSOCE/Mira-Punishments) | Not yet ported to 1.18.2 | — | — |
| [Mira-Staff](https://github.com/FiveSOCE/Mira-Staff) | Not yet ported to 1.18.2 | — | — |
| [Mira-Reports](https://github.com/FiveSOCE/Mira-Reports) | Not yet ported to 1.18.2 | — | — |
| [Mira-Cosmetics](https://github.com/FiveSOCE/Mira-Cosmetics) | Not yet ported to 1.18.2 | — | — |
| [Mira-Backpacks](https://github.com/FiveSOCE/Mira-Backpacks) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Backpacks/releases/download/dev-1.18.2/MiraBackpacks_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Backpacks/releases/download/compat-modern-1.21.11-26.2/MiraBackpacks_1.21.11-26.2.jar) |
| [Mira-Sellwands](https://github.com/FiveSOCE/Mira-Sellwands) | Not yet ported to 1.18.2 | — | — |
| [Mira-Collectors](https://github.com/FiveSOCE/Mira-Collectors) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Collectors/releases/download/dev-1.18.2/MiraCollectors_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Collectors/releases/download/compat-modern-1.21.11-26.2/MiraCollectors_1.21.11-26.2.jar) |
| [Mira-Outposts](https://github.com/FiveSOCE/Mira-Outposts) | Not yet ported to 1.18.2 | — | — |
| [Mira-RTP](https://github.com/FiveSOCE/Mira-RTP) | Not yet ported to 1.18.2 | — | — |
| [Mira-Combat-tag](https://github.com/FiveSOCE/Mira-Combat-tag) | Not yet ported to 1.18.2 | — | — |
| [Mira-Trades](https://github.com/FiveSOCE/Mira-Trades) | Not yet ported to 1.18.2 | — | — |
| [Mira-Airdrops](https://github.com/FiveSOCE/Mira-Airdrops) | Not yet ported to 1.18.2 | — | — |
| [Mira-Chatitems](https://github.com/FiveSOCE/Mira-Chatitems) | Not yet ported to 1.18.2 | — | — |
| [Mira-Duels](https://github.com/FiveSOCE/Mira-Duels) | Not yet ported to 1.18.2 | — | — |
| [Mira-Jellylegs](https://github.com/FiveSOCE/Mira-Jellylegs) | Not yet ported to 1.18.2 | — | — |
| [Mira-Chats](https://github.com/FiveSOCE/Mira-Chats) | Not yet ported to 1.18.2 | — | — |
| [Mira-Gamba](https://github.com/FiveSOCE/Mira-Gamba) | Not yet ported to 1.18.2 | — | — |
| [Mira-Rename](https://github.com/FiveSOCE/Mira-Rename) | Not yet ported to 1.18.2 | — | — |
| [MIra-Resourcepack](https://github.com/FiveSOCE/MIra-Resourcepack) | Non-plugin project, separate validation | — | — |
| [Mira-Loaders](https://github.com/FiveSOCE/Mira-Loaders) | **Built** | [1.18.2](https://github.com/FiveSOCE/Mira-Loaders/releases/download/dev-1.18.2/MiraLoaders_1.18.2.jar) | [Modern](https://github.com/FiveSOCE/Mira-Loaders/releases/download/compat-modern-1.21.11-26.2/MiraLoaders_1.21.11-26.2.jar) |
| [Mira-Coinflip](https://github.com/FiveSOCE/Mira-Coinflip) | Older 1.18.2 / 26.2 dev JARs exist; gameplay unfinished | — | — |
| [Mira-FP](https://github.com/FiveSOCE/Mira-FP) | Older 1.18.2 / 26.2 dev JARs exist; needs naming/docs alignment | — | — |
| [Mira-Main](https://github.com/FiveSOCE/Mira-Main) | Non-plugin project, separate validation | — | — |

## Dependency-first conversion priority

1. **Built and published:** MiraCore, MiraFactions, MiraBackpacks, MiraEnchantments, MiraSpawners, MiraCrates, MiraPinata, MiraLoaders, MiraShop, MiraCollectors, MiraItems, MiraKits, MiraTags, MiraTab, MiraCombat, MiraFly, MiraRedeem, MiraWarps, MiraHomes and MiraWithdraw.
2. **Next:** MiraWarps and MiraHomes, followed by other foundational gameplay plugins, followed by economy, events, utilities, staff and world modules.
3. Complete remaining versioned build assets, README documentation and permission/command audits for every plugin.
4. Finish and standardize MiraFP and MiraCoinflip, then validate MiraResourcepack assets separately.
5. Test real server 1.18.2 and 26.2 behavior, plus intermediate 1.19–1.21.10 versions before claiming full continuous support.

**MiraCombat 1.18.2 caveats:** legacy knockback uses a next-tick velocity update instead of modern `EntityKnockbackByEntityEvent`; blocking terrain structure generation is not yet implemented because `AsyncStructureSpawnEvent` is unavailable. These differences require runtime tests and a follow-up parity implementation.

**Known legacy gaps:** MiraTab 1.18.2 does not currently replicate modern group-weight TAB ordering (requires careful scoreboard integration); MiraItems 1.18.2 substitutes BELL for GOAT_HORN and needs legacy CustomModelData resource-pack overrides. MiraCrates still requires MiraCore; MiraPinata's new variants do not.

## In-server acceptance checks before declaring compatibility

- Boot Paper 1.18.2 on Java 17 with each candidate JAR and its declared dependencies.
- Validate load order, `/plugins`, startup diagnostics, all documented commands and permissions.
- Verify saved data round-trips through stop/restart and version migration with backups.
- Test interactions between MiraFactions / Spawners / Shop / Backpacks / Enchantments, including protections, economy and event callbacks.
- Boot modern target Paper 26.2, test representative core mechanics, and separately test all intermediate versions before expanding the claimed support range.
- Record the tested server builds, results and known limitations per release.
