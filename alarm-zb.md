alarm-zb
Zigbee variant of `alarm.yaml` on an ESP32-C6. Same LED, select and effects
(`packages/alarm_state.yaml`), but no Wi-Fi and no ESPHome HA API: it joins
HA as a Zigbee router (ZHA or Zigbee2MQTT). Flash over USB; there is no OTA.

# Pins
    Pin  | func
  GPIO21 | RGB LED (i2s_clockless_led_strip, GRB, 1 led)
  GPIO8  | I2C SDA, BME280 @0x76 (strapping pin, pull-up is fine)
  GPIO9  | I2C SCL (strapping/BOOT pin, pull-up is fine)

# Zigbee entities
- `Alarm Level` (number, Analog Output): 0 = Off, 1 = None, 2 = Yellow,
  3 = Red. Sets the internal "Alarm State" select, which drives the LED as in
  `alarm.md`. Boots at 0 (LED off) until HA writes a level.
- `Temperature`, `Humidity`, `Pressure` (BME280).

ESPHome Zigbee on ESP32 only exposes sensor, binary_sensor, switch and number,
so the select and light are not visible in HA.

# Alarm source: Ukraine Alarm Pro (HA automation)
Over Zigbee the ESP cannot read HA entities, so the package's `homeassistant`
text_sensor is removed (`text_sensor: !remove`) and HA pushes the level.
Check the real number entity ID in HA after pairing and fix it below.

`/config/packages/alarm_zb.yaml`:

```yaml
automation:
  - id: alarm_zb_follow_uap_level
    alias: "Alarm ZB: follow UAP air alert level"
    mode: queued
    triggers:
      - trigger: state
        entity_id: sensor.uap_31_air_alert_level
        to: null
      # ESP came back after reboot / rejoin.
      - trigger: state
        entity_id: number.alarm_zb_alarm_level
        from: unavailable
      - trigger: homeassistant
        event: start
      # Re-sync: a quick reboot may never show up as "unavailable".
      - trigger: time_pattern
        minutes: "/5"
    actions:
      - action: number.set_value
        target:
          entity_id: number.alarm_zb_alarm_level
        data:
          value: >-
            {% set s = states('sensor.uap_31_air_alert_level') %}
            {{ {'none': 1, 'yellow': 2, 'red': 3, 'unrecognized': 3}.get(s, 0) }}
```

 air_alert_level        | value | LED
------------------------|-------|-----------------------
 none                   | 1     | steady green
 yellow                 | 2     | blue pulse
 red / unrecognized     | 3     | red strobe
 unknown / unavailable  | 0     | off
