# Consumable Items, Currency and Combat HUD — Sprint 2

## Version and delivery status — 17 September 2026

This page documents **remote `items@9eb2186`**, the Team 5 integration branch. It does not claim that this integration is already merged into `main`; the checked main baseline is `9625e56`.

Local `items@4b5e7c2` additionally implements Speed and Strength duration bars. Those two bars were **not yet pushed at this documentation snapshot**. The Shield bar described below is already in remote items. The temporary health-lock demo is not part of the production items branch.

See [Team 5 verification and delivery status](Team-5-Sprint-2-Verification) for commit-specific evidence and [Team 5 controls and integration contracts](Team-5-Controls-and-Integration-Contracts) for the shared interface table.

## Player guide

Defeated tracked enemies drop **5 Gold**, and independently have a **35% chance** to drop one consumable. Each of Health, Shield, Speed and Strength has equal probability within that 35%. The values are initial tuning defaults, not a claimed cross-team balance decision. Gold is picked up rather than immediately credited. Stand within pickup range and press **E**; each press collects one nearby entity. If Gold and a potion overlap, collect both with two presses.

All four consumables stack in inventory. The compact top-right Team 5 panel shows Gold and one row per item, with its world-item icon, fixed key and current stock. Press **7** for Health, **8** for Shield, **9** for Speed, or **0** for Strength. There are no Change buttons or Last used label. Empty stock cannot be used. Keys **1–3** still select weapons, **K** still performs the weapon heavy attack, and **I** still opens the existing inventory.

The Shield row includes a horizontal duration bar and seconds remaining, read from the actual active consumable effect. Successful use fills it for 8 seconds; another successful use refreshes it. It empties at expiry or early removal, even before the status controller's next update. This is duration, not absorb points, and is separate from Team 2's existing shield-point HUD.

| Item | Successful use |
|---|---|
| Health Potion | Restores up to 25 HP, capped at maximum health. At full health, consumes nothing. |
| Shield | Blocks damage routed through the shared damage/status pipeline for 8 seconds. Does not conceal the player or overwrite other invulnerability. |
| Speed Potion | Multiplies effective movement speed by 1.5 for 8 seconds. |
| Strength Potion | Multiplies effective attack by 1.5 for 8 seconds. |

Repeated use of the same timed consumable refreshes its duration, without multiplying that consumable's bonus again. Different status effects compose through the existing controller. Permanent Strength Charm changes remain in raw attack and survive expiry. Timers use the registered `GameTime` like the shared abilities system; this currently measures elapsed time, so opening an inventory does not promise to pause effect deadlines.

The fixed four-key mapping follows Yuezhou's playtest request on 2026-09-16 and supersedes the earlier three configurable slots. No announcement or acceptance by other teams is implied. The separate Team 5 panel does not implement Team 4's full inventory book or replace its spell frames.

## Contracts and ownership

- `InventoryComponent` owns quantities and Gold. Quantity changes emit `consumableInventoryChanged(ItemType, count)`.
- `ConsumableLoadoutComponent` defines four fixed slots (Health, Shield, Speed, Strength); `getSlot(index)` exposes their types.
- Keyboard input calls `useSlot(index)`. `ConsumableEffectComponent.tryUse(type)` or `useConsumable(ItemType)` requests use.
- **ConsumableEffectComponent owns the successful-use transaction and calls InventoryComponent.removeConsumable exactly once.** Input and HUD never debit inventory. `itemUsed(ItemType)` is a notification after success, not another request.
- Temporary modifiers use the existing `StatusEffectsControllerComponent`, `TimedStatusEffect`, `Stat`, and `Damageable` interfaces. Consumables use these shared interfaces rather than implementing a separate combat system.
- `EnemyDropPolicy` selects immutable `ItemDropSpec` values. Constructor parameters configure Gold, probability and random generator; tests inject deterministic randomness.
- `ItemFactory` creates item entities and remains independent of drop probability.
- `EnemyManagerComponent` accepts one defeat per active tracked enemy, captures the death position, queues generation safely after updates, and owns registration/disposal. Pending rewards are cancelled if their room manager has been disposed.
- The main-branch `createRandomDrop` interface remains available for callers using its Charm pool. Normal enemy rewards use `EnemyDropPolicy` instead, to guarantee currency and allow consumables.
- Final Boss encounter completion and ordinary death share the same reward guard; receiving both events cannot pay twice.
- Split parents replaced by children are no longer active tracked enemies; later parent death callbacks do not award duplicate rewards. Their tracked children follow the normal policy. No additional boss-phase reward or special mini-boss Gold bag has been invented. Rewards are per tracked entity: Cerberus heads are tracked separately, and peaceful Final Boss encounter completion also reaches the guarded reward path. Do not interpret this as one reward per entire boss encounter.

```mermaid
classDiagram
  EnemyManagerComponent --> EnemyDropPolicy : selects rewards
  EnemyDropPolicy --> ItemDropSpec : produces
  EnemyManagerComponent --> ItemFactory : creates and registers
  ItemFactory --> TypedItem : world item
  TypedItem --> InventoryComponent : pickup
  ConsumableLoadoutComponent --> ConsumableEffectComponent : requests use
  ConsumableEffectComponent --> InventoryComponent : debits once
  ConsumableEffectComponent --> StatusEffectsControllerComponent : timed modifiers
  Team5CombatHudDisplay --> InventoryComponent : reads counts
  Team5CombatHudDisplay --> ConsumableEffectComponent : reads shield duration
```

```mermaid
sequenceDiagram
  participant Enemy
  participant Room as EnemyManager
  participant Policy as EnemyDropPolicy
  participant Factory as ItemFactory
  participant Player
  participant Inventory
  participant Effects as ConsumableEffectComponent
  participant HUD
  Enemy->>Room: entityDied
  Room->>Room: remove active enemy once, capture position
  Room->>Policy: selectDrops()
  Policy-->>Room: Gold + optional consumable
  Room->>Factory: createDrop after update, if room still alive
  Player->>Inventory: E pickup via TypedItem
  Inventory-->>HUD: quantity changed
  Player->>Effects: 7/8/9/0 → useSlot → tryUse
  Effects->>Inventory: validate and remove one
  Inventory-->>HUD: quantity changed
  Effects->>Effects: heal or refresh timed effect
  Effects-->>Player: itemUsed success notification
  HUD->>Effects: read actual remaining Shield duration
```

## Verification

Commands from `source/`:

```sh
./gradlew --offline spotlessCheck core:test core:javadoc
```

Meaningful regression coverage includes:

- actual enemy death → real factory entities → pickup fixtures → Gold/stock → Scene2D HUD → keyboard → healing → zero remaining stock;
- one and two potion inventories, repeated empty use, full-health rejection, invalid/dead/disposed use;
- real damage during Shield and at the exact expiry boundary;
- Strength refresh, Charm pickup during the effect, preserving raw values on expiry;
- Speed combined with another status multiplier;
- fixed Strength key, visible count changes, shield progress at half duration, refresh, expiry and early removal;
- all four random selections, 0%/100% chance, probability boundary, reproducible seeded policies;
- duplicate tracking/death events, captured death position, room disposal before deferred generation, drop registration/disposal;
- HUD removal when replacing the player, existing inventory/charm/factory and shared input regressions;
- final Boss completion/death events in either order and coexistence with Team 4 hotbar at three window sizes.

See [Team 5 verification and delivery status](Team-5-Sprint-2-Verification) for tested commits, actual results and remaining visual verification limits. Earlier HUD and input work is retained in Git history; the current contract supersedes the old 1–4 selection plus U design and deterministic demo drops.

## Attribution and scope

This integration retains Sumith's inventory, Aarash's effects foundation, Jeremy's HUD work, Dev's input branch history, and Yuezhou's item/factory foundation. Codex assisted with implementation, integration and testing under Yuezhou's direction. Shop, saving inventory across game sessions, full inventory-book interaction, and special boss-phase rewards are outside this delivery.

## Current limitations

- The complete inventory book is owned by Team 4. In the checked integration it displays page/grid scaffolding, not a working consumable management UI. The always-visible Team 5 panel does show real quantities.
- The shared PlayerStatsDisplay currently has no Strength Charm count control. Current StrengthCharm adds +10 raw attack for each distinct picked-up Charm object. The applied flag prevents reapplying the same object, not stacking across different objects. Charm.drop reverses that object's bonus; InventoryComponent.removeCharm alone only removes the entry and emits an event. The old non-stacking rule and count screenshots are historical.
- Normal enemy rewards use Gold and consumables. Do not use the historical guaranteed-Strength-Charm drop walkthrough as a description of the current default policy.
- Cross-room, normal-health and final-main manual evidence must be recorded separately; automated layout and component tests are not a full gameplay recording.
- Gold has no goldChanged event in this baseline. The HUD reads getGold during updates; consumers must not subscribe to an event that is not produced.

## Contribution record

| Member | Original contribution retained in the integration |
|---|---|
| Sumith Bagalkot | Consumable inventory, stacking, inventory tests and item rotation |
| Aarash Mehta | Consumable effects foundation |
| Devendera Dhingia | Pickup/input and 7/8/9/0 mapping; commits 8910780, 71f53ea, 26f7caf |
| Zihan Wu (Jeremy) | Combat HUD, inventory integration, HUD tests, integration tests and initial Sprint 2 Wiki |
| Yuezhou Wang | Item/factory/drop pipeline, team integration, main compatibility and additional regression coverage |

PRs #162 and #169 were closed following the team's consolidation decision. Their source commits are preserved in items; closing those PRs does not remove the contributions. The agreed delivery plan is one consolidated items-to-main PR after final verification.

The original Wiki and implementation contributions remain credited above. OpenAI Codex assisted Yuezhou with this documentation revision by comparing repository code, task requirements and the existing Wiki; no new gameplay test run is claimed by this edit.
