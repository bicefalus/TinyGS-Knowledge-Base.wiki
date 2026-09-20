# Supported Hardware for TinyGS

## Microcontroller Boards

### ESP32 (Recommended)

**Status**: Fully Supported ✓

The ESP32 is the most popular and recommended choice for TinyGS stations:
- **Variants**: ESP32, ESP32-S3, ESP32-C3
- **Frequency**: 2.4 GHz WiFi for uploading data
- **Memory**: Sufficient for running TinyGS firmware
- **Cost**: ~$10-15 per board
- **Availability**: Widely available from electronics suppliers

**Recommended Boards**:
- TTGO LoRa series
- Heltec WiFi LoRa 32 V3 (supported with templates)
- Generic ESP32 DevKit boards

### Heltec WiFi LoRa Series

**Heltec LoRa 32 V3**
- **Status**: Supported with ESP32-S3 firmware
- **Setup**: Flash ESP32-S3 firmware
- **Note**: V3 is supported but documentation may need updating (as of community feedback)
- **Configuration**: Can be configured using custom templates

**Heltec LoRa 32 V2**
- **Status**: Supported
- **Frequency**: Varies by region

**Heltec LoRa 32 V4**
- **Status**: Rarely used but configurable with templates
- **Note**: Third-party support available

### Other Supported Boards

- Arduino boards with sufficient memory (limited support)
- Other ESP32 variants
- Custom PCBs (with proper configuration)

## LoRa Modules

See [[LoRa Modules]] for detailed information on LoRa transceiver options.

### Most Common

- **SX1262** (Most widely used for TinyGS)
- **SX1268**
- **SX1278**
- **SX1276**

## Pin Configuration

When setting up your hardware, you'll need to configure the following connections:

```
LoRa Module -> Microcontroller
============================
GND        -> GND
VCC        -> 3.3V
DI0        -> GPIO pin (varies by board)
DIO1       -> GPIO pin (varies by board)
NSS        -> GPIO pin (CS)
CLK        -> GPIO pin (SCK)
MOSI       -> GPIO pin (MOSI)
MISO       -> GPIO pin (MISO)
```

### ESP32 Default SPI Pins

- **MOSI**: GPIO 23
- **MISO**: GPIO 19
- **SCK**: GPIO 18
- **CS (NSS)**: GPIO 5 (customizable)

## Complete Station Setup

For a complete TinyGS ground station, you'll need:

1. **Microcontroller**: ESP32 or compatible
2. **LoRa Module**: SX1262 or similar
3. **Antenna**: Dipole, Yagi, or other design
4. **Power Supply**: 5V USB or battery
5. **Optional**: Enclosure, surge protection, LNA (Low Noise Amplifier)

## Troubleshooting Hardware Issues

### Common Problems

**Q: My board doesn't show up in Arduino IDE**  
A: Install the ESP32 board package in Arduino IDE.

**Q: LoRa module not responding**  
A: Check connections, verify SPI pins, ensure 3.3V power supply.

**Q: WiFi connection unstable**  
A: Use external antenna, move away from other 2.4 GHz devices.

**Q: Station shows as "Test Mode"**  
A: See [[Test Mode vs Production]] for information on enabling production mode.

## Advanced Hardware Upgrades

### Low Noise Amplifier (LNA)

- Improves reception sensitivity
- Options include Hartwig-RF LNAs and others
- Can be customized for specific requirements
- Cost: $20-50+

### Temperature Compensation

- Consider adding a temperature controller for thermal management
- Especially useful for outdoor installations

### GPS/GNSS Module

- Some advanced stations use GPS for position validation
- Optional add-on for specialized projects

---

**Related Pages**: [[Getting Started]] | [[LoRa Modules]] | [[Antennas]] | [[Installation Guide]]