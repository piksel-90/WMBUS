# APATOR IN-WMBUS → MQTT Bridge (Heltec WiFi LoRa 32 V2)

Firmware project for passive reception and analysis of APATOR APT-WMBUS-NA-1 telegrams on a Heltec WiFi LoRa 32 V2 (ESP32 + SX1276), then publishing decoded readings to MQTT.

## Target device
- APATOR IN-WMBUS, model APT-WMBUS-NA-1 (device label: 9019220).
- Wireless M-Bus, 868.95 MHz, unidirectional T1 per manufacturer documentation.
- Manufacturer documents proprietary CI values and an application layer; generic OMS decoding alone may not decode payloads.
- Nominal reporting cadence in the manual: 10 seconds from 05:00–21:00 and 60 seconds from 21:00–05:00; confirm actual configuration.

## Hardware
- Heltec WiFi LoRa 32 V2, ESP32 + SX1276 (868–915 MHz variant).
- SX1276 FSK is experimental; support for FSK does not guarantee exact PHY compatibility.
- Do not use LoRa modulation for Wireless M-Bus.

## Build
GitHub Actions builds with PlatformIO. No full local IDE is required. Firmware binaries are uploaded as workflow artifacts.

## Development stages
1. Confirm board variant and antenna path.
2. Build and flash radio diagnostic firmware.
3. Configure SX1276 FSK at 868.95 MHz and capture raw frames.
4. Validate framing and packet checks.
5. Implement APATOR application layer using lawful captures and manufacturer documentation.
6. Add AES handling only after confirming the profile's encryption.
7. Publish readings to MQTT and Home Assistant discovery.

## Safety
Initial firmware is passive only: no transmission, requests, or meter reconfiguration. Never publish meter identifiers or encryption keys.

## References
- APATOR: https://www.apator.com/produkty-i-uslugi/woda-i-cieplo/urzadzenia-do-systemow-zdalnego-odczytu/moduly-wodomierzy-do-systemu-bezprzewodowego/wmbus-apt-wmbus-na-1
- Manual: https://api.apator.com/uploads/oferta/woda-i-cieplo/systemy/radiowy/apt-wmbus-na-1/apt-wmbus-na-1-manual.pdf
- PlatformIO board: https://docs.platformio.org/en/stable/boards/espressif32/heltec_wifi_lora_32_V2.html
