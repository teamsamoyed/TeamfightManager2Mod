# Stable API Reference

The complete, per-method reference for the stable mod API. If you have not built a stable mod yet, start with [Stable Native Mods](stable-native-mods.md) — this page assumes you know how to build and install one.

Everything here is plain Rust: traits you implement and safe wrapper types you call. You never write `unsafe` or FFI yourself.

**Contents**: [Units & conventions](#1-units--conventions) · [Registration](#2-registration) · [Gameplay traits](#3-gameplay-traits) · [Simulation context](#4-simulation-context-stablesim) · [Match hook & map customizer](#5-match-hook--map-customizer) · [Client context](#6-client-context-stableclient) · [Server context](#7-server-context-stableserverctx) · [Draft & build hooks](#8-draft--build-hooks) · [Player AI](#9-player-input-ai-stableplayerai) · [Value types](#10-value-types) · [Enum codes](#11-enum-codes) · [Availability matrix](#12-availability-matrix) · [Debugging](#13-debugging) · [Pitfalls & FAQ](#14-pitfalls--faq)

Two rules make your DLL survive game updates:

1. **Ignore unknown enum codes.** Wrappers surface codes newer than your build as `None` — skip them.
2. **Write failure-tolerant code.** On an older game, calls into newer features fail gracefully (`None` / `false` / empty), never crash.

This reference covers Teamfight Manager 2 **0.8.1**, Stable ABI level **14**. Version labels mark the first game release with a feature. Older hosts can load a mod that declares a supported minimum ABI. Use the documented fallback results when a feature is unavailable.

### Added in 0.8.1

| Area | Addition |
|---|---|
| Draft (ABI 14) | [Where a draft callback comes from, and which match and set it belongs to](#draft-context-origin-and-match-identity-081-abi-14) |
| Scenes | [Read and write the Exhibition champion pool](#champion-pool-on-the-exhibition-screen-081) with the existing play-option slots |
| Data champions | [`{Effect.field}` values in skill descriptions](data-champion-schema/actions.md#values-in-descriptions) |

**Rebuild your mod if it uses `StableItemBuildHook`.** SDKs from before 0.8.1 never exported item build hooks, so the game did not receive them. See [§8-2](#8-2-item-build-hook-stableitembuildhook--054).

Changes that reach already-built modules and data mods:

- **Draft hooks and the head coach.** Ban and pick advice now passes the champion identities, team ids and lineups to the hook. `decide_positions` also runs when the player delegates the lane swap to the head coach.
- **Item build hooks** that are registered also apply to solo rank, composition tests and the all-star match.
- **Settings writes and item values.** See [settings writes](#settings-writes-and-item-values-081) for what a career keeps after a server mod changes `GameSetting` or `ItemSetting`.
- **Custom champion pools.** Patches no longer add champions from mods to a career that uses a Custom champion pool.
- **Mod items.** Careers started from a custom database run mod item behavior from the first match, and replays of earlier patches run it too.
- **Map mods.** Removing a bush that the lane AI hides in no longer closes the game.
- **Load diagnostics.** Players are told in their own language [why an enabled mod was not turned on](troubleshooting.md#the-mod-appears-but-cannot-be-enabled).

### Added in 0.8.0

| ABI | Area | Additions |
|---|---|---|
| 12 | Client readiness | [Save namespace and champion roster readiness](#client-save-and-roster-readiness-080-abi-12) |
| 12 | Career | [Manager records and single-player club offer replies](#manager-career-080-abi-12) |
| 12 | Gameplay | [Caster-based effect range](#caster-based-effect-range-080-abi-12) |
| 12 | Server settings | [Solo rank match generation](#solo-rank-match-generation-080-abi-12) |
| 13 | Client scenes | [Exhibition setup and set MVP highlight](#new-scenes-in-080-abi-13) |

For host behavior affecting existing mods, see [Support position scaling](#support-position-scaling-080), [item compatibility](data-items.md#080-item-compatibility), and [loading older careers](override-existing-champions.md#loading-older-careers-in-080).

### Added in 0.7.3 (ABI 11)

`ChampionCategoryV1::Tank` has code `5`. Use `"category": "Tank"` for a data champion and declare `requires = 11` if your native mod requires this category.

### Added in 0.6.4

| Area | Addition |
|---|---|
| AI cast gates | `StableAction::can_activate` / `target_constraint` — the AI only tries an action, or aims it at a target, when you allow it (§3-2) |
| Casting while moving | `StableAction::can_use_with_move_by` — decide per cast from the caster's state (§3-2) |
| Dynamic range | `StableEffectType::may_adjust_range` / `range_adjust` — extra reach for a caster/target pair, including AI entity reach checks (§3-3) |
| Cooldowns | `entity.cooldown(slot)` — remaining cooldown, charges and time to the next charge (§4-2); `entity_reduce_cooldown` — cut one slot's cooldown by a fixed amount (§4-4) |
| Unit kills | `StablePassive::on_unit_kill` — the owner took a minion or jungle-camp kill (§3-4); `entity.kind()` tells champions, minions, camps, epic monsters and summons apart (§4-2) |
| Draft | `StableDraftHook::decide_positions` — decide an AI team's lane assignment after the picks; the draft context now carries both lineups' athlete ids and team ids (§8-1) |
| Auto patch | `SettingTargetV1::AutoPatch` — the save's balance auto-patch settings, read/write on the server (§7-3) |
| Replays | `MatchReplay` athletes now record `exp`, `cs`, `cs_jungle` and `self_heal` (§6-9) |

Two fixes reach **already-built** modules:

- **Passive hooks now feed the match view.** Passive hooks ran without the frame the match records into, so a projectile spawned from a `StablePassive` hook flew and hit but was never drawn, and the passive's heal and gold numbers never showed. Passives now get the frame, as item callbacks do.
- A `cooltime_use_count` of `0` is now treated as `1` instead of crashing the match with a division by zero.

### Added in 0.5.4

| Area | Addition |
|---|---|
| Damage | `deal_damage` now runs the **full attack pipeline** — resistances, crit, damage/tank statistics, kill and assist credit, item and buff procs, lifesteal/reflect, and the in-match damage number. `deal_damage_raw` keeps the old unmitigated behaviour (§4-4) |
| Shields | `entity_add_shield` / `entity_clear_shield` (§4-4) |
| Attack speed | `entity.attack_interval()` / `entity.attack_speed_mult()` (§4-2) |
| Item callbacks | `on_base_attack`, `on_assist`, `on_dead`, `on_cc`, `on_upgrade` / `on_upgraded_from`; `on_attack` and `on_damaged` now carry `attack_type` + `is_crit`; `on_skill_hit` now also fires for **ally-targeted** skills via `is_ally` (§3-5) |
| Kill callbacks | `on_kill` now also receives the **killed** entity — the existing `entity` argument was always the owner's own champion (§3-4, §3-5) |
| Item builds | `StableItemBuildHook` — steer which final items the AI targets, including your own items (§8-2) |
| Champions | `lane_prior()` — seed which lanes your champion belongs in (§3-1) |
| Items | `ItemCategoryV1::Support` (§11) |

Three fixes reach **already-built** modules, because they live on the game's side of the boundary:

- `deal_damage` runs the full pipeline for *every* caller, including modules built before 0.5.4. Damage that used to ignore armor and magic resist is now mitigated, and it now earns kill credit and procs items. If your mod deliberately wanted the old unmitigated subtraction, rebuild and switch that call to `deal_damage_raw`.
- `queue_effect`'s `delay_ticks` was previously offset by the current tick, so an effect queued 30 ticks out at the 10-minute mark actually fired about ten minutes later. It now means what it says. Mods that compensated for the old behaviour should drop the compensation.
- **Mod actions now show the game's own floating numbers.** `deal_damage`, `deal_damage_raw`, `heal` and the gold calls used to change the world silently — no damage number, no heal number, no gold popup — because they ran without the frame the match records into. See §4-8.

A panic inside any of your callbacks is caught by the game and **disables your mod** (the game keeps running) — so handle failures with `?`/defaults instead of `unwrap`.

Contexts (`StableSim`, `StableClient`, …) and borrowed strings (`StrV1`) are valid **only for the duration of the callback** that handed them to you. Never store them, never send them to another thread.

---

## 1. Units & conventions

| Thing | Value |
|---|---|
| Simulation tick | **60 ticks per second** (`tick_per_second` in GameSetting). Every "ticks" value — cooldowns, durations, respawn — uses this clock |
| World coordinates | `u64` fixed integers; the default map is **960000 × 960000**. Champion radius 10000, sight range 130000 |
| Map grid | Walls/bushes/regions are a **30×30 cell grid** (one cell = 32000 world units) |
| Screen coordinates | `f32`; render maps `"UI"`/`"Default"` are **1920×1080**, `"Game"` is match-world space |
| Colors | `u32` packed **0xRRGGBBAA** (opaque white = `0xffffffff`) |
| UI node paths | Dot-separated id selectors: `"body.popup.buttons.close"` |
| JSON document paths | Dot-separated field paths: `"melee_minion.stat.attack"`; numbers index arrays: `"towers.0.pos"`. **Empty path = the whole document** |
| Document writes | Validated by round-tripping the whole document through the game's schema — an invalid write changes **nothing** and returns `false` (atomic reject) |
| Typical magnitudes | Champion base stats run at real-game scale: `move_speed` ~900, `hp` ~900, `attack` ~80, basic-attack `range` ~60000, melee range ~12000. Copy magnitudes from `champion_brief` / the champion sheet, not from thin air |
| Sim determinism | Every callback that touches the simulation (effects, passives, items, match hooks, player AI) must be deterministic: same inputs → same result. Derive randomness only from the `rng_seed` you are handed (add `rand` to your own mod and use `StdRng::seed_from_u64(rng_seed)`). No clocks, no global state. The sim contract carries no floats (draft scoring is the one f32 exception — it lives outside the deterministic zone) |

---

## 2. Registration

### `StableHost` (received once, in your `init`)

| Method | Description |
|---|---|
| `abi_level() -> u32` | The game's contract level |
| `game_version() -> GameVersionV1 { major, minor, patch }` | Game version |
| `log(LogLevel::{Error, Warn, Info, Debug}, &str)` | Write to the game log |
| `register_service(id, ServiceVersionV1, ModServiceV1) -> bool` | Publish a service other native mods can consume |
| `query_service(provider_mod_id, service_id, semver_req) -> Option<ModServiceV1>` | Consume another mod's service (semver requirement string, e.g. `">=1.0.0, <2.0.0"`) |

### `StableMod` builder

| Method | Registers | Implement |
|---|---|---|
| `add_champion` | A champion; **reusing an existing id reworks that champion** | `StableChampion` |
| `add_item` | An item with runtime callbacks | `StableItem` |
| `add_native_effect(name, effect)` | A named effect — referenced by name from `.data_champion` files, `queue_effect`, and `spawn_projectile` | `StableEffectType` |
| `add_native_passive(name, passive)` **0.6.0 full release** (not in 0.5.x or the 0.6.0 beta) | A named passive — `.data_champion` files attach it via `"passive": { "passive_ref": name, "params": { ... } }` (also `passive_skill2` / `passive_ult`), so a data champion can run your custom passive without going full native. Prefix the name with your mod id (e.g. `"my_mod:frenzy"`) | `StablePassive` |
| `set_extension` | Client lifecycle hooks (§6) | `StableExtension` |
| `set_server_extension` | Management-server hooks (§7) | `StableServerExtension` |
| `add_draft_score_hook` | Ban/pick scoring + full decision override (§8-1) | `StableDraftHook` |
| `add_item_build_hook` | Which final items the AI builds (§8-2) | `StableItemBuildHook` |
| `add_player_input_ai` | Per-tick player input override (§9) | `StablePlayerAi` |
| `set_map_customizer` | Match-map editing hook (§5) | `StableMapCustomizer` |
| `set_match_hook` | Match rule hook — the backbone of custom modes (§5) | `StableMatchHook` |

---

## 3. Gameplay traits

### 3-1. `StableChampion`

```rust
fn id(&self) -> String;                          // unique id; an existing id reworks that champion
fn name(&self) -> String;                        // display name (i18n key recommended); defaults to id
fn skill_icon(&self, skill_index: usize) -> (String, String);  // (sprite source, rect tag), index 0..=3
fn category(&self) -> ChampionCategoryV1;        // Melee / Range / Magician / Util / Assassin / Tank (0.7.3+)
fn tags(&self) -> Vec<ChampionTagV1>;            // Ad, Ap, Heal, Shield, Dot, Cc, Range, Melee, Tank, Magic
fn stat(&self) -> StatV1;                        // level-1 base stats
fn growth(&self) -> StatV1;                      // per-level growth
fn attack(&self) -> Box<dyn StableAction>;       // basic attack
fn skill(&self) -> Box<dyn StableAction>;        // Q
fn skill2(&self) -> Box<dyn StableAction>;       // W
fn ult(&self) -> Option<Box<dyn StableAction>>;  // R (optional)
fn passive(&self) -> Option<Box<dyn StablePassive>>;
fn lane_prior(&self) -> Option<Vec<(LaneV1, usize)>>;   // 0.5.4+  lane suitability, 0..=100
```

**`lane_prior` (0.5.4+) — tell the draft AI where your champion plays.** The ban/pick model ships pretrained for the built-in roster, so a brand-new champion starts with a flat profile and reads as equally playable in all five lanes. Return a weight per lane (0..=100, 50 = neutral) and the game seeds it as pseudo-observations when the networks are prepared; real match results then take over. `None` keeps the flat default, and a champion that already has match history is left alone.

```rust
fn lane_prior(&self) -> Option<Vec<(LaneV1, usize)>> {
    Some(vec![(LaneV1::Jungle, 100), (LaneV1::Top, 60), (LaneV1::Mid, 20),
              (LaneV1::Bottom, 0), (LaneV1::Support, 0)])
}
```

A champion's visuals are asset-driven by its id: sprites, animation tags, and skill icons follow the same rules as data champions — see [Sprite Binding](data-champion.md#sprite-binding), [Animation Tags](data-champion.md#animation-tags), and [Skill Icons](data-champion.md#skill-icons). A rework (reusing an existing id) inherits that champion's existing assets automatically.

### 3-2. `StableAction`

```rust
fn clone_box(&self) -> Box<dyn StableAction>;
fn action_name(&self) -> String;         // animation tag: "attack" / "skill" / "skill2" / "ult"
fn duration(&self) -> usize;             // full cast animation length, in ticks
fn cancelable(&self) -> bool;            // can a move order cancel the cast
fn cooltime(&self, caster_stat: &StatV1, caster_level: usize) -> usize;  // cooldown in ticks
fn casting_target(&self) -> CastingTargetV1;   // what the AI targets (Enemy / AllyChampion / ...)
fn effect(&self) -> Option<StableEffectSpec>;  // what actually happens
fn cooltime_use_count(&self, caster_stat: &StatV1) -> usize;  // charges (default 1)
fn can_use_with_move(&self) -> bool;     // castable while moving
fn description(&self) -> String;         // tooltip (i18n key recommended)
fn can_activate(&self, sim: &StableSim<'_>, caster: usize) -> bool;                     // 0.6.4+  AI cast gate (default true)
fn target_constraint(&self, sim: &StableSim<'_>, caster: usize, target: usize) -> bool;  // 0.6.4+  per-target AI gate (default true)
fn can_use_with_move_by(&self, caster: &StableEntityView<'_>) -> bool;                   // 0.6.4+  per cast; defaults to can_use_with_move()
```

`StableEffectSpec { range, growth_range, start_timing, casting: CastingTypeV1, target: CastingTargetV1, attack_type: AttackTypeV1, effect: Box<dyn StableEffectType> }`
— `range` in world units, `growth_range` per level, `start_timing` = tick offset inside the cast when the effect fires, `casting` = Targeting (unit) / Position (point) / Direction / None.

**AI cast gates (0.6.4+).** `can_activate` is asked before the AI considers the action: return `false` and the AI does not try it right now — "ult only at 5 stacks", "only above 50% HP". `target_constraint` does the same per target — "execute only below 30% HP". Every AI skill decision reads both: fights, lane farming, movement dashes, jungle steals and support ults. They steer the AI only — an input your own `StablePlayerAi` returns still casts, so if the effect must never happen, check the condition in `apply` too. `sim` is read-only (mutating calls do nothing), and both must be deterministic.

```rust
fn can_activate(&self, sim: &StableSim<'_>, caster: usize) -> bool {
    // Only with 5 "my_mod:charge" stacks on the caster.
    sim.get_entity(caster).map_or(false, |e| {
        (0..e.buff_count()).filter_map(|i| e.buff_at(i))
            .filter(|b| b.name() == "my_mod:charge").count() >= 5
    })
}

fn target_constraint(&self, sim: &StableSim<'_>, _caster: usize, target: usize) -> bool {
    // Execute: only targets below 30% HP.
    sim.get_entity(target).map_or(false, |t| { let (hp, max) = t.hp(); hp * 100 < max * 30 })
}
```

**Casting while moving (0.6.4+).** `can_use_with_move_by` is asked each time the action starts, with a read-only view of the caster (`StableEntityView`, §3-3). Return `true` to let this cast — or basic attack — happen while moving, for example only while a buff is up:

```rust
fn can_use_with_move_by(&self, caster: &StableEntityView<'_>) -> bool {
    caster.has_buff("my_mod:empowered")
}
```

### 3-3. `StableEffectType`

```rust
fn apply(&self, sim: &mut StableSim<'_>, rng_seed: u64, caster_id: usize, input: InputTargetV1);
```

The execution body. Check `input.kind` for the target shape (`InputTargetKindV1::Target` → `input.target_id`, `Pos` → `input.x/y`, …).

Reporting methods for the AI (all have defaults — the more accurately you report, the better the AI uses your skill):

| Method | Meaning |
|---|---|
| `expected_damage(&StatV1) -> (usize, usize)` | Expected single-target raw (AD, AP) damage |
| `expected_heal / expected_shield(&StatV1) -> usize` | Expected heal / shield |
| `expected_cc_time() -> Option<usize>` | CC duration in ticks |
| `expected_buff(&StatV1) -> Option<BuffV1>` | Buff it grants |
| `expected_move_distance() -> Option<(usize, u64)>` | (travel ticks, distance) for dashes |
| `expected_rush_effect() -> bool` | Is it a rush (dash that hits) |
| `auto_target() / on_caster() / can_move() -> bool` | Auto-targeting / self-cast / cast while moving |
| `linear_move_speed() -> Option<usize>` | Linear travel speed |

**Target-specific range (0.6.4+).** Return a nonnegative allowance from `range_adjust(caster, target)` and opt in with `may_adjust_range()`. Entity reach checks, including the AI’s, add the allowance on top of the base range and caster bonus. Position casts use the caster-based range below.

```rust
fn may_adjust_range(&self) -> bool { true }

fn range_adjust(&self, caster: &StableEntityView<'_>, _target: &StableEntityView<'_>) -> u64 {
    if caster.has_buff("my_mod:empowered") { 20_000 } else { 0 }
}
```

`StableEntityView` (0.6.4+) is a read-only view of one entity for these engine queries, which run without a `StableSim`: `id`, `team`, `level`, `kind`, `hp`, `stat`, `pos`, `shield`, `buff_count` / `buff_at`, `has_buff(name)`, `cc_count` / `cc_at`. It is valid only inside that call.

Example — targeted damage + stun + slow:

```rust
#[derive(Debug)]
struct Shackle;
impl StableEffectType for Shackle {
    fn apply(&self, sim: &mut StableSim<'_>, _seed: u64, caster_id: usize, input: InputTargetV1) {
        if input.kind != InputTargetKindV1::Target.code() { return; }
        let Some(caster) = sim.get_entity(caster_id) else { return };
        let ap = caster.stat().magic_power;
        sim.deal_damage(caster_id, input.target_id, 0, ap, AttackTypeV1::Skill);
        sim.apply_cc(input.target_id, &CcV1::stun(45));            // 45 ticks = 0.75s
        let mut slow = BuffV1::timed("my_mod_slow", 120);          // 2s
        slow.move_speed_mult = -30;                                // -30%
        sim.add_buff(input.target_id, &slow);
    }
    fn expected_cc_time(&self) -> Option<usize> { Some(45) }
}
```

#### Caster-based effect range (0.8.0, ABI 12)

Use a caster bonus when an empowered state extends the effect's ordinary reach, including the endpoint of a position cast. The host reads the opt-in once per effect. In your implementation of `StableEffectType`:

```rust
fn may_bonus_range(&self) -> bool { true }

fn range_bonus(&self, caster: &mod_api_stable::StableEntityView<'_>) -> u64 {
    if caster.has_buff("my_mod:empowered") { 40_000 } else { 0 }
}
```

A base range of 20,000 now reaches 60,000 while empowered. Derive this value from a caster buff so adding or removing it invalidates the AI's cached evaluations. A private DLL flag alone does not notify the simulation. Projectile travel distance still comes from the projectile definition. Use `may_adjust_range` and `range_adjust(caster, target)` for an additional target-specific allowance. Entity reach checks add both bonuses. Position inputs have no target ID and clamp to caster range alone. Earlier hosts never call the new methods. Declare `requires = 12` if your mod needs them.

### 3-4. `StablePassive` — every hook receives `&mut StableSim`

In every hook, `entity` is **the passive owner's own champion**, never the other party.

| Hook | When |
|---|---|
| `on_spawn(sim, player, entity)` | Spawn / respawn |
| `on_attack(sim, player, entity, target, damage: &mut usize)` | Basic attack hit — mutate `damage` |
| `on_damaged(sim, player, entity, attacker, damage)` | After taking damage |
| `on_kill(sim, player, entity, victim)` | Champion kill — `victim` is the champion that died (`victim` is 0.5.4+). Minion and jungle kills go to `on_unit_kill` |
| `on_assist(sim, player, entity)` **0.5.4+** | Assist |
| `on_update(sim, rng_seed, player, entity)` | Every tick |
| `on_base_attack(sim, rng_seed, player, entity)` **0.5.4+** | Basic attack cast |
| `on_dead(sim, player)` **0.5.4+** | Death |
| `on_unit_kill(sim, player, entity, victim)` **0.6.4+** | The owner took a minion or jungle-camp kill (the player credited with the CS). `victim` is still readable, so tell camps from minions with its `kind()`. Epic monsters and the Serpen reward the whole team and do not fire it |
| `configure(params_json: &str)` **0.6.0 full release** | Once on a fresh instance, before any hook — only for passives registered by name via `add_native_passive`. Carries the referencing `.data_champion`'s `params` as a JSON object with sorted keys and integer values (e.g. `{"cap":3,"stack_hp":7}`). Default implementation ignores it |

A passive lives on the **player**, not the champion entity, and is re-applied through `on_spawn` on every respawn — state you keep in the struct (stack counts and the like) survives death. There are two ways to attach one: return it from `StableChampion::passive()` for your own native champion, or — from the **0.6.0 full release** — register it by name with `add_native_passive` so any `.data_champion` (yours or another mod's) can reference it — see [Passives](data-champion-schema/passives.md).

```rust
// 0.6.4+  Red-buff style: a jungle-camp kill grants +20 attack for 60 seconds.
fn on_unit_kill(&mut self, sim: &mut StableSim<'_>, _player: usize, entity: usize, victim: usize) {
    if sim.get_entity(victim).and_then(|v| v.kind()) == Some(EntityKindV1::Jungle) {
        let mut buff = BuffV1::timed("my_mod:camp_buff", 3600);   // 3600 ticks = 60s
        buff.attack = 20;
        sim.add_buff(entity, &buff);
    }
}
```

### 3-5. `StableItem`

Definition: `key` (unique), `icon` (asset path), `price`, `tier`, `stat() -> BuffV1` (equip stats, expressed as a buff), `next_tier() / previous_tier() -> Vec<String>` (build tree), `tags() -> Vec<ItemTagV1>`, `category() -> ItemCategoryV1`.

Every callback receives `&mut StableSim`. As with passives, `entity` is **the item owner's own champion**.

| Hook | When |
|---|---|
| `on_spawn(sim, player)` | Item acquired / owner spawned |
| `update(sim, rng_seed, player)` | Every tick |
| `on_attack(sim, caster, target, damage: &mut usize, damage_type, attack_type, is_crit)` | Owner deals damage — **basic attacks *and* skills**. Mutate `damage` |
| `on_base_attack(sim, rng_seed, player, entity)` | Basic attack only |
| `on_damaged(sim, player, entity, attacker, damage, damage_type, attack_type, is_crit)` | Owner took damage |
| `on_healed(sim, caster: Option<usize>, entity, heal)` | Owner healed (`None` caster = regen) |
| `on_kill(sim, rng_seed, player, entity, victim)` | Owner killed `victim` |
| `on_assist(sim, player, entity)` | Owner credited with an assist |
| `on_dead(sim, player)` | Owner died |
| `on_cc(sim, rng_seed, player, caster)` **0.5.4+** | Owner hit by hard CC (stun / bind / airborne / fear / charm); `caster` applied it. Does not fire if the CC was cleansed on application |
| `on_skill_hit(sim, rng_seed, caster, target, is_ally)` | Owner's skill hit `target`. `is_ally == true` for ally-targeted skills — shields, heals, buffs |
| `on_upgrade(next_key) -> u64` / `on_upgraded_from(prev_key, carry)` **0.5.4+** | This item is being replaced by an upgrade / this item replaced a predecessor |

**Crit and attack type.** `on_attack` fires for every hit the owner lands, so gate on `attack_type == AttackTypeV1::BaseAttack` (or use `on_base_attack`) for auto-attack-only effects, and on `is_crit` for crit riders.

**Carrying state through an upgrade.** Stacking items lose their stacks when the owner upgrades unless you hand them over. `on_upgrade` returns one opaque `u64`, and the successor receives it in `on_upgraded_from`:

```rust
fn on_upgrade(&mut self, _next_key: &str) -> u64 { self.stacks as u64 }
fn on_upgraded_from(&mut self, _prev_key: &str, carry: u64) { self.stacks = carry as usize; }
```

---

## 4. Simulation context (`StableSim`)

Received by effect `apply`, passive/item callbacks, and match hooks. Player AI gets a **read-only** view via `ctx.sim()` (mutating calls are inert there), and so do the AI cast gates `can_activate` / `target_constraint` (0.6.4+).

### 4-1. Game state reads

| Method | Description |
|---|---|
| `tick() -> usize` | Current tick (60 = 1 second) |
| `seed() -> u64` | Match seed |
| `score_diff(team) -> i32` | Score difference for team 0/1 |
| `is_end() -> bool` | Match over |
| `distance_sq(id1, id2) -> u64` | Squared distance between two entities |
| `is_visible(team, entity_id) -> bool` | Visible to that team |
| `champion_count()` / `champion_id_at(i) -> usize` | Champion entity ids |
| `tower_count()` / `tower_id_at(i) -> usize` | Tower entity ids |
| `kill_log_count()` / `kill_log_at(i) -> Option<KillLogV1>` | Kill log |
| `projectile_count()` / `projectile_at(i) -> Option<ProjectileInfoV1>` | Live projectiles (position, caster, team) |
| `sim_origin() -> Option<SimOriginV1>` | Where this simulation is running — the match on screen, a replay, a spectate, server pre-simulation, or a tool — with the match / replay / set ids (`u64::MAX` = not applicable). Use it to skip presentation-only work in background pre-sims |

### 4-2. Entity view (`StableEntity`) — via `get_entity(id)`, `entity_at(index)`, `entity_count()`, or `entity(EntityHandleV1)`

| Method | Description |
|---|---|
| `id() -> usize` | Entity id — what combat/mutation calls take |
| `handle() -> EntityHandleV1` | Raw handle (valid within this callback; re-acquire next time) |
| `name() -> Option<String>` | Champion/unit name ("prisoner", "ghoul", your spawned unit's name, …) |
| `stat() -> StatV1` | Current effective stats (buffs applied) |
| `pos() -> (u64, u64)` | World position |
| `hp() -> (usize, usize)` | (current, max) |
| `team() -> usize` | 0 = blue, 1 = red |
| `level()`, `shield()`, `radius()` | Level / total shield amount / collision radius |
| `attack_interval()` **0.5.4+** | Ticks between basic attacks, **after** attack-speed buffs — the effective attack speed |
| `attack_speed_mult()` **0.5.4+** | Attack-speed multiplier in percent (100 = unbuffed) |
| `is_alive / is_champion / is_tower / is_minion / is_targetable() -> bool` | Kind & state checks |
| `kind() -> Option<EntityKindV1>` **0.6.4+** | Champion, Minion, Jungle (camp monster), Epic, Serpen, Tower, Nexus, or Summon (summoned units, including `spawn_unit`'s) |
| `cooldown(SkillSlotV1) -> Option<CooldownV1>` **0.6.4+** | One action slot's cooldown and charges — see `CooldownV1` (§10). Champions only |
| `buff_count()` / `buff_at(i) -> Option<BuffV1>` | Active buffs |
| `cc_count()` / `cc_at(i) -> Option<CcV1>` | Active crowd control |

### 4-3. Player view (`StablePlayer`) — via `get_player(id)`, `player_at(index)`, `player_count()`, or `player(PlayerHandleV1)`

| Method | Description |
|---|---|
| `id()`, `handle()`, `team()`, `lane() -> Option<LaneV1>` | Identity |
| `champion() -> Option<StableEntity>` | The controlled champion entity |
| `level()`, `gold()`, `is_alive()`, `respawn_time()` | State |
| `kills() / deaths() / assists() / cs()` | This match's KDA / CS |
| `cooldowns() -> Option<(usize, usize, usize, usize)>` | Remaining ticks: (attack, skill, skill2, ult). For charges and the full cycle, use `champion()?.cooldown(slot)` (0.6.4+) |
| `item_count()` / `item_keys() -> Vec<String>` | Owned item keys |
| `statistics_json(path) -> Option<String>` | Cumulative statistics document. Fields: `level, solo_kill, solo_killed, rating, exp, cs, cs_jungle, gold, kill, death, assist, kill_bounty` |

### 4-4. Combat actions (mutating)

| Method | Description |
|---|---|
| `deal_damage(attacker, target, ad, ap, AttackTypeV1)` | Damage through the game's own attack pipeline. `ad` is mitigated by armor, `ap` by magic resist; both are the **raw pre-mitigation** amounts |
| `deal_damage_raw(...)` **0.5.4+** | Subtracts `ad + ap` HP with no mitigation, statistics or kill credit — only for mods that model their own damage math |
| `heal(caster, target, amount)` | Heal (heal-reduction applies) |
| `add_buff(target, &BuffV1)` / `apply_cc(target, &CcV1)` | Grant a buff / CC |
| `entity_add_shield(id, amount, duration_ticks) -> bool` **0.5.4+** | Grant a damage-absorbing shield. Shields stack as separate layers, like the built-in shield effect; read the total back with `entity.shield()` |
| `entity_clear_shield(id) -> usize` **0.5.4+** | Drop every shield layer (returns count) |
| `entity_remove_buff(id, name) -> usize` | Remove every stat-buff stack whose name matches exactly (returns count) |
| `entity_clear_cc(id) -> usize` | Clear all crowd control (returns count) |
| `deal_damage_typed(attacker, target, amount, DamageTypeV1, AttackTypeV1)` | One damage amount with an explicit type. `DamageTypeV1::Fixed` is **true damage**: no mitigation, but unlike `deal_damage_raw` it still records statistics, awards kill/assist credit and procs items |
| `entity_set_invisible(id, ticks)` | Hide the entity for `ticks` — enemies lose vision of it and cannot target it |
| `entity_banish(caster, target, ticks, lock_effect_name, end_effect_name)` | Banish: untargetable + invisible + input-locked for `ticks` — the same composite the `.data_champion` `Banish` effect applies. The two names play view effects during and at the end; empty strings skip the visuals. Respects `cc_immune` |
| `entity_knockback(caster, target, speed, ticks)` | Knock `target` straight away from `caster` for `ticks` at `speed` (world units per tick). Respects `cc_immune` |
| `entity_grab(caster, target, speed, ticks)` | Drag `target` toward `caster`; `ticks = 0` keeps pulling until it arrives. Respects `cc_immune` |
| `entity_pull(caster, target, speed, ticks)` | Pull `target` toward `caster` for `ticks` at `speed`. Respects `cc_immune` |
| `entity_stack_buff(target, &BuffV1, max_stacks, refresh) -> usize` | Grow a named-buff stack in one call: same-name buffs count as stacks. With `refresh` the existing stacks' remaining duration is rewritten to the new buff's, then one more copy is appended unless `max_stacks` (0 = unlimited) is reached. Returns the resulting stack count; unnamed buffs return 0 |
| `entity_reduce_cooldown(id, SkillSlotV1, ticks) -> bool` **0.6.4+** | Take `ticks` off one slot's remaining cooldown, floored at ready — "casting Q cuts W by 60 ticks", "taking a hit cuts the ult by a second". Only that slot changes; with charges, the freed time refills charges the way natural cooldown does. `false` for non-champions |

`entity_stack_buff` replaces the read-remove-re-add loop stacking mods had to hand-roll; pair it with `entity_remove_buff` to clear a stack and `buff_count`/`buff_at` to read it back. For stacks that must survive death, keep the count in your passive/item object and re-apply it in `on_spawn` — passive objects live on the player and persist across respawns, which is how the base game's own stacking champions work.

The displacement trio (`entity_knockback` / `entity_grab` / `entity_pull`) is **caster-relative** — the direction comes from the two entities' positions, so there is no direction argument. For displacement in an explicit direction, `apply_cc` with `CcKindV1::ForceMove` and `dx`/`dy` remains the tool.

`deal_damage` is what you want in almost every case: it applies resistances and crit, records damage-dealt and damage-taken statistics, awards **kill and assist credit**, procs the target's and attacker's items and buffs, applies lifesteal and reflect, and shows the damage number in the match view. A shield is not a buff — it is a separate absorb layer, so grant it with `entity_add_shield`, not `add_buff`.

#### Support position scaling (0.8.0)

In MOBA matches, the Support position bonus can scale shields and beneficial buff values applied to another allied champion and extend hard crowd control on enemy champions. The host applies it when the effect has a caster attributed to a Support player. This affects already-built mods using `entity_add_shield`, `add_buff`, `entity_stack_buff` or `apply_cc` in those contexts. Test effect magnitudes and durations before adding your own scaling.

### 4-5. Direct mutation (custom-rule building blocks)

| Method | Description |
|---|---|
| `entity_set_hp(id, hp)` | Set HP directly (no kill log/stats — use `deal_damage` when it should count) |
| `entity_set_pos(id, x, y)` | Teleport |
| `entity_set_base_stat(id, &StatV1)` | Replace base stats (buffs still apply on top) |
| `player_set_gold(id, gold)` / `player_add_gold(id, delta)` | Gold (negative delta saturates at 0) |
| `force_end(blue_win: bool)` | End the match now with the winner you pick (standings update properly) |

### 4-6. Spawning, effect queue, team strategy

```rust
// Fire a registered native effect 30 ticks from now at a point
sim.queue_effect("my_mod:meteor", AttackTypeV1::Skill, caster_id,
    &InputTargetV1 { kind: InputTargetKindV1::Pos.code(), x: 480_000, y: 480_000,
                     ..Default::default() }, 30);

// Spawn a 20-second chasing combat unit (ghoul-style AI: hunts nearby enemies)
let stat = StatV1 { attack: 60, hp: 800, move_speed: 1200, ..StatV1::default() };
let unit_id = sim.spawn_unit("my_mod_zombie", caster_id, 1 /*team*/, x, y,
    1200 /*ticks*/, &stat, &UnitAttackV1::default());   // default = melee attack, range 12000

// Point-to-point projectile — applies a native effect on hit
sim.spawn_projectile("my_mod_fireball", "my_mod:burn", &ProjectileSpawnV1 {
    caster_id, team: 0, x, y,                       // default radius 10000 (one champion),
    move_kind: ProjectileMoveKindV1::Linear.code(), // default speed 5000/tick (like basic attacks)
    target_x, target_y, penetrate: true,
    ..ProjectileSpawnV1::default()
});
```

- `spawn_unit(name, summoner_id, team, x, y, duration_ticks, &StatV1, &UnitAttackV1) -> Option<entity_id>` — `summoner_id` receives kill credit. Use the returned id for later reads/mutation.
- `spawn_projectile(name, effect_name, &ProjectileSpawnV1) -> bool` — circular hit shape; movement `Target` (homes onto `target_id`) or `Linear` (flies to `target_x/y`, `penetrate` keeps going through hits); `casting_target` filters what it can hit (default Enemy).
  **`name` is the projectile's visual binding**: the match view resolves it against the registered projectile visuals, so bind your own sprite by registering that name under `view_projectiles` — in a `.data_champion`, or in a standalone [`.view_effects` file](data-champion-schema/visual-bindings.md#standalone-view-bindings-view_effects-files) when your mod has no data champion. An unregistered name still flies and hits, just without a visual. This is the projectile counterpart of `play_view_effect`: effects that should *follow a projectile* are expressed as the projectile's own visual, not as a separate attached effect.
- `queue_effect(effect_name, attack_type, caster_id, &InputTargetV1, delay_ticks) -> bool` — false if the name is not registered. `delay_ticks` counts from now; `0` fires at the earliest drain, which is still inside the current tick unless it already ran. (Before 0.5.4 the delay was wrongly offset by the current tick.)
- `strategy_get_json(team, path)` / `strategy_set_json(team, path, json)` — the team's live macro-strategy document. Fields (all enums): `focused` (pressured lane: `"Top"` / `"Bottom"` / `"All"`), `early_jungle`, `early_serpen`, `early_serpen_top`, `object_buildup`, `object_battle`, `morgard_use`, `tower_press`, `morgard_defense`, `object_finish`, `minion_wave`, `game_finish`.

### 4-7. Debug drawing

`debug_draw_line(x1, y1, x2, y2, color)` and `debug_draw_circle(x, y, r, color)` — world coordinates, drawn over the match view. For visualizing your logic while developing.

### 4-8. On-screen feedback — 0.5.4+

Mod actions produce the same floating numbers the game's own actions do, with no extra call on your side:

| Call | Shows |
|---|---|
| `deal_damage` / `deal_damage_raw` | Damage number over the target |
| `heal` | Heal number over the target |
| `player_add_gold` / `player_set_gold` | Gold popup, for **increases** only — the match view has no "gold spent" number |
| `entity_set_hp` / `entity_set_base_stat` | Nothing, by design — these are silent state writes |

The numbers only exist while a match is actually being watched. A skipped or briefly-simulated match records no frame, so the calls still apply but draw nothing.

### 4-9. Match-view VFX & SFX

| Method | Description |
|---|---|
| `play_view_effect(name, caster_id, &InputTargetV1, range, radius, time_ticks)` | Play a named view effect at an entity or position inside the match. It goes through the same frame-event pipeline the game's own `.data_champion` `ViewEffect`s use, so it renders in live matches **and replays** alike |
| `play_sfx(name, caster_id, &InputTargetV1)` | Play a named sound at an entity or position inside the match |

Same visibility rule as the floating numbers above: they show only while a frame is being recorded — a background pre-sim applies them silently. The effect name must be a view-effect binding the client knows (the same names `.data_champion` `ViewEffect` entries use); an unknown name draws nothing rather than failing.

---

## 5. Match hook & map customizer

### `StableMatchHook` — custom modes as "a variant on top of an existing mode"

```rust
fn on_match_start(&self, sim: &mut StableSim<'_>);                  // once, right after spawns
fn on_match_tick(&self, sim: &mut StableSim<'_>, rng_seed: u64);    // every tick
fn check_match_end(&self, sim: &mut StableSim<'_>) -> Option<bool>; // Some(true) = blue wins now
```

If no mod registers a match hook the game runs bit-identical to vanilla (no RNG consumed).

Example — a zombie wave for both sides every 2 minutes:

```rust
struct ZombieWave;
impl StableMatchHook for ZombieWave {
    fn on_match_tick(&self, sim: &mut StableSim<'_>, _seed: u64) {
        let t = sim.tick();
        if t > 0 && t % 7200 == 0 {                     // 7200 ticks = 2 min
            let stat = StatV1 { attack: 40, hp: 600, move_speed: 1100, ..StatV1::default() };
            for team in 0..2 {
                let (x, y) = if team == 0 { (200_000, 200_000) } else { (760_000, 760_000) };
                sim.spawn_unit("zombie", usize::MAX, 1 - team, x, y, 3600, &stat,
                    &UnitAttackV1::default());
            }
        }
    }
}
```

### `StableMapCustomizer`

```rust
fn customize(&self, mode: Option<GameModeKindV1>, doc: &mut StableJsonDoc<'_>);
```

Runs at match creation for every mode; edits the map document before the game captures it.

`StableJsonDoc` methods: `get_json(path)` / `set_json(path, json)` plus typed sugar — `get_string / set_string`, `get_i64 / set_i64`, `get_bool / set_bool`, `get_f64`, `is_null(path)`. Writes are atomically rejected on schema violations.

Document fields: `walls` / `bushes` / `regions` (30×30 integer grids), `nexus_pos` (per-team `[x, y]`), `fountains` (per-team `[lx, ly, rx, ry]`), `lanes`, `towers`, `camps`, and the region graph (`region_adj`, `region_dist`, `region_centers`, `is_line_region`, `lane_regions`).

**Limit**: pathfinding and vision are baked offline from the original terrain, so large wall/bush rework confuses movement AI — object placement (towers, camps, nexus, fountains, lanes) is fully live.

On 0.8.0 and earlier, removing a bush that the lane AI uses to set up a gank could close the game. From 0.8.1 the AI skips that gank.

---

## 6. Client context (`StableClient`)

### 6-1. Lifecycle (`StableExtension`)

```rust
fn on_init(&self, ctx: &mut StableClient<'_>);                    // once after loading
fn pre_update / post_update(&self, ctx, dt_micros: u64);          // every frame (microseconds)
fn pre_render / post_render(&self, ctx: &mut StableClient<'_>);   // every frame, around rendering
fn on_end(&self);                                                 // shutdown
```

- **Render hooks are read-only**: every read (UI queries, data, scene) works, every mutation (UI writes, handler registration, save, net) returns `false`. In exchange, the `draw_*` surface is live only here. `pre_render` draws under the game's own commands, `post_render` over them (z permitting).
- **UI event handlers get a reduced context**: UI and assets work; scene/save/net/data do not. Do data work in update hooks. The exception, from 0.8.1, is the pair of play-option JSON slots on the New Game and Exhibition screens (§6-2).

### 6-2. Scene

`scene_kind() -> Option<SceneKindV1>` — Loading, Title, NewGame, DatabaseEdit, InGame, GameTest, Room, Lobby, Exhibition (0.8.0+). `is_in_game()`.

**NewGame-scene accessors** (graceful failure elsewhere):

| Method | Description |
|---|---|
| `new_game_team_id()` / `new_game_set_team_id(id)` | Starting team |
| `new_game_with_tutorial()` / `new_game_set_with_tutorial(b)` | Tutorial on/off |
| `new_game_manager_name()` / `new_game_set_manager_name(s)` | Manager name |
| `new_game_option_get_json(path)` / `new_game_option_set_json(path, json)` | The play-option document |

Play-option document fields: `difficulty`, `simulation_intensity`, `patch_period`, `patch_intensity_setting`, `champion_pool`, `champion_add_count`, `banpick_style`, `banpick_time_limit`, `league_rule`, `cup_rule`, `group_stage_format`, `custom_champions`, `always_delegate_to_staff`, `condense_competition_matchdays`, `view_stat`, and the scout filter set.

#### Champion pool on the Exhibition screen (0.8.1)

`new_game_option_get_json` / `new_game_option_set_json` also work on the Exhibition setup screen. There the document holds the champion pool only:

| Field | Values |
|---|---|
| `champion_pool` | `"All"` or `"Custom"` |
| `custom_champions` | Array of champion id strings |

```rust
// From a button your mod added to the Champion Settings popup
ctx.new_game_option_set_json("champion_pool", r#""Custom""#);
ctx.new_game_option_set_json("custom_champions", r#"["my_mod_alpha","my_mod_beta"]"#);
```

- An empty path reads or writes the whole document, which must contain both fields. Other paths and unknown values are rejected.
- On New Game and Exhibition, both calls work in update hooks and in your UI click and path callbacks.
- A Champion Settings popup that is already open redraws its selection and counts. Its Confirm and Cancel buttons work as usual. On New Game it redraws after a change to `custom_champions` or `banpick_style`.
- To select or clear one champion, read the list, add or remove its id, and write the list back.
- On 0.8.0 and earlier, the calls return `None` / `false` on the Exhibition screen and inside UI callbacks. Declare `requires = 14` if your mod depends on them.

#### New scenes in 0.8.0 (ABI 13)

| API | New value in 0.8.0 (ABI 13) | When it appears |
|---|---|---|
| `scene_kind()` | `SceneKindV1::Exhibition = 8` | Exhibition setup from the title screen, where the player chooses two teams for a series outside a career save. During play the outer scene is `InGame`. |
| `client_scene_kind()` | `ClientSceneKindV1::MvpHighlight = 15` | Set MVP highlight replay after a set and before the result screen or championship celebration. |

An SDK built before ABI 13 returns `None` for an unfamiliar scene code. Keep a fallback for unknown codes when matching scenes. Declare `requires = 13` if your mod depends on recognizing these scenes.

### 6-3. UI

Paths are dot-separated selectors. The tree hangs off `"body"`; explore the real tree with `ui_child_names("")` (empty path = root) downward.

**Reads**

| Method | Description |
|---|---|
| `ui_exists(path)` | Node exists |
| `ui_visible(path) -> Option<bool>` / `ui_set_visible(path, b)` | Visibility |
| `ui_text(path) -> Option<String>` / `ui_set_text(path, s)` | Label text (label runners only) |
| `ui_runner_name(path) -> Option<String>` | Widget kind of the node ("label" / "checkbox" / …; empty for unregistered kinds) |
| `ui_node_rect(path)` / `ui_contents_rect(path) -> Option<(x, y, w, h)>` | Computed rect from the last layout pass (screen f32) |
| `ui_child_count(path) -> Option<usize>` / `ui_child_names(path) -> Vec<String>` | Direct children (empty path = root) |
| `ui_state_json(path) -> Option<String>` | Runtime widget state (table below) |

**Writes, spawning, removal**

| Method | Description |
|---|---|
| `ui_spawn_template(parent, "asset/<mod>/ui/...", visible)` | Spawn a prebuilt `.ui` template asset as a child |
| `ui_spawn_source(parent, ".ui source text")` | **Spawn from `.ui` syntax in a string** — every registered runner kind works |
| `ui_set_properties(path, "key: value; ...")` | Apply `.ui` property lines in bulk (layout, visible, disable, runner-specific settings) |
| `ui_set_state_json(path, json)` | Write runtime state — unknown keys/wrong types are atomically rejected |
| `ui_set_team_logo(path, logo)` | Fill an image node with a team logo by its logo key, through the game's own logo pipeline (custom uploads included) |
| `ui_set_champion_icon(path, champion, w, h, scale)` | Fill an image node with a champion's face icon using the game's own icon math; sizes the node's layout to the fitted `w`×`h` box at sprite `scale` (the game itself mostly passes `2.0`) |
| `ui_remove_node(path)` | Delete a subtree |

**`.ui` syntax** (shared by `ui_spawn_source`, `ui_set_properties`, and `.ui` asset files):

```text
my_popup:color {              // "id:runner_kind"
  width: 300px;  height: 120px;
  anchor_x: 0.5; anchor_y: 0.5; pivot_x: 0.5; pivot_y: 0.5;
  color: #1d1f2cff;           // #rrggbbaa
  rounding: Uniform { rounding: 12; }

  #title:label {              // children are prefixed with #
    text: "Hello";
    font_size: 18;
  }
}
```

**Runner kinds**: the 17 engine basics — `label, image, svg, color, button, checkbox, slider, text_edit, dropdown, selectable, color_selectable, scroll_view, tree_view, animation, canvas, empty, asset_selector` — plus ~50 game-specific runners (`icon_button`, `main_ui`, `schedule_ui`, `player_detail_ui`, …) share one registry. `ui_runner_name` is a registry reverse-lookup, so new runner kinds added in game updates are covered automatically.

**Runtime widget state** (`ui_state_json` / `ui_set_state_json` + typed sugar):

| Runner | Read | Write | Sugar |
|---|---|---|---|
| label | `{"text"}` | `{"text": string}` | `ui_text` / `ui_set_text` |
| checkbox | `{"selected", "text"}` | `{"selected": bool}` | `ui_checkbox_selected` / `ui_set_checkbox_selected` |
| text_edit | `{"text", "is_editing"}` | `{"text": string}` | `ui_text_edit_text` / `ui_set_text_edit_text` |
| slider | `{"ratio"}` | `{"ratio": number}` | `ui_slider_ratio` / `ui_set_slider_ratio` |
| selectable | `{"selected", "text"}` | `{"selected": bool}` | `ui_selectable_selected` / `ui_set_selectable_selected` |
| dropdown | `{"selected_item"}` | — (read-only) | `ui_dropdown_selected_item` |
| others | `{}` | rejected | — |

**Events**

```rust
ctx.ui_register_click("body.my_popup.ok", "" /*item*/, |ctx| {
    ctx.ui_set_visible("body.my_popup", false);
});
ctx.ui_register_path_events("body.some_node", |ctx| {         // every event on that path
    if let Some(ev) = ctx.ui_current_event() {
        // ev.kind: Option<UiEventKindV1>, ev.path, ev.payload_json
    }
});
```

Payload JSON per event kind:

| UiEventKindV1 | payload |
|---|---|
| Click / RightClick | `{"item": string}` |
| CheckboxSelect | `{"selected": bool}` |
| TreeViewSelect | `{"item": string}` |
| TreeViewRightClick | `{"item": string, "x": f32, "y": f32}` |
| TreeViewMove | `{"item_from": string, "item_to": string}` |
| TextEditComplete | `{"text": string}` |
| Remove / Changed | `{}` |
| Custom | `{"data": string}` |

Handler registration is permanent (no removal API). Handler closures must be `'static` — they live until the process exits.

### 6-4. Render drawing (render hooks only — probe with `can_draw()`)

Draw onto a named map: `"UI"` / `"Default"` = 1920×1080 screen space, `"Game"` = match-world space (while spectating a match).

| Method | Description |
|---|---|
| `draw_map_size(map) -> Option<(w, h)>` | Map size (may be unset yet during `pre_render`) |
| `draw_set_camera(map, cx, cy, w, h)` | Camera (center + extent) |
| `draw_rect(map, x, y, w, h, z, rounding, color)` | Filled box (`rounding > 0` = rounded corners) |
| `draw_circle(map, cx, cy, r, z, color)` | Filled circle |
| `draw_line(map, x1, y1, x2, y2, width, z, color)` | Line segment |
| `draw_text(map, text, font, (x, y, w, h), z, size, color, TextAlignXV1, TextAlignYV1)` | Text in a rect. Fonts: `"asset/base/font/set/regular"`, `"asset/base/font/set/bold"` |
| `draw_svg(map, path, (x, y, w, h), z, color)` | SVG scaled into a rect, tinted |
| `draw_sprite(map, texture, &StableSpriteParams)` | Texture at native size — `{ x, y, z, rot, flip_x/y, pivot_x/y, uv: (x, y, w, h normalized), sample_nearest }` |

```rust
fn post_render(&self, ctx: &mut StableClient<'_>) {
    ctx.draw_rect("UI", 20., 20., 220., 60., 5000, 8., 0x101018cc);
    ctx.draw_text("UI", "My Mod Overlay", "asset/base/font/set/bold",
        (20., 20., 220., 60.), 5001, 16., 0xffffffff,
        TextAlignXV1::Center, TextAlignYV1::Center);
}
```

### 6-5. Audio (from any hook — the game's frame loop plays it)

`play_sound(path, volume 0.0..=1.0)`, `play_bgm(&["asset/my_mod/sound/bgm_a", ...])` (replaces the playlist), `stop_bgm()`. Your own sound files in `mods/<mod_id>/` load automatically.

### 6-6. Raw keyboard input (per-frame snapshot — hotkeys)

`input_events() -> Vec<StableInputEvent { kind: Option<InputEventKindV1>, key: String }>`, `key_pressed("F5") -> bool`.
Key names are the engine's key enum names: `"A"`–`"Z"`, `"F1"`–`"F12"`, `"Tab"`, `"Space"`, `"Enter"`, `"Escape"`, `"LShift"`, …. This is raw input (before the UI consumes it) — guard against firing while the player is typing (combine with `client_scene_kind` if needed).

### 6-7. Mod save data (InGame only; automatically namespaced per mod; stored in the save file)

`save_can_write()`, `save_version()` / `save_set_version(v)`, `save_contains_key(k)`, `save_get_bytes / save_get_string(k)`, `save_set_bytes / save_set_string(k, v)`, `save_remove_key(k)`, `save_keys()`.

#### Client save and roster readiness (0.8.0, ABI 12)

| StableClient method | Result |
|---|---|
| `save_namespace_ready()` | `SaveNamespaceStatus::Unsupported` on earlier hosts, `Pending` before the current snapshot, or `Ready { generation: u64, has_namespace: bool }`. A namespace with only a version still exists. |
| `champion_roster_ready()` | `None` on earlier hosts. `Some(true)` once the host finishes binding the current sheet, even if a mod champion could not be attached. A replacement sheet goes through binding again. |

Wait for readiness before writing defaults. A write made before the snapshot arrives can overwrite real server data. A session generation identifies the current connection in this client process, including a new generation on reconnecting to the same save. Repeated snapshots and ordinary save updates preserve it. Poll from `post_update`. The server extension already has authoritative data in `on_server_start`. At registration, `StableHost::abi_level()` reports the host level. Declare `requires = 12` if support is mandatory.

```rust
// Inside post_update; initialized_generation is per-mod, process-local state.
use mod_api_stable::SaveNamespaceStatus::*;
match (ctx.save_namespace_ready(), ctx.champion_roster_ready()) {
    (Unsupported, _) | (_, None) => self.update_with_legacy_guards(ctx),
    (Ready { generation, has_namespace }, Some(true)) => {
        let mut last = self.initialized_generation.lock().unwrap_or_else(|err| err.into_inner());
        if *last != Some(generation) {
            let names = ctx.champion_names();
            // Read and validate existing settings, or use in-memory defaults.
            // Never overwrite an unreadable or incomplete saved configuration.
            if self.try_init_positions(ctx, has_namespace, &names) {
                *last = Some(generation);
            }
        }
    }
    _ => {} // Pending or a roster rebind in progress. Do not write.
}
```

A roster rebind can finish within the same generation. Refresh any information derived from the roster as needed and keep one-time save initialization tied to the generation.

### 6-8. Networking (client ↔ management server)

- `send_command(command, payload) -> bool` — delivered to your server extension's `handle_command`.
- `take_events() -> Vec<StableModEvent { event, payload }>` — drains events the server sent with `emit_event`.

### 6-9. Management data reads (InGame only)

**Basics**: `player_team_id()`, `team_ids()`, `team_name(id)`, `athlete_ids()`, `athlete_name(id)`.

**Record documents** — `record_ids(kind) -> Vec<usize>` + `record_get_json(kind, id, path)` (+ `record_get_string` / `record_get_i64`):

| RecordKindV1 | Contents | Client | Server (write) | Example paths |
|---|---|---|---|---|
| Team | Teams (name, finances, news, resale clauses, …) | ✅ | ✅ | `"name"`, `"transfer_budget"`, `"news"` |
| Athlete | Athletes (age, contract, stats, solo rank, …) | ✅ | ✅ | `"name"`, `"age"`, `"contract"`, `"stat"` |
| League / Tournament | League / tournament definitions | ✅ | ✅ | `"name"`, `"region_id"` |
| Staff | Staff | ✅ | ✅ | `"name"` |
| MatchNormal / MatchPractice / MatchTutorial / MatchSoloRank | Match records per category | ✅ | ❌ (server uses Match) | `"date"`, `"running_state"`, `"team1"`, `"need_win"` |
| LeagueCompetition / TournamentCompetition | Running/finished competitions (standings, brackets) | ✅ | ✅ | `"standings"`, `"matches"` |
| SoloRankMatch | Solo-rank matches | ✅ | ✅ | |
| KnowledgeBase | Team scouting knowledge (keyed by team id) | ✅ | ✅ | |
| YearSchedule | Season schedules (`year`, `recruits`, `schedules`) | ✅ | ✅ | `"year"` |
| Match | **The server's whole match table** (no category split) | ❌ | ✅ | |
| MatchReplay | Full recorded match replays (heavy documents) | ✅ | ❌ read-only — match history is authoritative | `"blue_team_win"`, `"blue_team"`, `"blue_team.0.cs"` |

**Replay athletes (0.6.4+)**: every entry of `blue_team` / `red_team` also carries that match's raw `exp`, `cs`, `cs_jungle` and `self_heal`. The result screen's CS is `cs + cs_jungle`. Replays recorded before 0.6.4 read `0`.

**Typed globals**: `game_time() -> (year, month, day, hour, minute)` / `game_date()`, `head_to_head(opponent_team) -> (wins, losses)` (all-time official), `competition_result(is_tournament, comp_id) -> (champion_team, runner_up_team)`, `schedule_get_json(path)` (season schedule array — paths like `"0.year"`).

**Champion info**: `champion_names() -> Vec<String>` (selectable champions of the active, patched sheet), `champion_brief(name) -> Option<StableChampionBrief { name, category, tags, stat, growth }>`.

**Native effect discovery**: `native_effect_names() -> Vec<String>` — every registered native effect, base game and loaded mods alike. These are exactly the names `StableSim::queue_effect` and a `.data_champion` `DataEffectDef::Native { effect_ref }` accept.

**Current screen**: `client_scene_kind() -> Option<ClientSceneKindV1>` (Main, Lineup, StadiumEntrance, Match, MatchResult, LockerRoom, InGame, Prologue, PrologueFirst, TutorialMorgad, TutorialSerpen, Tutorial5v5, ChampionshipCelebration, AwardsCeremony, SetFeedback, MvpHighlight (0.8.0+)), `client_main_tab() -> Option<String>` (tab name on the Main screen: "Home" / "Squad" / "Schedule" / "PlayerDetail" / …).

**Settings reads**: `setting_get_json(SettingTargetV1::{GameSetting | ItemSetting}, path)` (+ `setting_get_i64` / `setting_get_string`). `AutoPatch` and `SoloRank` are server-only (§7-3).
GameSetting path examples: `"kill_gold"`, `"start_gold"`, `"gold_per_second"`, `"respawn_tick"`, `"visible_distance"`, `"return_tick"`, `"melee_minion.stat.hp"`. **Writes** happen server-side (§7-3) or via asset overrides.

---

#### Manager career (0.8.0, ABI 12)

Read the active career snapshot from `StableClient`.

| Method | Data |
|---|---|
| `manager_profiles() -> Option<Vec<StableManagerProfile>>` | Owned name, save-local manager ID, club ID, player flag, appointment date, reputation, warnings, wins, losses, titles, annual salary and optional contract end. |
| `manager_offers() -> Option<Vec<ManagerOfferV1>>` | Unanswered offers. Each has the player manager ID, destination club, creation date, snapshot offer index, reply deadline, offered annual salary, term in years, and forced-offer and approach flags. |
| `manager_pending_move() -> Option<Option<ManagerMoveV1>>` | An accepted move with the player manager ID, destination, effective date, agreed salary and years, salary demand code and firing flag. |
| `manager_renewal() -> Option<Option<ManagerRenewalV1>>` | An open renewal with the player manager ID, club, deadline, salary, term and probation flag. |
| `manager_changes() -> Option<Vec<ManagerChangeV1>>` | Each recorded appointment or departure has a date, club, previous and next manager IDs, and a `ManagerChangeReasonV1` code. A move can produce separate records for the two clubs. |
| `answer_manager_offer(&offer, accept) -> Option<bool>` | Queues the current single-player messenger's standard acceptance or decline for the offer's snapshot index, club and creation date. |

Dates are Gregorian days from CE, where 0001-01-01 is 1. Salaries are annual game currency amounts before display formatting. Raw absent IDs are `usize::MAX`. Raw absent contract dates are `i32::MIN`. Raw profile names are borrowed for the current callback. The safe profile wrapper owns its name and uses `Option` for club and contract end.

An outer `None` means an unsupported host. An empty list or `Some(None)` for a singleton means the host supports the query and the current snapshot has no matching data. Read from an active game and refresh the displayed offers from the current save before acting. For replies, `Some(false)` means the client did not queue the request. `Some(true)` confirms queueing. Use a later snapshot to confirm the outcome. The server checks the owner, offer identity, deadline and reply option. A forced offer cannot be declined. A successful acceptance schedules the existing next-day move.

## 7. Server context (`StableServerCtx`)

### 7-1. Lifecycle (`StableServerExtension`)

```rust
fn on_server_start(&self, ctx: &mut StableServerCtx<'_>);        // server boot
fn before_management_tick / after_management_tick(&self, ctx);   // around date progression
fn handle_command(&self, ctx, cmd: &StableCommand<'_>) -> CommandResultV1;  // client commands
```

`StableCommand { command: &str, payload: &[u8], sender_player_id, sender_team_id }` — `cmd.reply_target()` picks the reply target (`Player` > `Team` > `Broadcast`). Return `Handled` to stop propagation to other mods.

Command round trip:

```rust
// Server
fn handle_command(&self, ctx: &mut StableServerCtx<'_>, cmd: &StableCommand<'_>) -> CommandResultV1 {
    if cmd.command != "remember_note" { return CommandResultV1::Pass; }
    ctx.save_set_bytes("note", cmd.payload);
    ctx.emit_event(cmd.reply_target(), "note_saved", b"ok");
    CommandResultV1::Handled
}
// Client (update hook)
ctx.send_command("remember_note", b"hello");
for ev in ctx.take_events() { if ev.event == "note_saved" { /* ... */ } }
```

### 7-2. Mod save data (authoritative)

The server can read the authoritative namespace in `on_server_start`. Snapshot and roster readiness queries are client APIs.

`save_version / save_set_version`, `save_contains_key`, `save_get_bytes / save_get_string`, `save_set_bytes / save_set_string`, `save_remove_key`, `save_keys`.

### 7-3. Settings documents (apply to later matches)

`setting_get_json(target, path)` / `setting_set_json(target, path, json)` plus sugar `setting_get / setting_set` for `i64`, `f64`, `bool`, `string`. Targets include `GameSetting`, `ItemSetting`, `AutoPatch` (0.6.4+) and `SoloRank` (0.8.0+). Atomic reject on violation.

**`AutoPatch` (0.6.4+)** is the save's balance auto-patch configuration — the same numbers the database editor's auto-patch settings edit. It lives in the save, so only the server can read it (the client read returns `None`). A write applies from the next generated patch; an all-zero document counts as unset and falls back to the defaults, as in the editor.

| Fields | Meaning |
|---|---|
| `{major\|minor}_{weak\|normal\|strong}_{nerf\|buff}_count` | How many champions a patch nerfs / buffs, by patch size and the save's patch intensity |
| `meta_stale_bonus_threshold` / `meta_stale_bonus_count`, `meta_stale_high_threshold` / `meta_stale_high_bonus_count` | Once this many champions have stayed in the meta for 3+ patches, add this many nerf and buff targets (two tiers) |
| `unpicked_{major\|minor}_{min\|max}_count`, `unpicked_buff_repeat_count` | How many long-unpicked champions a patch buffs, and how many times that buff is applied |
| `repeat_medium_streak_threshold` / `repeat_medium_count`, `repeat_high_streak_threshold` / `repeat_high_count` | A champion that stays meta or unpicked for this many patches in a row has its change applied this many times |

#### Settings writes and item values (0.8.1)

A write that changes `GameSetting` or `ItemSetting` is sent to connected clients, and replays recorded before the write keep playing with the earlier values. Writing the value that is already there does nothing. Each write that changes a value stores the earlier values in the save for those replays, so settle on one value instead of changing it back and forth on every load.

Once a career's item settings have been changed, by a server mod or by editing the database during the career, the career keeps the saved values, `next_tier` paths and order of the items it already has. Loading the career does not replace them with newer ones from an item mod or a game update. Items the career does not have yet, from a mod enabled later or from a new game version, are still added and linked from their `previous_tier` items.

An entry that you remove from `mod_items` comes back the next time the career loads. If an item should no longer be used, stop registering it in the mod that adds it. Careers that already have the entry keep it, but it is inactive and can no longer be bought.

#### Solo rank match generation (0.8.0, ABI 12)

On the server, set the number of matches generated per eligible region per new date. Apply the setting on each server start. The override lasts for the current session and stays out of the save. Previously scheduled matches, including dates in the seven-day presimulation window, keep their original counts.

```rust
use mod_api_stable::SettingTargetV1;
let target = SettingTargetV1::SoloRank;
let field = "daily_matches_per_region_override";
if ctx.setting_get_json(target, "").is_some() {
    let _applied = ctx.setting_set_i64(target, field, 2);
}
// To restore the default, call ctx.setting_set_json(target, field, "null").
```

A supported server returns `{"daily_matches_per_region_override":null}` by default, which draws 6 to 8 matches per eligible region and day. Accepted overrides are integers from 1 through 8. Invalid writes return false and preserve the current setting. Older hosts return None on reads and false on writes. Client reads return None. The existing solo rank option and tutorial rules still control eligibility.

A whole-document write must contain exactly the `daily_matches_per_region_override` field.

### 7-4. Record documents (authoritative writes)

- Dedicated sugar: `team_get_json / team_set_json / team_get_string / team_set_string / team_get_i64 / team_set_i64` — and the same six for `athlete_*`.
- Generic: `record_ids(kind)`, `record_get_json / record_set_json(kind, id, path, …)`, `record_get_string / record_set_string` — every server-✅ kind in the table above.
- **Cross-record invariants are your responsibility** — this is raw document editing. Where a validated compound operation exists, prefer the typed API (news, transfers).

```rust
// Rename a league
let league_id = ctx.record_ids(RecordKindV1::League)[0];
ctx.record_set_string(RecordKindV1::League, league_id, "name", "Modded Super League");
```

When writing `Tournament.prize_money`, assign positive amounts only to places the tournament format actually ranks. A positive entry past the last available place can prevent the entire payout and leave the competition unfinalized, even after the final. Use zero for unused trailing entries.

### 7-5. News injection

`news_push(team_id, title, content, author) -> bool` — publishes a simple article to that team's news feed, dated with the in-game clock; syncs to the client through the normal pipeline. `title` / `content` accept literals or i18n keys (`"#asset/my_mod/text/news?my.key"`).

### 7-6. Management events (pull model)

```rust
fn after_management_tick(&self, ctx: &mut StableServerCtx<'_>) {
    let cursor = ctx.save_get_string("ev_cursor").and_then(|s| s.parse().ok()).unwrap_or(0);
    for ev in ctx.management_events_after(cursor) {
        match ev.kind {
            Some(ManagementEventKindV1::MatchFinished)     => { /* parse ev.payload_json */ }
            Some(ManagementEventKindV1::TransferCompleted) => { /* ... */ }
            Some(ManagementEventKindV1::SeasonRollover)    => { /* ... */ }
            None => {}                                   // future kind — skip
        }
        ctx.save_set_string("ev_cursor", &ev.seq.to_string());
    }
}
```

| Kind | When | payload_json |
|---|---|---|
| MatchFinished | **Every** match result lands (player matches and background sims share one path) | `{"match_id", "winner_team_id", "loser_team_id", "team1_id", "team2_id", "team1_score", "team2_score"}` |
| TransferCompleted | A transfer/signing completes | `{"athlete_id", "from_team_id" (null = free-agent signing), "to_team_id"}` |
| SeasonRollover | A season schedule is generated (including a new game's first season) | `{"year"}` |

The host keeps a bounded backlog (most recent 256) — polling every management tick loses nothing. Keep your cursor (`seq`) in mod save data.

### 7-7. Forced transfers

`force_transfer(athlete_id, to_team_id, transfer_fee: f64) -> bool`

- **Contracted athlete**: moves immediately. Past contract recorded; buyer pays the fee, seller receives it (finance reports included); transfer news on the seller's feed; `TransferCompleted` event; solo-rank region of the target league ensured. Contract terms (salary, end date) carry over.
- **Free agent**: signed on a fair-salary contract; the fee is ignored.
- Returns `false` for unknown athlete/team, or if the athlete is already on the target team.
- **Deliberately skipped** (this is a forced operation): budget checks (the buyer can go negative), installments, resale clauses, incentive negotiation.

### 7-8. Misc

`player_team_id(player_id) -> Option<usize>` — the team of a connected human player.

---

## 8. Draft & build hooks

### 8-1. Draft hook (`StableDraftHook`)

```rust
fn id(&self) -> String;
fn priority(&self) -> i32;   // lower runs earlier in the score chain

fn score_ban / score_pick(&self, ctx: &StableDraftContext<'_>, candidate: usize, base_score: f32)
    -> StableDraftDecision;  // Pass | Add(delta) | Replace(score)

fn decide_ban / decide_pick(&self, ctx: &StableDraftContext<'_>) -> Option<usize>;  // full override

fn decide_positions(&self, ctx: &StableDraftContext<'_>) -> Option<Vec<usize>>;  // 0.6.4+  lane assignment override
```

- **score**: called per candidate; adjusts the built-in AI's score. Final selection still uses difficulty-based top-k randomness.
- **decide**: return `Some(champion_id)` to **lock in that exact champion** — bypasses scoring and top-k randomness entirely. Ids outside the candidate pool (banned/taken/unavailable) are ignored and selection falls back to normal scoring. If several hooks decide, the last one wins.
- **positions (0.6.4+)**: once an AI team's picks are in, it assigns them to lanes, and `ctx.phase()` is `Position`. Return one index into `ctx.ally_picks()` per lane slot of `ctx.slot_lanes()`, in slot order. A decision replaces the whole assignment, and anything but a complete permutation is ignored. If several hooks decide, the last one wins; `None` keeps the engine's assignment. Score hooks never see the `Position` phase. From 0.8.1 it also runs when the player delegates the lane swap to the head coach; the result is a preview, and the player's final order is what counts.
- Scores are `f32` (draft runs outside the deterministic sim zone).

`StableDraftContext`:

| Method | Description |
|---|---|
| `phase() -> Option<DraftPhaseV1>` (Ban / Pick / Position 0.6.4+), `difficulty()`, `is_explore()` | Phase info |
| `available_champions()`, `ally_bans() / enemy_bans()`, `ally_picks() / enemy_picks()` | Candidate/ban/pick id slices |
| `champion_briefs() -> &[ChampionBriefV1]` | The identity array those ids index into |
| `champion_name(id)`, `champion_category(id)`, `champion_tags(id)`, `champion_stat / champion_growth(id)` | Candidate identity |
| `ally_athletes() / enemy_athletes() -> &[usize]` **0.6.4+** | Athlete ids of each lineup, in lane-slot order (empty when unknown). The hook has no record access itself — read the athletes you need through the record APIs (`RecordKindV1::Athlete`) in a server hook and keep them in your mod |
| `ally_team() / enemy_team() -> Option<usize>` **0.6.4+** | Team ids |
| `slot_lanes() -> Vec<LaneV1>` **0.6.4+** | The lane of each slot `decide_positions` fills (`Position` phase only) |

```rust
// "If an assassin is still available, ban it first."
fn decide_ban(&self, ctx: &StableDraftContext<'_>) -> Option<usize> {
    ctx.available_champions().iter().copied()
        .find(|&id| ctx.champion_category(id) == Some(ChampionCategoryV1::Assassin))
}

// 0.6.4+  "An AI team that picks my champion always plays it in the jungle."
fn decide_positions(&self, ctx: &StableDraftContext<'_>) -> Option<Vec<usize>> {
    let mine = ctx.ally_picks().iter().position(|&id| ctx.champion_name(id) == Some("my_mod_stalker"))?;
    let jungle = ctx.slot_lanes().iter().position(|&lane| lane == LaneV1::Jungle)?;
    let mut order: Vec<usize> = (0..ctx.ally_picks().len()).collect();   // everyone else in pick order
    order.swap(mine, jungle);
    Some(order)
}
```

#### Draft context: origin and match identity (0.8.1, ABI 14)

| Method | Description |
|---|---|
| `source() -> DraftSourceV1` | `MatchDecision`: a decision used in the match. `CoachAdvice`: a head coach recommendation for the player. `Unknown`: an older game, or a call the game did not label. `InternalEvaluation` is reserved |
| `match_kind() -> DraftMatchKindV1` | `Tutorial`, `Normal`, `Practice`, `SoloRank` or `Unknown` |
| `match_id() -> Option<u64>` | Match id within the current career and match kind |
| `set_index() -> Option<u64>` | Zero-based set number |
| `draft_context_id() -> Option<u64>` | An id shared by both teams, every turn and the coach advice of one set. It lasts for the current session: a reloaded or rebuilt set gets a new id |

- **Head coach advice calls the same hooks.** It builds a score list as well as the recommendation, so `score_ban` / `score_pick` can run even when your `decide_ban` / `decide_pick` returns a champion. If your mod counts decisions or keeps state per draft, check `source()`.
- `is_explore()` is the AI's exploration setting, not the origin of the call. It can be `true` in a real practice match.
- Older games return `Unknown` and `None`. Declare `requires = 14` if your mod cannot work without these values.

### 8-2. Item build hook (`StableItemBuildHook`) — 0.5.4+

Decides which **final items** the AI targets for a player. It runs once per player when a match's builds are picked, after the team's personal-tactics overrides have been applied — so this is the hook to use when your mod adds items and wants them actually built.

> **Rebuild with the 0.8.1 SDK.** A module built with an earlier SDK never exported its item build hooks, so `add_item_build_hook` had no effect. No `requires` value is needed for the fix: a rebuilt module also registers its hooks on 0.8.0.

From 0.8.1 the hook applies to regular matches, solo rank, composition tests and the all-star match. Solo rank calls it once, when the match is scheduled, and stores the build. Replays use the stored build and do not call the hook again.

```rust
fn id(&self) -> String;
fn priority(&self) -> i32;

fn score_item(&self, ctx: &StableItemBuildContext<'_>, candidate: usize, base_score: f32)
    -> StableDraftDecision;   // Pass | Add(delta) | Replace(score)

fn decide_build(&self, ctx: &StableItemBuildContext<'_>) -> Vec<usize>;   // full override
```

- **score**: called for every selectable final item (tier 4+); adjusts the engine's ranking. `base_score` is `1.0` for items the engine already picked and `0.0` otherwise.
- **decide**: return the exact item indices to build. An empty vec keeps the engine's build; indices outside the item list are dropped. If several hooks decide, the **highest priority** wins (ties go to load order).
- `candidate` and the returned indices index into `ctx.item_keys()`. Resolve your own items by key with `ctx.item_index("my_mod_blade")` — never hardcode a number, because the item list grows and reorders with mods.

`StableItemBuildContext`:

| Method | Description |
|---|---|
| `team()`, `lane() -> Option<LaneV1>`, `champion_key() -> &str` | Who this build is for |
| `item_count()`, `item_keys() -> Vec<&str>`, `item_key(i)` | Every selectable item, in engine order |
| `item_index(key) -> Option<usize>` | Look an item up by key |
| `item_category(i) -> Option<ItemCategoryV1>`, `item_tier(i) -> Option<usize>` | Candidate metadata |
| `base_build() -> &[usize]` | The engine's current pick |
| `ally_champions() / enemy_champions() -> Vec<&str>` | Both team compositions |

```rust
// "Supports build my support item first; everyone else keeps the engine's build."
fn decide_build(&self, ctx: &StableItemBuildContext<'_>) -> Vec<usize> {
    if ctx.lane() != Some(LaneV1::Support) { return Vec::new(); }
    let Some(mine) = ctx.item_index("my_mod_aegis") else { return Vec::new() };
    let mut build = vec![mine];
    build.extend(ctx.base_build().iter().copied().filter(|&i| i != mine));
    build.truncate(4);   // four item slots
    build
}
```

---

## 9. Player input AI (`StablePlayerAi`)

```rust
fn clone_box(&self) -> Box<dyn StablePlayerAi>;
fn id(&self) -> String;
fn priority(&self) -> i32;
fn matches(&self, init: &StableAiInit) -> bool;   // which players to attach to
fn think(&mut self, ctx: &mut StableAiContext<'_>, base_input: Option<InputV1>) -> Option<InputV1>;
```

`StableAiInit { player_id, athlete_id, team, lane: Option<LaneV1>, champion_name }`.
`think` runs every tick — `None` keeps the built-in input, `Some` replaces it. **It must be a pure decision function** (determinism).

`StableAiContext`:

| Method | Description |
|---|---|
| `player_id / athlete_id / team / lane / champion_name / tick` | Own identity & time |
| `hp() / max_hp() / hp_ratio_percent() / is_hp_below_percent(p)` | Own champion HP |
| `is_valid_input(&InputV1)` | Pre-validate an input (range, cooldowns, …) |
| `run_away_input() / run_away_without_skill_input() / recall_input() / is_safe_to_recall()` | Built-in behavior inputs |
| **`sim() -> Option<StableSim>`** | **Read-only view of the whole simulation** — every read from §4 works; mutations are inert. `None` on game versions older than this feature |

Building inputs: `InputV1::move_to(x, y)`, `InputV1::return_home()`, `InputV1::action(InputKindV1::{Attack, Skill, Skill2, Ult}, InputTargetV1 { ... })`.

```rust
fn think(&mut self, ctx: &mut StableAiContext<'_>, base: Option<InputV1>) -> Option<InputV1> {
    let my_id = ctx.player_id();
    if let Some(sim) = ctx.sim() {
        // Ult the lowest-HP enemy champion when the ult is ready.
        let player = sim.get_player(my_id)?;
        let me = player.champion()?;
        let ult_ready = player.cooldowns()?.3 == 0;
        if ult_ready {
            let target = (0..sim.champion_count())
                .map(|i| sim.champion_id_at(i))
                .filter_map(|id| sim.get_entity(id))
                .filter(|e| e.team() != me.team() && e.is_alive())
                .min_by_key(|e| e.hp().0)?;
            let input = InputV1::action(InputKindV1::Ult, InputTargetV1 {
                kind: InputTargetKindV1::Target.code(), target_id: target.id(),
                ..Default::default()
            });
            if ctx.is_valid_input(&input) { return Some(input); }
        }
    }
    base   // otherwise keep the built-in AI
}
```

---

## 10. Value types

### `StatV1` (all `usize`)
`attack, magic_power, hp, defence, magic_resistance, move_speed, hp_regen, stack, crit_chance`

### `BuffV1`
Constructors: `BuffV1::named(name)` (permanent), `BuffV1::timed(name, ticks)`. Names are capped at 64 bytes; read/write with `name()` / `set_name()`.
- Duration: `duration_kind` (BuffDurationV1: Permanent / Time / WithShield), `duration_tick`
- Flat (i32): `attack, magic_power, defence, hp, hp_regen, magic_resistance, vamp, crit_chance`
- Percent multipliers (i32): `attack_mult, magic_power_mult, defence_mult, magic_resistance_mult, hp_mult, move_speed_mult, attack_speed_mult, skill_cooldown_mult, ult_cooldown_mult, radius_mult`
- Special (usize): `damage_reflect, damaged_amplify, damaged_reduce, defence_penetration, magic_resistance_penetration, toughness, heal_reduce, range, base_attack_enemy_max_hp_damage, self_max_hp_damage, skill_enemy_max_hp_damage, dot_amplify, base_attack_damaged_reduce, skill_damaged_reduce`
- Flags (bool): `cc_immune, undying, ignore_wall`

### `CcV1`
`kind` (CcKindV1 code), `tick` (duration), `dx / dy / speed / target` (forced-movement kinds), 64-byte name (`name()` / `set_name()`).
Constructors: `CcV1::stun(ticks)`, `CcV1::of_kind(CcKindV1, ticks)`.

### `InputTargetV1`
`kind` (InputTargetKindV1: None / Target / Dir / Pos), `target_id`, `dir_x / dir_y` (i64), `x / y` (u64).

### `InputV1`
`kind` (InputKindV1: Move / Return / Attack / Skill / Skill2 / Ult), `target: InputTargetV1`, `x / y` (for Move). Constructors: `move_to`, `return_home`, `action`.

### `KillLogV1`
`tick, killer_team, killer_position, killed_position, assist_count, assist_positions[4]` (positions are lane indices).

### `ProjectileInfoV1`
`x, y, caster_id, team, is_end`.

### `SimOriginV1`
`kind` (SimOriginKindV1 code), `match_id`, `replay_id`, `set_index` — ids are `u64::MAX` when not applicable (a practice match has no match id; only replays have a replay id).

### `CooldownV1` (0.6.4+)
`remaining` (ticks — the counter `cooldowns()` reports), `cooltime` (the full cycle after cooldown reduction), `max_charges`, `charges` (uses available now), `next_charge_ticks` (0 once every charge is ready), `unlocked` (`false` while the slot is level-locked — skill2 before level 3, ult before level 5 — or has no action). Charges follow the engine model: the full `cooltime` refills `max_charges` uses, and one use costs `cooltime / max_charges`.

### `UnitAttackV1` (spawned-unit attack profile; `Default` = a plain melee attack)
`attack_ratio` (% of the unit's attack stat, 100 = 1×), `attack` (flat bonus), `range`, `cooltime`, `duration`, `start_timing`, `cancelable`, `attack_type` (code).

### `ProjectileSpawnV1` (`Default` provided)
`caster_id, team, x, y, radius, speed, move_kind` (Target / Linear), `target_id` (Target), `target_x / target_y, penetrate` (Linear), `attack_type, casting_type, casting_target` (hit filter).

### `ChampionBriefV1`
`name: StrV1`, `category` (code; unknown = `u32::MAX`), `tag_count`, `tags[12]`, `stat`, `growth`.

### `StableSpriteParams` (draw wrapper; `Default` provided)
`x, y, z, rot, flip_x, flip_y, pivot_x, pivot_y, uv: (x, y, w, h normalized — (0,0,1,1) = whole texture), sample_nearest`.

### Wrapper-owned types
`StableUiEvent { kind, path, payload_json }` · `StableModEvent { event, payload }` · `StableManagementEvent { seq, kind, payload_json }` · `StableChampionBrief { name, category, tags, stat, growth }` · `StableInputEvent { kind, key }` · `StableDraftDecision { Pass | Add(f32) | Replace(f32) }` (also used by the item build hook) · `StableEventTarget { Broadcast | Player(id) | Team(id) }` · `StableCommand` · `StableEffectSpec` · `StableItemBuildContext` · `StableEntityView` (0.6.4+, §3-3).

---

## 11. Enum codes

All enum codes are `u32` and append-only — treat unknown codes as "skip".

| Enum | Variants |
|---|---|
| `ChampionCategoryV1` | Melee, Range, Magician, Util, Assassin, Tank = 5 (ABI 11) |
| `ChampionTagV1` | Ad, Ap, Heal, Shield, Dot, Cc, Range, Melee, Tank, Magic |
| `ItemTagV1` | Ad, Ap, AttackSpeed, Defense, MagicResistance, Hp, DefensePenetration, Vamp, HealReduce, ShieldBreak, MoveSpeed, AttackRange, Shield, HpPercentDamage, AsDebuff, ReflectDamage, Toughness, MrDebuff, RangeDamage, MrPenetration, CooltimeReduce, DotDamage, HpRegen, MyHpPercentDamage, ShareDamage, Range |
| `ItemCategoryV1` | Ad, AttackSpeed, Defense, MagicResistance, Magic, Hp, Support (0.5.4+) |
| `AttackTypeV1` | BaseAttack, Skill, Dot, DotIgnoreShield, Item, Well |
| `DamageTypeV1` | Ad, Ap, Fixed |
| `CastingTypeV1` | Targeting, Position, Direction, None |
| `CastingTargetV1` | Ally, AllyChampion, AllyChampionInCc, AllyNotSelf, AllyOnlySelf, Enemy, EnemyWithoutTower, EnemyChampion, EnemyChampionInCc, EnemyChampionRecentlyAttacked, Both, BothWithoutTower, BothChampion, None |
| `LaneV1` | Top, Jungle, Mid, Bottom, Support |
| `CcKindV1` | Airborne, Stun, Bind, BlockAttack, BlockSkill, BlockMoveSkill, ForceMove, Taunt, Fear, Charm, Animation |
| `BuffDurationV1` | Permanent, Time, WithShield |
| `InputTargetKindV1` | None, Target, Dir, Pos |
| `InputKindV1` | Move, Return, Attack, Skill, Skill2, Ult |
| `EventTargetKindV1` | Broadcast, Player, Team |
| `CommandResultV1` | Pass, Handled |
| `SceneKindV1` | Loading, Title, NewGame, DatabaseEdit, InGame, GameTest, Room, Lobby, Exhibition = 8 (ABI 13) |
| `UiEventKindV1` | Click, RightClick, CheckboxSelect, TreeViewSelect, TreeViewRightClick, TreeViewMove, TextEditComplete, Remove, Custom, Changed |
| `DraftPhaseV1` | Ban, Pick, Position (0.6.4+) |
| `DraftSourceV1` (ABI 14) | Unknown = 0, MatchDecision = 1, CoachAdvice = 2, InternalEvaluation = 3 (reserved) |
| `DraftMatchKindV1` (ABI 14) | Unknown = 0, Tutorial = 1, Normal = 2, Practice = 3, SoloRank = 4 |
| `DifficultyV1` | Easy, Normal, Hard |
| `DraftDecisionKindV1` | Pass, Add, Replace |
| `AiDecisionKindV1` | Pass, Replace |
| `GameModeKindV1` | Moba, SingleLane, DeathMatch |
| `ManagerChangeReasonV1` (ABI 12) | Fired = 0, Relegated = 1, PlayerArrived = 2, PlayerLeft = 3, Appointed = 4 |
| `ManagerContractDemandV1` (ABI 12) | Standard = 0, Raise = 1, Budget = 2 |
| `SettingTargetV1` | GameSetting, ItemSetting, AutoPatch (0.6.4+), SoloRank = 3 (ABI 12) |
| `RecordKindV1` | Team, Athlete, League, Tournament, Staff, MatchNormal, MatchPractice, MatchTutorial, MatchSoloRank, LeagueCompetition, TournamentCompetition, SoloRankMatch, KnowledgeBase, YearSchedule, Match, MatchReplay |
| `TextAlignXV1` / `TextAlignYV1` | Left, Center, Right / Top, Center, Bottom |
| `ProjectileMoveKindV1` | Target, Linear |
| `ManagementEventKindV1` | MatchFinished, TransferCompleted, SeasonRollover |
| `SimOriginKindV1` | Unknown, ServerPresim, ClientMatchView, ClientSpectate, ClientReplay, Tool |
| `ClientSceneKindV1` | Main, Lineup, StadiumEntrance, Match, MatchResult, LockerRoom, InGame, Prologue, PrologueFirst, TutorialMorgad, TutorialSerpen, Tutorial5v5, ChampionshipCelebration, AwardsCeremony, SetFeedback = 14, MvpHighlight = 15 (ABI 13) |
| `InputEventKindV1` | KeyPressed, KeyReleased |
| `SkillSlotV1` (0.6.4+) | Attack, Skill, Skill2, Ult |
| `EntityKindV1` (0.6.4+) | Champion, Minion, Jungle, Epic, Serpen, Tower, Nexus, Summon |

---

## 12. Availability matrix

| Surface | on_init / update hooks | UI event handlers | pre/post_render | AI think (`sim()`) | Match/effect callbacks |
|---|---|---|---|---|---|
| UI reads (exists/text/rect/tree/state) | ✅ | ✅ | ✅ | — | — |
| UI writes (spawn/props/state/remove/register) | ✅ | ✅ | ❌ returns false | — | — |
| `draw_*` | ❌ | ❌ | ✅ | — | — |
| Audio | ✅ | ✅ | ✅ | — | — |
| Keyboard snapshot | ✅ | ✅ | ✅ | — | — |
| Scene kind / NewGame accessors | ✅ (right scene) | ❌ (no scene; play-option JSON slots ✅ from 0.8.1) | reads only | — | — |
| Save / net / management data (client) | ✅ (InGame) | ❌ | reads ✅ / writes ❌ | — | — |
| Sim reads | — | — | — | ✅ | ✅ |
| Sim mutation / spawns / strategy writes | — | — | — | ❌ inert | ✅ |
| Server surface | (in server hooks) ✅ | — | — | — | — |

---

## 13. Debugging

- **Logs**: `host.log(LogLevel::..., msg)` writes to the game log — `%APPDATA%\TeamSamoyed\TeamfightManager2\data\log.log` (also the place to look when your mod got disabled by a panic; the panic message is recorded there).
- **Sim visualization**: `debug_draw_line` / `debug_draw_circle` from any sim callback draw over the match view in world coordinates.
- **UI exploration**: walk the live tree with `ui_child_names("")` downward, and identify nodes with `ui_runner_name` — faster than guessing paths.
- **Failure probes**: almost every call returns `Option`/`bool`. When something "does nothing", check the return value first — a `false`/`None` usually means wrong context (see the availability matrix), wrong path, or a schema-rejected write.

## 14. Pitfalls & FAQ

- **Handles and contexts are call-scoped.** Re-acquire entities/players in each callback; a stale handle is a graceful failure, not UB.
- **A panic disables your mod.** `unwrap`/`assert` in a hook kills your mod, not the game. Handle failures.
- **Determinism violations** (clocks, HashMap iteration order, mutable statics, threads inside sim callbacks) break replays and multiplayer sync. Derive an `StdRng` from the provided `rng_seed`.
- **Raw record writes** are schema-validated only. Editing match records directly can disagree with standings — for match outcomes use the match hook's `force_end` (updates standings properly); for transfers use `force_transfer`.
- **`entity_set_hp(0)` vs `deal_damage`**: the former kills silently (no stats/kill log); use the latter when it should count.
- **`deal_damage` is mitigated.** `ad`/`ap` are pre-mitigation, so a target with armor takes less than you passed. If you already did your own damage math, use `deal_damage_raw` — but then you also give up statistics and kill credit.
- **A shield is not a buff.** `entity_add_shield` grants an absorb layer; putting shield numbers in a `BuffV1` does nothing.
- **`entity` in `on_kill` / `on_damaged` / `on_assist` is your own champion**, not the other party. The killed entity arrives separately as `victim`.
- **`on_attack` fires for skills too.** Use `on_base_attack`, or gate on `attack_type`, for auto-attack-only effects.
- **A passive's `on_kill` is for champions.** Minion and jungle kills arrive in `on_unit_kill` (0.6.4+); epic monsters and the Serpen fire neither.
- **`can_activate` / `target_constraint` steer the AI, not the cast.** A `StablePlayerAi` input still casts the action — if the effect must never happen, check the condition in `apply` as well.
- **Item indices are not stable across mod sets.** Resolve by key (`ctx.item_index("...")`) inside the item build hook.
- **A new champion has no lane identity** until it accumulates match history — give it a `lane_prior` or the draft AI will treat every lane as equally plausible.
- **`play_view_effect` / `play_sfx` show only in a watched match** — same rule as the floating numbers (§4-8). And the effect name must match a client view-effect binding; a typo silently draws nothing.
- **Draw order is all about z.** Some screens use high z for the game's own UI; if your overlay is invisible, raise z (5000+).
- **`Match*` record ids are per-category** (Normal #4 ≠ Practice #4). The server-side `Match` kind is one flat table.
- **Where is the tick clock?** Everything time-like in the sim is ticks at 60/s. Client hooks get wall-clock `dt_micros` instead — do not mix the two.
