# DIY CO2 Sensor (under $30)

A Home Assistant CO2 and temperature sensor built from a Wemos D1 mini and an MH-Z19B, running ESPHome.

Source: the YouTube video ["build your own CO2 sensor for under $30"](https://www.youtube.com/watch?v=pntHoEs18v0) by dablet (October 2023). The steps come from its transcript, description and linked config. The config has been updated for current ESPHome.

## Files

| File | What it is |
|---|---|
| `co2-sensor.yaml` | **The config to use.** Updated to current ESPHome syntax. |
| The video's own config | Linked from the video's description (2023 syntax; won't compile on current ESPHome). |

## Parts

- **Wemos D1 mini** (ESP8266 board)
- **MH-Z19B** CO2 sensor (0–5000 ppm, UART)
- 4 jumper wires
- Micro-USB cable and a USB charger for power
- Optional: a case (3D-printed or bought)

You also need **Home Assistant** with the **ESPHome** add-on installed.

## 1. Wiring

| D1 mini | MH-Z19B |
|---|---|
| 5V | Vin |
| GND | GND |
| RX (GPIO3) | TX |
| TX (GPIO1) | RX |

TX and RX cross over: each board's transmit pin goes to the other's receive pin.

> **Don't connect the sensor yet.** Flash the D1 mini first (step 3), because the sensor uses the same serial pins as USB.

## 2. Create the firmware

1. In Home Assistant, open **ESPHome** and click **New device**, then **Continue**. Give it a name and click **Next**.
2. Choose **ESP8266** and click **Skip**.
3. Click **Edit** on the new device. Note the API encryption key ESPHome generated, then replace everything with the contents of `co2-sensor.yaml`.
4. Add these entries to ESPHome's **Secrets** file (top-right of the ESPHome dashboard):

   ```yaml
   wifi_ssid: "YourNetworkName"
   wifi_password: "YourWifiPassword"
   co2_api_key: "the-generated-encryption-key"
   co2_ota_password: "pick-a-password"
   co2_ap_password: "pick-a-password"
   ```

5. Optional: uncomment `manual_ip` in the config and set a free address on your network to give the sensor a static IP.
6. Click **Save**, then **Install → Manual download → Modern format**. Compiling takes a few minutes. Keep the downloaded `.bin` file.

## 3. Flash the D1 mini

1. Plug the **bare** D1 mini (no sensor attached) into your computer with the USB cable.
2. Open **Chrome or Edge** (Firefox doesn't support Web Serial) and go to **https://web.esphome.io**.
3. Click **Connect** and pick the board's serial port:
   - macOS: something like `cu.usbserial-…` or `cu.wchusbserial…`
   - Windows: a COM port (check Device Manager → Ports)

   If no port appears, install the CH340 USB driver.
4. Optional: click **Prepare for first use** (the video says this may not be needed).
5. Click **Install**, choose the `.bin` file and wait for it to finish.
6. Unplug the board, wire up the sensor as in step 1, and power it from any USB charger.

## 4. Add it to Home Assistant

1. Go to **Settings → Devices & Services**. The device should be discovered automatically.
2. Click **Configure → Submit**, then enter the API encryption key when asked.
3. Assign an area if you like, then click **Finish**.

The device now shows up under ESPHome with **CO2** and **Temperature** entities.

## 5. Check that it works

- **Give it a few minutes to warm up.** "Unknown" values at first are normal.
- Typical readings:
  - Outdoor air: **about 400 ppm**. Hold the sensor out of a window to check it.
  - A large, well-ventilated room: about 500 ppm.
  - An occupied room: about 700 ppm or higher. Readings drop when people leave or go to sleep.
  - **Above 1000 ppm:** time to ventilate.
- The temperature reading is the sensor's internal temperature, so treat it as approximate.
- Automatic baseline calibration is **off** in the config. If readings drift, check them with the outdoor test.

## Optional: fan automation

The video's creator has a Home Assistant automation that turns on a fan when CO2 goes above 1000 ppm. A minimal version:

```yaml
alias: Ventilate on high CO2
triggers:
  - trigger: numeric_state
    entity_id: sensor.co2_sensor_co2
    above: 1000
actions:
  - action: fan.turn_on
    target:
      entity_id: fan.your_fan
```

Change the entity IDs to match your setup.

## Changes from the video's config

- `platform`/`board` moved into an `esp8266:` block (the old form was removed from ESPHome).
- The API `password` was replaced with an `encryption` key (API passwords were removed).
- `ota:` now needs `platform: esphome`.
- Serial logging is off (`logger: baud_rate: 0`), so log output doesn't interfere with the sensor on the hardware UART.
- Credentials moved to `!secret`, `captive_portal` added for the fallback hotspot, and the static IP made optional.

These configs haven't been checked against a live ESPHome install. The ESPHome editor will show any errors when you click Save.
