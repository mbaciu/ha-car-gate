# Car gate for Home Assistant

Reliable control of a sliding or swing gate whose board has a single **step-by-step** input:
OPEN → STOP → CLOSE → STOP. This is how BFT boards work, and many others too. It needs one impulse
relay and two limit switches, for example a **Shelly Plus Uni** wired to the board.

The problem with a one-button gate is that HA never knows what the next press will do. This
package tracks the real position from the limit switches, remembers the last direction, and works
out how many presses are needed. It never presses a gate that is moving, and the remote always wins.

## What you get

| | |
|---|---|
| `lock.car_gate` | the gate as a lock (locked = closed, `jammed` = stopped halfway), so it works in any lock card / voice assistant |
| `script.car_gate_open` / `script.car_gate_close` | move to fully open / fully closed, verified by the limit switch |
| `script.car_gate_toggle` | one-button logic for a dashboard tap: closed → open, open → close, **moving → stop**, stopped halfway → close |
| `script.car_gate_stop` | stop a moving gate (does nothing at an end, where a press would start it) |
| `script.car_gate_move` | the engine: field `target: open \| closed`; max 2 presses, respects a stop by anyone, 30 presses/day budget |
| `script.car_gate_press` | one raw press, exactly like the remote |
| `input_select.car_gate_state` | `locked` / `unlocked` / `locking` / `unlocking` / `stopped` - the single source of truth |
| `input_select.car_gate_last_move_source` | who moved it last: `ha` / `remote` / `gate_auto_close` |
| `input_number.car_gate_open_time` / `_close_time` | measured travel times (learned on every full run) |
| `counter.car_gate_presses_today` / `_remote_moves_today` | daily counters |
| **Auto-close** | closes a gate left open or stopped for `input_number.car_gate_auto_close_minutes`, switch `input_boolean.car_gate_auto_close` |
| **Pedestrian retry** *(camera)* | if a close is interrupted while a person is in the zone, it closes again once the zone has been clear for 15 s (max 2 retries); with nobody there the stop is respected |
| **Car arriving** *(camera)* | a car drives in while the gate is open (more cars in the zone than when the gate started opening, held 5 s) → when the zone is clear it closes the gate; if someone got out it calls `script.car_gate_on_person_arrived` (empty hook - e.g. unlock your front door) |

## Install

1. Turn on packages in `configuration.yaml` (once):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Copy `packages/car_gate.yaml` into `/config/packages/`. If you have no camera zone, also copy
   `packages/car_gate_no_camera.yaml`.
3. Rename your hardware entities to these ids (Settings → Entities → the entity → ⚙ → Entity ID):
   - `binary_sensor.car_gate_closed_limit` - ON when the gate is **fully closed**
   - `binary_sensor.car_gate_open_limit` - ON when the gate is **fully open**
   - `switch.car_gate_impulse` - the relay on the board's step-by-step input. Set a **1 s auto-off on
     the relay itself** (Shelly: Output → Auto off), not in HA, so a lost network never holds it on.
4. Camera (optional): a [Frigate](https://frigate.video) zone named `parking` covering the
   driveway gives `binary_sensor.zone_parking_person_occupancy`, `sensor.zone_parking_person_count`,
   `sensor.zone_parking_car_count` and `sensor.zone_parking_car_active_count`.
5. Restart Home Assistant (Developer tools → YAML → Check configuration first).
6. Set once (Settings → Helpers):
   - **Car gate open time** / **close time**: your gate's travel time in seconds (stopwatch it, or open
     and close it once fully - they are measured on every full run).
   - **Car gate auto-close minutes**, and turn on **Car gate auto-close** if you want it.
7. Notifications: edit `script.car_gate_notify` and replace `notify.notify` with your phone
   (`notify.mobile_app_<phone>`) or your own notify script.

## How to control it

```yaml
action: script.car_gate_open          # or lock.unlock on lock.car_gate
action: script.car_gate_close         # or lock.lock
action: script.car_gate_stop
action: script.car_gate_toggle        # dashboard button
action: script.car_gate_move
data: {target: closed}                # open | closed
```

Read the state from `input_select.car_gate_state` (or `lock.car_gate`). Don't turn on
`switch.car_gate_impulse` directly in your own automations: HA can't know what a raw press does to a
gate halfway, so use the scripts (or `script.car_gate_press` if you really want one blind press).

## How it works

- **State** comes only from the limit switches: the automation "Car gate - state from limit switches" is
  the only writer of `input_select.car_gate_state`. Leaving an end = moving in that direction; no end
  reached within 40 s = `stopped`; reaching an end always resyncs.
- **Direction memory**: a 4-step board reverses the *last* direction after a stop, so HA records
  every direction it sees and every press it makes.
- **The remote always wins**: a movement HA did not cause cancels any running HA command.
  Remote presses while the gate is halfway are invisible to HA (no sensor changes); that gate is
  marked `stopped` after 40 s and auto-close takes care of it.
- **Safety**: max 2 presses per command, never presses while moving, 4 s settle time between
  presses, 30 presses/day budget, and a notification if the gate does not react.

Measured on a BFT board: about 22 s of travel, the gate leaves an end ~1.3 s after a press, and a
reversal from halfway takes at least ~10 s.

Reloading automations while the gate is moving shows it as "stopped" until it reaches an end.

## Licence

MIT
