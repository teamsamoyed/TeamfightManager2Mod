# Actions

`attack`, `skill`, `skill2`, and `ult` use `DataActionDef`.

## Shape

```json
{
  "action_name": "skill",
  "description": "#asset/my_mod/text/champion?description.my_mod_fire_mage.skill",
  "duration": 20,
  "cooltime": 240,
  "start_timing": 10,
  "cancelable": true,
  "range": 65000,
  "growth_range": 0,
  "casting_type": "Direction",
  "casting_target": "Enemy",
  "attack_type": "Skill",
  "can_use_with_move": false,
  "effect": {
    "type": "LinearProjectile",
    "name": "fire_skill",
    "speed": 4200,
    "range": 65000,
    "applied_target": "Enemy",
    "applied_effects": []
  }
}
```

## Fields

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| `action_name` | string | `""` | Animation tag and patch type name. Prefer `attack`, `skill`, `skill2`, `ult`. |
| `duration` | integer | `0` | Total action duration in simulation ticks. |
| `cooltime` | integer | `0` | Cooldown in ticks. |
| `start_timing` | integer | `0` | Tick inside the action when the effect fires. |
| `cancelable` | boolean | `false` | Whether the action can be interrupted. |
| `range` | integer | `0` | Base cast/effect range. |
| `growth_range` | integer | `0` | Additional range per level. |
| `casting_type` | `CastingType` | `Targeting` | How player/AI input selects a target. |
| `casting_target` | `CastingTarget` | `Ally` | Which entity types can be selected. Usually set this explicitly. |
| `attack_type` | `AttackType` | `BaseAttack` | Damage classification used by combat systems. |
| `can_use_with_move` | boolean | `false` | Whether the action can be used while moving. |
| `description` | string | `""` | Plain text or i18n key. i18n keys should include the full `#asset/...?...` form. |
| `effect` | `DataEffectDef` or null | null | What happens at `start_timing`. |

## Values in Descriptions

From 0.8.1 a description can show the current numbers of its own action. They follow balance patches, so the text never goes stale. Older games show these placeholders as written, so set the [`base` requirement](../mod-package.md#base-game-version-dependency) to `">=0.8.1"` if you use them.

### Any value: `{Effect.field}`

Write the effect `type` and the field name exactly as they appear in your file.

| Placeholder | Shows |
| --- | --- |
| `{Attack.damage}` | `damage` of the first `Attack` effect |
| `{Attack.attack_ratio}` | its coefficient |
| `{Attack#2.attack_ratio}` | the coefficient of the second `Attack` effect |
| `{ApAttack.attack_ratio}` | the coefficient of the first `ApAttack` effect |
| `{Stun.duration}` | stun length in seconds |
| `{AddBuff.move_speed_mult}` | a stat of the first `AddBuff` |
| `{AddBuff.duration}` | how long that buff lasts, in seconds |
| `{RangeEffect.radius}` | the radius of the area |

- Effects are counted from the start of the action, including effects nested in projectiles, areas and `Combine`.
- Time fields (`duration`, `tick`, `period`, `delay`, ...) are shown in seconds: 60 ticks becomes `1.0`.
- Distance fields (`range`, `radius`, `width`, ...) are divided by 1000.
- Values are shown without a minus sign, so write the direction in words: "slowed by {AddBuff.move_speed_mult}%".
- A name that does not exist stays in the text as written, which makes typos easy to spot.

```json
"description": "Throws a spear that deals {Attack.damage} + {Attack.attack_ratio}% physical damage and {ApAttack.attack_ratio}% magic damage, stunning for {Stun.duration}s."
```

### Short names

These read the first matching value of the action.

| Placeholder | Reads |
| --- | --- |
| `{Damage}` / `{Coef}` | first `damage` / `attack_ratio` |
| `{Heal}` / `{HealCoef}` | first `amount` / `ap_ratio` |
| `{Shield}` | amount of the first `Shield` |
| `{Slow}` / `{MoveSpeed}` | first `move_speed_mult`, without sign |
| `{Range}` / `{Radius}` | action `range` / radius of the first area effect |
| `{Tick}` | first `period`, in seconds |
| `{DotTime}` / `{DotTick}` | `duration` / `period` of the first `AddCasted` |
| `{Time}` / `{Duration}` | first buff length, otherwise the first `tick`, otherwise the action's own `duration` |

`{Time}` falls back to the length of the action itself. For a stun, use `{Stun.duration}`.

## Slots

Use these public slot names consistently:

- `attack`: basic attack.
- `skill`: first skill.
- `skill2`: second skill.
- `ult`: ultimate.

`action_name` may be any animation tag you provide, but using the same names keeps data, animation, and docs predictable.

## Targeting Tips

- `casting_type: "Targeting"` expects a target entity.
- `casting_type: "Position"` targets a location.
- `casting_type: "Direction"` targets a direction from the caster.
- `casting_type: "None"` needs no target input and often pairs with `AllyOnlySelf`, `None`, or area effects around the caster.

Set both the action's `casting_target` and any projectile/effect `applied_target` or `target`. The Rust default for target enums is `Ally`, which is rarely correct for damage projectiles.