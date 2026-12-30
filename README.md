# Harbor Master

## Overview

Harbor Master works with Harbor Breeze and similar ceiling fans that use the FAN53T remote. With ESPHome and Home Assistant, you can control multiple fans from a single ESP32 and CC1101. Each fan gets five buttons for Light Toggle, Off, Low, Medium and High. Off stops the fan motor. The light is toggled on/off.

Harbor Master uses a CC1101 radio to transmit the same 303.9 MHz ASK/OOK signals as the original FAN53T remote. Because the fan's receiver does not transmit its state back to the controller, commands are sent without confirmation.

## Hardware requirements

- ESP32-WROOM-32 development board
- [CC1101 RF transceiver](https://www.amazon.com/dp/B0HJHR14TT) with an antenna suitable for 303.9 MHz
- Eight jumper wires
- USB data cable for the ESP32

## Wiring

**Disconnect power before wiring.**

| CC1101 | ESP32 |
| --- | --- |
| VCC | 3V3 |
| GND | GND |
| SCK | GPIO18 |
| MISO / SO | GPIO19 |
| MOSI / SI | GPIO23 |
| CSN | GPIO27 |
| GDO0 (transmit) | GPIO25 |
| GDO2 (receive) | GPIO26 |

## Prerequisites

Install the [ESPHome command-line interface (CLI)](https://esphome.io/guides/installing_esphome/).

You’ll also need Home Assistant, a 2.4 GHz Wi-Fi network and OpenSSL to generate an encryption key. The terminal commands below use a macOS or Linux shell.

## Download Harbor Master

Choose either method. Both give you the same project files.

### Option 1 — Download ZIP

1. On the Harbor Master GitHub page, click **Code** and select **Download ZIP**.
2. Extract the ZIP file.
3. Open a terminal in the extracted folder, usually `harbor-master-main`.

### Option 2 — Clone with Git

1. On the Harbor Master GitHub page, click **Code**, select **HTTPS** and copy the repository URL.
2. Open a terminal in the folder where you want to keep the project.
3. Type `git clone` followed by a space and the URL you copied, then press Enter.
4. Run `cd harbor-master` to enter the project folder.

## Create your configuration files

Check that the current folder contains `controller.example.yaml`, `secrets.example.yaml` and the `common` folder. Run the following commands to create your local copies. The `-n` option keeps existing files intact.

```sh
cp -n controller.example.yaml controller.yaml
cp -n secrets.example.yaml secrets.yaml
```

- `controller.yaml` defines your fans and their DIP switch settings.
- `secrets.yaml` stores your Wi-Fi credentials and API encryption key.

Open `secrets.yaml` and enter your 2.4 GHz Wi-Fi network name in `wifi_ssid` and its password in `wifi_password`.

## Generate an API encryption key

Home Assistant uses this key to communicate securely with Harbor Master. To generate a unique key, run the following command in your terminal.

```sh
openssl rand -base64 32
```

Copy the entire output into the `api_key` field in `secrets.yaml`, keeping the quotation marks around the value. Save the file. You’ll use this same key when you add Harbor Master to Home Assistant.

## Configure your fans

Open `controller.yaml`. For each fan, set two values under `vars`.

- `fan_name` determines how the buttons are labeled in Home Assistant. For example, `Office Fan` gives you buttons such as **Office Fan Low** and **Office Fan Light Toggle**.
- `dip_switches` tells Harbor Master which fan to control. Use the settings from the remote that already controls that fan.

### Find your DIP switch settings

Remove the remote’s battery cover and locate the four numbered switches. Leave them in place. Read them in order from 1 to 4, writing `1` for ON and `0` for OFF. Keep the four digits in quotes to preserve leading zeroes.

| Switch 1 | Switch 2 | Switch 3 | Switch 4 | `dip_switches` |
| --- | --- | --- | --- | --- |
| ON | ON | ON | OFF | `"1110"` |
| ON | ON | ON | ON | `"1111"` |
| OFF | ON | OFF | ON | `"0101"` |
| OFF | OFF | OFF | OFF | `"0000"` |

### Add your fans

Keep `common/controller.yaml` at the top of the list. It sets up the ESP32 and CC1101 once for all fans. Each entry below it adds a set of controls.

Here’s a complete configuration for two fans.

```yaml
packages:
  - !include common/controller.yaml

  - !include
    file: common/fan.yaml
    vars:
      fan_name: Living Room Fan
      dip_switches: "1110"

  - !include
    file: common/fan.yaml
    vars:
      fan_name: Office Fan
      dip_switches: "1111"
```

Replace the example names and switch settings with your own. If you have only one fan, remove the second fan’s entire block.

To add another fan, copy the block below to the end of the `packages` list, keeping the indentation shown. Change both values under `vars` and save the file.

```yaml
  - !include
    file: common/fan.yaml
    vars:
      fan_name: Bedroom Fan
      dip_switches: "0101"
```

### How many fans can I control?

Four switches give you 16 possible addresses. Use a unique name and a separate entry for each address. If two fans share the same switch settings, add just one entry for the pair. Both fans will respond together, just as they do with the original remote.

## Flash the ESP32

Connect the ESP32 to your computer with the USB data cable. Check your configuration first.

```sh
esphome config controller.yaml
```

Once validation succeeds, run the following command and select the ESP32’s USB serial port when prompted. **This replaces the firmware on the selected board.**

```sh
esphome run controller.yaml
```

Wait for the logs to show that the ESP32 has connected to Wi-Fi.

## Add to Home Assistant

1. Open **Settings → Devices & services** in Home Assistant.
2. Find **Harbor Master** under **Discovered** and select **Add**. If it doesn’t appear, select **Add integration → ESPHome** and enter `harbor-master.local` as the host and `6053` as the port.
3. When prompted, paste the `api_key` value from `secrets.yaml` without the quotation marks.
4. Press **Light Toggle** for one fan and confirm that only the intended light changes.

Keep `controller.yaml`, `secrets.yaml` and generated firmware private. Firmware contains credentials. The shared radio setup and encoder live in `common/controller.yaml`, and the button definitions live in `common/fan.yaml`.
