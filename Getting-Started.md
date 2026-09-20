# Getting Started with TinyGS

## What is TinyGS?

TinyGS is an open-source project for receiving satellite telemetry data using affordable ground station hardware. It enables radio amateurs and space enthusiasts to track and receive signals from various satellites using LoRa and FSK modulation.

## Key Features

- **Open Source**: Community-driven project with publicly available code
- **Affordable**: Can be built with inexpensive hardware (typically under $100)
- **Global Network**: Part of a worldwide community of ground stations
- **Multiple Satellites**: Supports numerous satellites transmitting on various frequencies
- **Easy Setup**: Web-based dashboard for configuration and monitoring
- **HAM Radio Compatible**: Works with amateur radio frequencies

## What You'll Need

### Essential Components

1. **Microcontroller Board**
   - ESP32 (recommended)
   - Other supported boards: See [[Supported Hardware]]

2. **LoRa Module**
   - SX1262 (most commonly used)
   - SX1268, SX1278, or other variants
   - See [[LoRa Modules]] for detailed information

3. **Antenna**
   - Simple quarter-wave dipole antenna
   - Or more advanced designs
   - See [[Antennas]] for building guide

4. **Miscellaneous**
   - USB cable for programming
   - Wire and basic soldering tools
   - Optional: Enclosure for outdoor installation

## Typical Budget

- Microcontroller: $10-30
- LoRa Module: $15-40
- Antenna Materials: $5-15
- **Total: $30-85**

## Getting Help

- **Official Website**: https://tinygs.com
- **Telegram Community**: https://t.me/tinyGScom (this is where the discussions for this knowledge base came from)
- **GitHub**: https://github.com/tinygs/tinyGS

## Next Steps

1. Gather hardware components (see [[Hardware Requirements]])
2. Build or acquire an antenna (see [[Antenna Building Guide]])
3. Flash the firmware (see [[Installation Guide]])
4. Configure your station (see [[Station Configuration]])
5. Start receiving satellite data!

## Common Questions

**Q: Do I need a HAM radio license?**  
A: Not required for receiving (RX only), but recommended for full participation in the community. Rules vary by country.

**Q: What satellites can I receive?**  
A: Many! Including CubeSats, educational satellites, and experimental platforms. See [[Satellites Supported]] for the complete list.

**Q: How often do satellites pass over?**  
A: Depends on the satellite's orbit and your location. Most passes occur multiple times per day.

**Q: Can I start with just the basic setup?**  
A: Yes! Start simple and improve your station over time as you learn more about antenna design and optimization.

---

**Related Pages**: [[Quick Start Guide]] | [[Installation Guide]] | [[Supported Hardware]]