# Common Issues & Troubleshooting

This page contains solutions to frequently encountered problems in the TinyGS community.

## Installation & Firmware Issues

### Upload Fails / "Failed to connect to ESP32"

**Symptoms**: Arduino IDE shows "Failed to connect to ESP32" or "COM port error"

**Solutions**:
1. **Check USB Cable**: Use a quality USB cable (not just charging cable) - data pins must work
2. **Try Different Port**: 
   - Unplug and replug device
   - Wait for new COM port to appear
   - Select different COM port in Tools menu
3. **Install CH340 Driver**: Some boards use CH340 USB chip
   - Windows: Download from WCHinc.com
   - Mac/Linux: brew install ch340g or equivalent
4. **Lower Upload Speed**: Set Tools > Upload Speed to 115200
5. **Reset Board During Upload**: 
   - Try pressing BOOT or EN button while uploading
   - Some boards need this
6. **Try Longer USB Cable**: Sometimes USB hub issues can cause failures

### No Serial Output

**Symptoms**: Serial Monitor is blank after upload

**Solutions**:
1. Check baud rate is **9600**
2. Verify board selected is correct
3. Try different USB cable/port
4. Try "Tools > Erase All Flash Before Sketch Upload"
5. Check power supply has enough current

## Hardware Connection Issues

### LoRa Module Not Responding

**Symptoms**: Dashboard shows 0 packets, LoRa errors in serial monitor

**Causes**:
- Loose wiring connections
- Wrong SPI pins configured
- Incorrect voltage (should be 3.3V, not 5V)
- Defective LoRa module

**Solutions**:
1. **Verify Connections**:
   - Double-check all SPI wires are soldered correctly
   - Use multimeter to test continuity
   - Look for cold solder joints (shiny, not dull)
2. **Check Voltage**:
   - Measure 3.3V on VCC pin of LoRa module
   - Check GND continuity
3. **Verify SPI Pins**:
   - Check board documentation for default SPI pins
   - Ensure pins match in configuration
   - See [[Supported Hardware]] for pin details
4. **Test Communication**:
   - Look for LoRa module addresses in serial monitor
   - Check for initialization messages
5. **Try Different Module**:
   - Borrow/test with another LoRa module if possible
   - May be hardware defect

### Antenna Not Connected / No Reception

**Symptoms**: Dashboard shows "Antenna not connected" or packets = 0

**Solutions**:
1. **Check SMA Connector**:
   - Ensure SMA connector is fully seated
   - Try unplugging and replugging
   - Inspect for bent pins or corrosion
2. **Verify Antenna**:
   - Check antenna length is correct (165mm for 437 MHz)
   - See [[Antennas]] for proper calculations
   - Test with simple wire first
3. **Check Impedance**:
   - If possible, measure SWR
   - Trim antenna length 2-3mm if needed
4. **Signal Strength**:
   - Move to location with clear sky view
   - Raise antenna position
   - Try outdoor location temporarily

## WiFi & Connectivity Issues

### Can't Find TinyGS WiFi Network

**Symptoms**: TinyGS WiFi network (TinyGS-XXXXXX) not appearing in WiFi list

**Solutions**:
1. **Check Power Supply**:
   - Verify board is powered (look for LED)
   - Ensure adequate power (500mA USB or higher)
2. **Check Antenna Connection**:
   - WiFi antenna may be in LoRa module
   - Verify antenna is physically connected
3. **Reset Board**:
   - Power off for 10 seconds
   - Power back on
   - Wait 30 seconds for startup
4. **Check Serial Output**:
   - Look for WiFi initialization messages
   - Look for error codes
5. **Re-upload Firmware**:
   - Try uploading latest TinyGS firmware
   - Erase all flash first

### WiFi Connection Drops / Unstable

**Symptoms**: WiFi frequently disconnects or times out

**Solutions**:
1. **Move Closer to Router**: Signal strength affects stability
2. **Check Interference**:
   - Move away from microwave, cordless phones
   - Move 5m+ away from other WiFi networks
3. **Improve WiFi Antenna**:
   - Reposition WiFi antenna (if external)
   - Try vertical/horizontal orientation
4. **Use 5GHz WiFi** (if supported): May have less interference than 2.4GHz
5. **Check DHCP**:
   - Router may need IP lease renewal
   - Try restarting router
6. **Power Supply**:
   - Weak power supply can cause instability
   - Try powered USB hub instead of computer

### Can't Access Web Dashboard

**Symptoms**: Can't connect to 192.168.1.X or tinygs.local

**Solutions**:
1. **Find Correct IP Address**:
   - Use Serial Monitor at 9600 baud
   - Look for "IP address: 192.168.X.X" message
   - Use that address in browser
2. **Check WiFi Connection**:
   - Verify computer is connected to same WiFi network
   - Check IP address is in same subnet
3. **Try Different Browser**:
   - Try Chrome, Firefox, or Safari
   - Clear browser cache
4. **Check Firewall**:
   - Temporarily disable firewall to test
   - Add Arduino/ESP32 to firewall exceptions
5. **Access Local Network**:
   - Connect computer to router's WiFi network
   - Ensure port forwarding isn't blocking local access

## Dashboard & Configuration Issues

### Station in "Test Mode"

**Symptoms**: Dashboard shows "Test Mode" - packets received but not counted

**Explanation**: Test mode is for testing without contributing to global network

**Solution**: See [[Test Mode vs Production]] for how to enable production mode

### Can't Access Dashboard from Remote Location

**Symptoms**: Dashboard works locally (192.168.1.X) but not remotely

**Solution**: See [[Web Login]] for remote access setup using Personal Bot

### Dashboard Shows 0 Packets

**Symptoms**: No satellite packets are being received

**Possible Causes**:
1. Poor antenna (see [[Antennas]])
2. Bad antenna placement (indoor, low)
3. No satellites currently in range
4. Frequency mismatch
5. LoRa module issue

**Solutions**:
1. **Check Satellite Passes**:
   - Use https://www.n2yo.com/ to verify passes over your location
   - Some periods may have no passes for hours
2. **Move to Outdoor Location**:
   - Temporary test to check if antenna/hardware works
3. **Improve Antenna**:
   - Build higher quality antenna
   - Move to higher ground
   - Add radials to antenna
4. **Check Configuration**:
   - Verify correct frequency band is enabled
   - Check WiFi connection is stable
5. **Consult Community**:
   - Share serial monitor output in Telegram
   - Get peer feedback on antenna/setup

## Advanced Troubleshooting

### Intermittent Packet Reception

**Symptoms**: Sometimes receiving, sometimes not - inconsistent results

**Causes**:
- Environmental interference (WiFi, microwave)
- Antenna polarization mismatch
- Temperature effects on components
- Weak signal near sensitivity limit

**Solutions**:
1. Move antenna away from interference sources
2. Try different antenna orientations
3. Add LNA (Low Noise Amplifier) for better sensitivity
4. Check for temperature-related timing issues
5. Use spectrum analyzer if available to check for interference

### High Packet Error Rate

**Symptoms**: Receiving packets but many show errors or corrupted data

**Causes**:
- RF interference
- Low signal strength
- Antenna tuning issues
- LoRa module configuration mismatch

**Solutions**:
1. Improve antenna placement/design
2. Add low-pass filter to reduce interference
3. Check SWR of antenna
4. Verify LoRa module frequency is correct
5. Try adding shielding around LoRa module

## Reporting Issues

If you still have problems:

1. **Gather Information**:
   - Serial monitor output (full startup)
   - Hardware configuration (board, LoRa module, antenna)
   - Geographic location
   - WiFi environment description

2. **Check Telegram**: 
   - Post in [[Telegram Community]]: https://t.me/tinyGScom
   - Community is very helpful!

3. **GitHub Issues**:
   - Check for existing issues
   - Create new issue with full details
   - Include hardware specs and error messages

## Resources

- **Getting Started**: [[Getting Started]]
- **Installation**: [[Installation Guide]]
- **Hardware**: [[Supported Hardware]]
- **Antennas**: [[Antennas]]
- **Web Access**: [[Web Login]]
- **Configuration**: [[Station Configuration]]

---

**Last Updated**: September 2026  
**Maintained by**: TinyGS Community