

The player has a rechargeable shield with two activation modes.

## Controls

| Key | Mode | Behavior |
| --- | --- | --- |
| `0` | Absorb | Activates the shield to absorb incoming damage. |
| `9` | Timed | Consumes the full shield and blocks all damage temporarily. |

The keys only activate shields when the terminal is closed.

## Absorb Mode

Absorb mode uses the shield as a damage pool.

- Maximum shield capacity: `20`
- Activation requires a full shield.
- Incoming damage is deducted from the shield first.
- Any damage remaining after the shield reaches `0` is applied to health.
- The shield remains active for up to `5 seconds`.
- Pressing `0` while the shield is not full does nothing.
- The shield does not refill when `0` is pressed.
- 3 seconds active + 2 seconds recharge delay + 7 seconds recharge = 12 seconds minimum before R can be used again
 
### Example

If the shield has `20` points and the player receives `8` damage:

```text
Shield: 20 -> 12
Health: unchanged
```
## Timed Mode

Timed mode is activated with the `9` key.

When activated:

1. The shield must be full: `20 / 20`.
2. The entire shield is consumed immediately.
3. The player becomes invulnerable for `3 seconds`.
4. All incoming damage is blocked during this period.
5. The ability cannot be activated again while active.
6. After 3 seconds, the shield begins its recharge delay.
7. After the 2-second delay, the shield refills over 7 seconds.

### Timed Mode Example

Before activation:

```text
Shield: 20 / 20
Health: unchanged
After pressing 9-
Shield: 0 / 20
Invulnerable: yes
Duration: 3 seconds
After delay shield gradually fills up
