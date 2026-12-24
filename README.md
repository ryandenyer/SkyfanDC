# SkyFan DC for ESPHome

An [ESPHome](https://esphome.io) package that connects Ventair SkyFan DC ceiling fans to Home Assistant over Wi-Fi. It runs on the Egglec SkyFanDC ESP8266 module, which replaces the fan's original Tuya module.

Each fan needs only a short configuration file. Everything else is pulled from this repository when you build.

## What you need

- A Ventair SkyFan DC fan
- An Egglec SkyFanDC module **version 2** (the one with the small JST SH connector). Version 1 uses GPIO4 for its temperature sensor, which clashes with this package's I2C pins, so the package does not support it as it is
- ESPHome. The example below was built successfully with ESPHome 2026.12.2

**Tested on:** SKY1203 fans without a light, running ESPHome 2026.12.2. The light and TMP117 options build without errors but have not been tested on hardware.

> **Safety:** switch the fan off at the breaker before you open it or touch the module. Assume that the low-voltage side may not be isolated from the mains. Never connect the module to a computer while it is plugged into the fan.

## Installation

1. Create a device in ESPHome with this configuration:

   ```yaml
   substitutions:
     fan_name: SkyFan DC
     fan_model: "SKY1203"  # change to your fan model
     has_light: "false"    # "true" if the fan has a light

   packages:
     skyfandc: github://ryandenyer/SkyfanDC/skyfandc.yaml@main

   esphome:
     name: skyfandc
     friendly_name: SkyFan DC

   esp8266:
     board: d1_mini

   logger:
     baud_rate: 0  # required: the serial port is used to talk to the fan

   wifi:
     ssid: !secret wifi_ssid
     password: !secret wifi_password
     ap:  # fallback hotspot, used if the fan cannot reach your Wi-Fi
       password: !secret fallback_ap_password

   api:
     encryption:
       key: !secret api_key

   ota:
     - platform: esphome
       encryption:  # only accept encrypted updates; uses the API key

   captive_portal:
   ```

2. Add these to `secrets.yaml` in your ESPHome folder, with your own values. Do not use the placeholders as they are:

   ```text
   wifi_ssid: "YOUR_WIFI_NAME"
   wifi_password: "YOUR_WIFI_PASSWORD"
   api_key: "YOUR_API_KEY"
   fallback_ap_password: "CHOOSE_A_DIFFERENT_PASSWORD"
   ```

   `api_key` is a 32-byte key in base64. You can generate one on the [ESPHome API page](https://esphome.io/components/api/). Use a hotspot password of at least 8 characters that is not your Wi-Fi password, and keep `secrets.yaml` out of any public repository.
3. Flash the module while it is out of the fan. Later updates can go over Wi-Fi.
4. With the power off, fit the module to the fan, then turn the power back on.
5. Add the device in Home Assistant.

For more than one fan, use a separate file for each, with a different `name`, `friendly_name` and `fan_name`.

## Entities

Parts that are not connected are left out completely; see [Optional hardware](#optional-hardware).

Names start with `fan_name`, except the two light entities, which start with `light_name`.

| Entity | Type | Enabled by default | Notes |
|---|---|---|---|
| *fan_name* | Fan | Yes | On/off, 5 speeds, direction |
| *fan_name* Mode | Select | Yes | Normal, Eco, Sleep |
| *fan_name* Timer | Select | Yes | Off, or 1 to 12 hours |
| *light_name* | Light | Yes | Only with `has_light`. On/off and brightness |
| *fan_name* Power | Sensor | No | Estimate, in watts |
| *light_name* Power | Sensor | No | Only with `has_light`. Estimate, in watts |
| *fan_name* Temperature | Sensor | No | NTC sensor on the module, updated every 30 s |
| *fan_name* TMP117 0x48, 0x49, 0x4A, 0x4B | Sensor | Yes | Only those selected with `has_tmp117_…` |
| *fan_name* RSSI | Sensor | No | Wi-Fi signal in dBm |
| *fan_name* WiFi | Sensor | No | Wi-Fi signal as a percentage |

To use a disabled entity, open the device in Home Assistant, select the entity and enable it.

**Modes**, as described by the original project:

- **Normal** cancels the other modes.
- **Eco** runs the fan at its most efficient level, usually between speeds 1 and 2.
- **Sleep** lowers the speed by one step every 30 minutes until it reaches speed 1. Choose the starting speed first.

## Optional hardware

The light and the TMP117 temperature sensors are off by default. Under `substitutions:` in your device file, set what is connected to `"true"`:

| Setting | Default | Set to `"true"` if |
|---|---|---|
| `has_light` | `"false"` | The fan has a light |
| `has_tmp117_48` | `"false"` | A TMP117 is connected at address 0x48 |
| `has_tmp117_49` | `"false"` | A TMP117 is connected at address 0x49 |
| `has_tmp117_4a` | `"false"` | A TMP117 is connected at address 0x4A |
| `has_tmp117_4b` | `"false"` | A TMP117 is connected at address 0x4B |

For example, a fan with a light and one sensor:

```yaml
substitutions:
  fan_name: Patio Fan
  fan_model: "SKY1404"
  has_light: "true"
  has_tmp117_48: "true"
```

Any value other than `true` means not connected. Not sure of a sensor's address? The ESPHome log lists the I2C devices it finds when the module starts.

**Upgrading:** earlier versions always loaded the light and all four sensors. If you use them, add the settings above before you next build.

## Settings

Override any of these under `substitutions:` in your device file.

| Setting | Default | Purpose |
|---|---|---|
| `fan_name` | `SkyFan DC` | Start of the entity names |
| `light_name` | `${fan_name} Light` | Name of the light entities |
| `fan_model` | `"SKY1203"` | Power table for the fan power estimate |
| `speed_count` | `"5"` | Number of fan speeds |
| `light_max_power` | `"20"` | Light power at full brightness, in watts |
| `ntc_vcc_pin` | `"14"` | Pin that powers the NTC sensor |
| `ntc_adc_pin` | `"17"` | Analogue input for the NTC sensor (A0) |
| `i2c_sda_pin` | `"GPIO4"` | I2C data |
| `i2c_scl_pin` | `"GPIO5"` | I2C clock |
| `tmp117_update_interval` | `"60s"` | How often to read the TMP117 sensors |

### Tuya datapoints

Change these only if your fan controller uses different numbers.

| Setting | Default | Function |
|---|---|---|
| `dp_power` | `"1"` | Fan on/off |
| `dp_mode` | `"2"` | Mode |
| `dp_speed` | `"3"` | Speed |
| `dp_direction` | `"8"` | Direction |
| `dp_light` | `"15"` | Light on/off |
| `dp_light_dimmer` | `"16"` | Light brightness |
| `dp_timer` | `"22"` | Timer |

## Power estimates

The power sensors are **estimates, not measurements**. The fan value is looked up from its speed, using figures based on the SkyFan DC datasheets:

| Model | Speed 1 | Speed 2 | Speed 3 | Speed 4 | Speed 5 |
|---|---|---|---|---|---|
| SKY903 | 3.4 W | 5.7 W | 10.0 W | 18.0 W | 32.0 W |
| SKY1203 | 4.0 W | 6.4 W | 12.2 W | 20.6 W | 32.5 W |
| SKY1303 | 4.3 W | 7.1 W | 13.0 W | 23.3 W | 31.8 W |
| SKY1503 | 4.3 W | 7.2 W | 13.2 W | 24.0 W | 44.2 W |
| SKY1204 | 4.2 W | 7.1 W | 13.8 W | 25.0 W | 30.0 W |
| SKY1404 | 3.9 W | 6.5 W | 12.2 W | 21.4 W | 38.0 W |

`fan_model` must match a name in this table exactly, in capitals. Any other value builds without an error, but the sensor always reads 0 W. `fan_model` affects only this estimate, not how the fan is controlled.

The estimate does not allow for Eco or Sleep mode. The light estimate is the brightness multiplied by `light_max_power`.

## Light

The original project describes its light support as untested and incomplete, so check that it works with your fan. Colour temperature is not supported.

After an update or a restart, the light returns to its last known state. After a power cut it starts off, because the module does not keep the state without power. To change that, add this to your device file with the [restore mode](https://esphome.io/components/light/) you want:

```yaml
light:
  - id: !extend skyfandc_light
    restore_mode: ALWAYS_OFF
```

## Troubleshooting

| Problem | Check |
|---|---|
| The fan does not respond | `logger:` must have `baud_rate: 0`, or log messages are sent to the fan on the same serial port |
| No log over USB | This is expected with `baud_rate: 0`. View the log over Wi-Fi |
| No light entity | Set `has_light: "true"`, then build and install again |
| Fan power is always 0 W | `fan_model` must match the table above, and `speed_count` must be 5 |
| Changes to this package do not appear | ESPHome keeps a copy of the package for a day. Set a shorter [`refresh`](https://esphome.io/components/packages/) |

## Files

| Path | Contents |
|---|---|
| `skyfandc.yaml` | The package to include. Loads the files below and holds the `has_…` settings |
| `defaults.yaml` | Defaults for all other settings |
| `packages/tuya_fan.yaml` | Serial link to the fan, I2C, and the fan entity |
| `packages/mode_select.yaml`, `timer_select.yaml` | Mode and timer |
| `packages/tuya_light.yaml` | Light |
| `packages/sensor_*.yaml` | Power, temperature and Wi-Fi sensors |
| `packages/optional/` | Parts loaded only when selected |

## Credits

Based on [skyfandc](https://github.com/jeggleston1981/skyfandc) by James Eggleston ([@jeggleston1981](https://github.com/jeggleston1981)). The module is sold at [egglec.com.au](https://www.egglec.com.au). This version reorganises the configuration into a package that can be included from GitHub, with configurable names, datapoints and fan models.

This is a community project. It is not affiliated with Ventair, Tuya or Egglec.

## License

Neither this repository nor the original project includes a licence file. For reuse beyond personal use, ask the authors.
