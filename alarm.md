alarm
https://esphome.io/components/light/#light-automations
https://esphome.io/components/select/template/

# ESP32-S3 DevKitC-1
    Pin     | func
GPIO_NUM_48 | onboard RGB LED (i2s_clockless_led_strip, GRB, 1 led)

# Diagnostics
`sensor.alarm_wifi_signal`: Wi-Fi RSSI in dBm, every 60s.

# Alarm states
Shared config: `packages/alarm_state.yaml` (LED, select, UAP text_sensor),
included with vars `led_pin` and `none_brightness` (here 50%).
Set via select `select.alarm_alarm_state` (entity "Alarm State").

 Option | LED
--------|------------------------------------------
 Off    | off
 None   | steady green, `none_brightness` (no alert)
 Yellow | amber pulse (red 100%, green 50%), ~2s period, 10%..100%
 Red    | red strobe, 250ms on / 250ms off
 Disconnected | green blink, 500ms on / 500ms off (HA not connected, set by the device)

HA link indicator (in the package): a 1 s interval checks for an API client
subscribed to states (HA; an `esphome logs` session does not count). After
10 s without HA the select switches to "Disconnected" (log: `HA not
connected`). When HA is back, the last `uap_air_alert_level` value is mapped
again, and HA also re-sends it on connect. Covers Wi-Fi loss too, and the
first ~10 s after boot if HA has not connected yet.

Brightness scale: global `alarm_brightness_scale` (default 1.0, applied as
the light's color_brightness) multiplies all states. This device leaves it at
1.0; wallclock lowers it at night.

Boot: LED off (light restore_mode ALWAYS_OFF, select initial_option "Off",
restore_value false) until the ESP connects to HA.

# Alarm source: Ukraine Alarm Pro (read on the ESP)
Integration: https://github.com/ABovsh/ukraine-alarm-pro (HACS), region 31.

The ESP subscribes to `sensor.uap_31_air_alert_level` with a `homeassistant`
text_sensor (`uap_air_alert_level`, internal) and sets the select itself.
HA sends the current value on every API connect, so after an ESP reboot or
Wi-Fi drop the LED shows the current alarm state. No HA automation needed;
remove `/config/packages/alarm_led.yaml` if it was created.

 air_alert_level             | LED option
-----------------------------|-----------
 none                        | None
 yellow                      | Yellow
 red                         | Red
 unrecognized                | Red  (air alert active, level not given)
 unknown / unavailable       | Off  (no data)

The select can still be set by hand from HA; the next sensor change
overrides it.

Test without a real alert: Developer Tools -> States -> set
`sensor.uap_31_air_alert_level` to `yellow` / `red` / `none` (temporary, the
integration overwrites it on its next update). Reboot the ESP during an
alert: the LED must come back in the alert state.
