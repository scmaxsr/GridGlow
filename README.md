# GridGlow

GridGlow is ESP8266 firmware for an 8x8 RGB LED matrix that shows the next
eight hourly day-ahead electricity prices as a compact bar chart.

The firmware is built for a Wemos D1 Mini and fetches electricity price data
from the ENTSO-E Transparency Platform, with a fallback price source for the
Dutch market. The device also exposes a small local web dashboard for live
prices, diagnostics, settings, and OTA updates.

GridGlow is not affiliated with ENTSO-E.

## Features

- 8x8 LED matrix price chart for the next 8 hours
- Color-coded price levels from cheap to expensive
- Local web dashboard at `http://gridglow.local`
- WiFi configuration portal for first setup and recovery
- Configurable bidding zone, timezone, web login, and LED brightness
- OTA update support from GitHub releases
- ESP8266 memory diagnostics in the web interface

## Hardware

- Wemos D1 Mini or compatible ESP8266 board
- 8x8 WS2812/NeoPixel RGB LED matrix
- LED matrix data input connected to `D4` / GPIO2
- Common ground between ESP8266 and LED matrix power
- Stable 5 V power supply for the LED matrix

Use an external 5 V supply for the matrix when brightness or LED count can draw
more current than USB can safely provide.

## Firmware Source Layout

```text
platformio.ini
src/
  GridGlow.ino
  helper_config.*
  helper_entsoe.*
  helper_led.*
  helper_ota.*
  helper_time.*
  helper_web.*
  helper_wifi_portal.*
  settings.h
```

## Build

Install PlatformIO, then build from the repository root:

```bash
pio run
```

The project target is defined in `platformio.ini`:

- Platform: `espressif8266`
- Board: `d1_mini`
- Framework: `arduino`

## Upload

Connect the Wemos D1 Mini over USB and run:

```bash
pio run -t upload
```

PlatformIO should auto-detect the serial port. Serial monitor speed is
`115200`.

## First Setup

On first boot, or when no valid configuration is stored, GridGlow starts a WiFi
configuration access point:

```text
GridGlow-Config
```

Open:

```text
http://192.168.4.1
```

Configure:

- WiFi SSID and password
- ENTSO-E API key
- Bidding zone
- Timezone
- Web username and password

After saving, the device restarts and connects to your WiFi network.

## Web Interface

When connected to WiFi, open:

```text
http://gridglow.local
```

If mDNS is not available on your network, use the device IP address shown in
the serial monitor or your router.

Available pages:

- `/` dashboard
- `/settings` configuration and OTA update
- `/diagnostics` price source, HTTP status, and heap diagnostics
- `/reset` factory reset

## OTA Updates

The firmware checks GitHub releases for updates from:

```text
https://github.com/scmaxsr/GridGlow/releases/latest/download/GridGlow_esp8266.bin
```

The release asset must be named exactly:

```text
GridGlow_esp8266.bin
```

## Price Data

GridGlow uses ENTSO-E day-ahead electricity price data. The configured bidding
zone controls which market area is requested. The default bidding zone is the
Netherlands:

```text
10YNL----------L
```

Prices are converted into a small 8-column display window and mapped to fixed
color levels:

| Level | Price range | LED color | RGB value |
| --- | --- | --- | --- |
| Very cheap | `< 0.005 euro/kWh` | Green | `0, 255, 0` |
| Cheap | `0.005 - 0.050 euro/kWh` | Yellow-green | `85, 255, 0` |
| Normal | `0.050 - 0.100 euro/kWh` | Yellow | `255, 220, 0` |
| Expensive | `0.100 - 0.150 euro/kWh` | Orange | `255, 120, 0` |
| Very expensive | `>= 0.150 euro/kWh` | Red | `255, 0, 0` |

## Security Notes

- The local web interface uses Basic Auth over local HTTP.
- Stored configuration, including credentials and API key, is saved in device
  flash storage.
- OTA downloads use GitHub over TLS, but firmware binaries are not separately
  signed.
- Use this firmware on a trusted local network.

## Release

Current firmware version:

```text
v1.5.2
```

Latest release:

```text
https://github.com/scmaxsr/GridGlow/releases/tag/v1.5.2
```

## License

No license file is included yet. Until a license is added, all rights are
reserved by the repository owner.
