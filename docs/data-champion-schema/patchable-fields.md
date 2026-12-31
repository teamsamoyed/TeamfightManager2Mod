# Patchable Fields

These are the numbers of an action that balance patches can read and change. Use the names on this page in the `levers` of a [`patch_profile`](champion-file.md#lane-preferences-and-auto-patch-profiles-080), for example `skill1.attack_ratio`.

To show an action's numbers in its description you do not need this page. See [Values in Descriptions](actions.md#values-in-descriptions), which has a full example.

## Action-Level Fields

Every `DataActionDef` exposes:

```text
cooltime
cooltime_use_count
range
duration
start_timing
```

## Effect-Level Fields

The action also exposes the fields of its effect.

| Effect | Patchable fields |
| --- | --- |
| `Attack`, `FixedAttack` | `damage`, `attack_ratio`, `hp_ratio`, `target_hp_ratio` |
| `ApAttack` | `damage`, `attack_ratio`, `hp_ratio` |
| `Heal` | `heal` (written as `amount` in your file), `attack_ratio`, `ap_ratio` |
| `Shield` | `shield` (written as `amount` in your file), `attack_ratio`, `ap_ratio`, `tick` |
| `Stun`, `Airborne`, `Bind`, `Taunt` | `duration` |
| `Fear`, `Charm` | `tick` |
| `Knockback` | `speed`, `tick` |
| `Pull` | `pull_speed`, `pull_tick` |
| `AddBuff`, `AddCasterBuff` | every stat of `buff_state` that is not zero, and `buff_duration` if the buff has a time limit |
| `Rush`, `RushTime`, `MoveTo`, `MoveToTarget` | `speed`, `range` |
| `RushMoveToBack` | `speed` |
| `LinearProjectile` | `speed`, `range`, `y_offset`, `projectile_radius` |
| `BackToCasterLinearProjectile` | `speed`, `range` |
| `ParabolicProjectile` | `travel_time`, `range` |
| `TargetProjectile`, `TargetProjectileFromProjectile` | `speed`, `y_offset` |
| `TargetSplashProjectile`, `AutoTargetProjectile` | `speed`, `range`, `y_offset` |
| `RangeProjectile` | `radius`, `delay`, `apply` |
| `LineRangeProjectile` | `width`, `length`, `delay`, `apply` |
| `RangePeriodProjectile` | `radius`, `tick`, `period`, `first_delay` |
| `ApplyInProjectile` | `tick` |
| `ShrinkingBarrier` | `start_radius`, `end_radius`, `shrink_per_tick`, `barrier_tick` (written as `tick` in your file), `edge_thickness` |
| `RangeEffect` | `radius` |
| `AddCasted` | `casted_duration`, `casted_period` (written as `duration` and `period` in your file) |

- An effect that holds other effects, such as a projectile, an area or `Combine`, also exposes the fields of the effects inside it.
- If two effects in one action have a field of the same name, the first one is used. In an action with two `Attack` effects, `damage` is the damage of the first.
- `radius` and `projectile_radius` need a `Circle` shape.

Effects not listed here still work in gameplay, but balance patches cannot change them.

## Action Names

Balance patches find an action by its slot (`attack`, `skill`, `skill2` or `ult`), not by its `action_name`. The `action_name` is the animation tag, so changing it after release breaks the animation lookup. Prefer the slot names:

```text
attack
skill
skill2
ult
```
