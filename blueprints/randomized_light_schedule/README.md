# randomized light schedule

blueprint file: [randomized_light_schedule.yaml](randomized_light_schedule.yaml)

turns selected lights on around a start time or sunrise and off around an end time or sunset, using a fresh random offset for each event without helper entities.

## what it does

- turns configured `light` entities on around `start_time` (or sunrise) and off around `end_time` (or sunset)
- calculates a new random delay inside `target - offset` to `target + offset` every time a start or end event fires
- defaults to sunrise when `start_time` is blank and sunset when `end_time` is blank
- lets `use_sunrise` and `use_sunset` override any entered start or end time
- runs in `parallel` mode so overlapping start and end windows stay independent

## requirements

- home assistant `2024.10.0` or newer
- the built-in `sun` integration when using sunrise or sunset

## how to use

1. copy `randomized_light_schedule.yaml` to `/config/blueprints/automation/hass-blueprints/randomized_light_schedule.yaml` on your home assistant host, or import the raw file URL from **Settings > Automations & scenes > Blueprints > Import Blueprint**.
2. open **Developer Tools > YAML** and select **Automations** to reload blueprints if you copied the file manually.
3. open **Settings > Automations & scenes > Blueprints** and create an automation from **Randomized Light Schedule**.
4. select the light entities to control under **Lights**.
5. set **Start time** and **End time**, or leave them blank or enable **Use sunrise for start time** and **Use sunset for end time**.
6. set **Random offset** (up to 12 hours) and save the automation.

## inputs

| input | description | default |
| --- | --- | --- |
| `lights` | light entities to turn on and off | required |
| `start_time` | start time (leave blank for sunrise) | `null` |
| `use_sunrise` | override `start_time` with sunrise | `false` |
| `end_time` | end time (leave blank for sunset) | `null` |
| `use_sunset` | override `end_time` with sunset | `false` |
| `offset` | maximum random offset before or after each scheduled time, clamped at 12 hours | `00:30:00` |

## notes

- the automation holds each offset in memory during the delay instead of using helper entities.
- restarting home assistant during an active offset window cancels that in-flight event.
