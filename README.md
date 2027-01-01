# Wi-Fi adapter for JK BMS

An ESP8266- or ESP32-based Wi-Fi adapter that reads a JK BMS over RS485 and exposes the battery data to Home Assistant through ESPHome.

<p align="center">
  <img src="media/wifi-adapter-jkbms.jpeg" alt="Wi-Fi JK BMS adapter" height="280">
</p>

The adapter is read-only: it monitors the RS485 bus and does not send configuration or control commands to the BMS.

## Features

- Reads battery voltage, current, power, state of charge, remaining capacity, temperature, cycles, and balancing status
- Reads individual cell voltages and, where supported by the BMS, cell resistance and protection data
- Supports multiple BMS units on one RS485 bus
- Integrates with Home Assistant through ESPHome native API discovery
- Includes a Wemos D1 mini enclosure design and ready-to-print STL
- Includes PCB Gerber files and a schematic

## Repository layout

| Path | Contents |
| --- | --- |
| `esphome/example_wemos_d1.yaml` | Example for an ESP8266/Wemos D1 mini, configured for two BMS units |
| `esphome/example_esp32c3.yaml` | Example for an ESP32-C3, configured for two BMS units |
| `esphome/example_wemos_d1_4xbms.yaml` | Example for an ESP8266/Wemos D1 mini, configured for four BMS units |
| `schematic/` | PDF schematic |
| `pcb/` | Gerber files for the PCB |
| `box/` | OpenSCAD enclosure source and printable STL |
| `media/` | Wiring and installation images |

## Hardware

### Tested setup

| Component | Supported/tested hardware | Notes |
| --- | --- | --- |
| BMS | JK-BMS units using JK02 protocol, including the JK-PB2A16S20P | Firmware versions 14, 15, and 19 have been reported as working |
| ESP8266 | Wemos D1 mini | RX pin: GPIO14 in the example |
| ESP32 | ESP32-C3 | RX pin: GPIO2 in the example |
| RS485 | MAX3485-compatible 3.3 V interface | The PCB is intended to be used as a Wemos D1 shield |

The examples use a UART baud rate of `115200`, protocol version `JK02_32S`, and RS485 addresses `0x00` through `0x03`.

> [!NOTE]
> BMS protocol and firmware compatibility can vary between models. Start with one BMS and verify the received values before adding more units.

## Wiring

The BMS RS485 interface is normally accessed with an Ethernet-style cable:

1. Use the cable or pinout shown by your BMS model and verify the RS485 A/B polarity.
2. Connect the RS485 A and B lines to the adapter PCB.
3. Connect the adapter ground to the BMS ground/reference ground.
4. Power the ESP8266 or ESP32 through USB.

<p align="center">
  <img src="media/bms_cable.png" alt="Example BMS cable wiring" height="280">
</p>

<p align="center">
  <img src="media/diy_adapter_d1.png" alt="DIY D1 mini adapter" height="280">
</p>

Do not connect battery voltage directly to the ESP8266 or ESP32 GPIO pins. Use the RS485 interface and a suitable USB or regulated supply for the controller.

## ESPHome setup

1. Install ESPHome through the ESPHome integration or ESPHome Device Builder.
2. Copy the example closest to your controller:
   - `esphome/example_wemos_d1.yaml` for one D1 mini with two BMS units
   - `esphome/example_esp32c3.yaml` for an ESP32-C3 with two BMS units
   - `esphome/example_wemos_d1_4xbms.yaml` for a D1 mini with four BMS units
3. Review `rx_pin`, `rs485_address`, `update_interval`, and device names for your installation.
4. Configure Wi-Fi secrets or uncomment and complete the static Wi-Fi entries in the YAML.
5. Compile and flash the configuration.

The ESP8266 examples use the external component and shared sensor package from `ajvdw/esphome-jk-bms`. The ESP32-C3 example contains the sensor definitions directly.

Example secrets used by the ESP32-C3 configuration:

```yaml
fallback_ap_password: "change-me"
wifi_ssid: "your-wifi"
wifi_password: "your-password"
```

## Adding BMS units

Each BMS must have a distinct RS485 address, configured from `0x00` up to `0x03` in the supplied examples.

For the Wemos D1 package examples:

1. Add a `jk_rs485_bms` entry for the new address.
2. Add a matching device entry under `esphome.devices`.
3. Add another package entry for `jk-bms-sensors.yaml` with the matching `bms_id`.
4. Recompile and flash the configuration.

For example, a third BMS address can use `rs485_address: 0x02`, a new device ID such as `bms_device_2`, and a matching BMS ID variable.

## First start

After flashing, the ESP will start in Wi-Fi access-point mode if it cannot connect to your configured network.

1. Connect to the access point shown by the ESP configuration.
2. Open the captive portal, usually at `http://192.168.4.1`.
3. Enter the local Wi-Fi credentials.
4. Reconnect the controller to the local network.
5. Add or approve the discovered ESP device in Home Assistant.

The fallback access point password and the Wi-Fi SSID are defined in the selected ESPHome YAML. Change them before deployment.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No entities appear | Confirm the ESPHome external component compiled, the UART is receiving data, and the BMS address is correct |
| Garbled or incomplete readings | Verify UART RX pin, baud rate (`115200`), RS485 A/B polarity, and ground connection |
| Only one BMS is visible | Give each BMS a unique RS485 address and add the matching ESPHome package/device entries |
| Wi-Fi is not retained | Set `wifi_ssid` and `wifi_password` or uncomment the direct Wi-Fi fields in the YAML |
| Connection drops to the BMS | Check cable quality, termination, power supply stability, and noisy RS485 wiring |

## Enclosure

`box/wemos_d1_project_box.scad` contains an OpenSCAD model for the Wemos D1 mini PCB and RJ45 jack. `box/wemos_d1_project_box.stl` is a generated STL for quick printing.

The model supports `cover`, `bottom`, `both`, and `preview` output modes in the `part` variable.

## PCB files

The `pcb/` directory contains Gerber manufacturing files, and `schematic/` contains the board schematic PDF.

## Home Assistant battery card

A modified Battery Pack Card is maintained separately at [ajvdw/battery-pack-card](https://github.com/ajvdw/battery-pack-card).

<p align="center">
  <img src="media/screenshot_bms.png" alt="Battery data in Home Assistant" height="560">
</p>

## Bill of materials

- JK BMS with RS485 interface
- Wemos D1 mini or ESP32-C3
- 3.3 V RS485 transceiver/board
- USB power supply and cable
- Ethernet cable or RS485 wiring
- Optional enclosure and RJ45 connector

## Contributing

Issues and pull requests are welcome. Include the BMS model, protocol, firmware version, controller type, ESPHome version, and example YAML used when reporting compatibility or data issues.

## License

No license file is currently included in this repository.
