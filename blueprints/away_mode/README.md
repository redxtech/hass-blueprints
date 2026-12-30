# away mode

blueprint file: [away_mode.yaml](away_mode.yaml)

simulates occupancy while you are away, secures locks, covers, devices, and climate entities when away mode turns on, and sends actionable security alerts on breaches.

## what it does

- runs four daily occupancy windows: morning (sunrise to midday), midday (midday to sunset), evening (sunset to bedtime), and overnight (bedtime to sunrise)
- randomizes transition start times around each window anchor and staggers individual device switches
- waits for the configured arming grace period, then turns off inactive scheduled devices and `always_off_devices`, locks `locks`, closes `covers`, and applies `climate_away_preset` to active `climate_entities`
- warns about open entry sensors on arming and monitors locks, covers, entry sensors, and motion sensors while away mode is on
- sends actionable notifications to home assistant companion app devices (`notify_devices`) with **Disable Away Mode** and **Relock Now** or **Close Now** actions, plus standard notifications to optional `notify_entities`
- automatically re-locks breached locks and re-closes breached covers after `auto_resecure_delay`, unless a lock is jammed or a cover reverses because of an obstruction
- reconciles scheduled devices and security states after a home assistant restart while away mode is active

## requirements

- home assistant `2024.10.0` or newer
- one `input_boolean` helper to toggle away mode

## how to use

1. copy `away_mode.yaml` to `/config/blueprints/automation/hass-blueprints/away_mode.yaml` on your home assistant host, or import the raw file URL from **Settings > Automations & scenes > Blueprints > Import Blueprint**.
2. open **Developer Tools > YAML** and select **Automations** to reload blueprints if you copied the file manually.
3. open **Settings > Automations & scenes > Blueprints** and create an automation from **Away Mode**.
4. select your `input_boolean` helper under **Away Mode Toggle**.
5. add any mobile app devices, scheduled devices, locks, covers, sensors, and climate entities you want to manage.
6. adjust timing and security options as needed, then save the automation.

## key options

| section | inputs | defaults |
| --- | --- | --- |
| top level | `away_toggle`, `notify_devices`, `notify_entities` | `away_toggle` required, notifiers `[]` |
| scheduled devices | `morning_devices`, `midday_devices`, `evening_devices`, `overnight_devices`, `always_off_devices` | `[]` |
| security and climate | `locks`, `covers`, `entry_sensors`, `motion_sensors`, `climate_entities`, `climate_away_preset` | entities `[]`, preset `away` |
| schedule timing | `midday_time`, `bedtime`, `randomization_window`, `min_device_interval`, `max_device_interval` | `12:00:00`, `22:30:00`, `30` min, `30` s, `240` s |
| security options | `arming_grace_period`, `auto_resecure_delay`, `sensor_alert_cooldown`, `critical_alerts`, `android_critical_channel` | `2` min, `5` min, `60` s, `true`, `alarm_stream` |

## notes

- climate entities that are off when away mode turns on stay off.
- turning off the away mode toggle stops breach monitoring and clears active breach notifications on mobile app devices.
