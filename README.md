# esphome-stemma-soil

ESPHome external component for the [Adafruit STEMMA Soil Sensor (PID 4026)](https://www.adafruit.com/product/4026) — capacitive soil moisture + temperature over the Seesaw I²C protocol.

This is a re-layout fork of [jbeker/stemma_soil_sensor](https://github.com/jbeker/stemma_soil_sensor) with the component moved under `components/stemma_soil_sensor/` so it can be consumed directly via ESPHome's `external_components:` git source (upstream keeps files at the repo root, which ESPHome's git loader doesn't accept). No code changes.

Original author: jbeker, based on cerebrate's gist. All credit to them; see upstream for license.

## Usage

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/tylerjw/esphome-stemma-soil
    components: [ stemma_soil_sensor ]
    refresh: 1d

sensor:
  - platform: stemma_soil_sensor
    address: 0x36
    update_interval: 60s
    temperature:
      name: "Soil Sensor Temperature"
    moisture:
      name: "Soil Moisture"
```
