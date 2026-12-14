wall clock
https://github.com/voed/esphome_max7219_clock/blob/main/esp32clock.yaml
https://ha1tch.github.io/bdf-fonts/font_catalogue.html
https://github.com/trip5/Matrix-Fonts/tree/main

# esp32c3_supermini
    Pin     | ADC | func |
GPIO_NUM_0  | A0  |      |photoresistor
GPIO_NUM_1  | A1  |      |
GPIO_NUM_2  | A2  |      |
GPIO_NUM_3  | A3  |      |
GPIO_NUM_4  | A4  | SCK  | max7219 CLK
3V3
GND
5V
-------------------------------------
GPIO_NUM_5  | A5  | MISO | max7219 CS
GPIO_NUM_6  |     | MOSI | max7219 DIN
GPIO_NUM_7  |     | SS   | 
GPIO_NUM_8  |     | SDA  | LED           |HTU2x SDA
GPIO_NUM_9  |     | SDL  | BOOT_BUTTON   |HTU2x SDL
GPIO_NUM_10 |     |      |
GPIO_NUM_20 |     | RX   |
GPIO_NUM_21 |     | TX   |

# Alarm LED
Optional, set at compile time with the `alarm_led` substitution:
- `"1"`: LED fitted. Same "Alarm State" logic as alarm.yaml, from
  `packages/alarm_state.yaml` (see alarm.md).
- `"0"`: no LED. The package is replaced by an empty one (Jinja expression
  in `packages:`) and the alarm lines in the day/night lambdas sit in
  `#if ${alarm_led}`, so there is no Alarm LED, Alarm State or UAP sensor
  in the build. One-off build without editing the file:
  `esphome -s alarm_led 0 run wallclock.yaml`.

LED on GPIO21, "None" green at 50%.
Night dimming: when `day_night` switches to night (ambient light vs the
"Day/Night Threshold" number), `alarm_brightness_scale` is set to
`alarm_night_scale` (0.5) and the current Alarm State is re-applied; back to
1.0 at day. The scale multiplies every state (None, Yellow pulse, Red strobe,
Disconnected green blink).
HA not connected for 10 s: LED blinks green ("Disconnected" state, see alarm.md).

# Wi-Fi
Mesh with several `chamber` APs. `enable_btm` / `enable_rrm` are off on
purpose: they disable ESPHome's `post_connect_roaming`, which rescans every
5 min and moves to an AP at least 10 dB stronger. With them on, the clock
stayed on a -74 dB AP next to a -44 dB one after a failed connect.

# Time
Home Assistant time first (`ha_time`, synced on API connect and every
15 min), SNTP as fallback. SNTP is stopped at boot; a 30 s interval starts
it when HA has not sent the time for 1 h (or within 2 min after boot) and
stops it again once HA time is back. Both write the same system clock.

# Display MAX7219 
https://fonts2u.com/pixelmix-regular.font?ptext=12%3A33&size=

si7021 (htu2x)

# TP4056  li ion charger
max 4.2
min 2.5
## li ion
max 4.2
min 3.0

## attenuation
ADC_ATTEN_DB_0   100 mV ~ 950 mV
ADC_ATTEN_DB_2_5 100 mV ~ 1250 mV
ADC_ATTEN_DB_6   150 mV ~ 1750 mV
ADC_ATTEN_DB_12  150 mV ~ 2450 mV

https://docs.espressif.com/projects/esp-idf/en/v4.4.8/esp32/api-reference/peripherals/adc.html

# LiIon
max 4.2
min 3.0

(GND ) -photo resistor-- (A0) -resistor 10k- +3.3
ADC_ATTEN_DB_12 and mult 2