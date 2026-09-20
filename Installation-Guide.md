# Installation Guide

## Prerequisites

Before starting, make sure you have:

1. **Hardware assembled** - See [[Supported Hardware]] and [[Antennas]]
2. **Arduino IDE installed** - Download from https://www.arduino.cc/en/software
3. **ESP32 board package** - Install via Arduino IDE Board Manager
4. **USB cable** - For connecting your microcontroller to computer
5. **Basic soldering skills** (optional but recommended)

## Step 1: Install Arduino IDE and ESP32 Board Package

### Install Arduino IDE

1. Download Arduino IDE from https://www.arduino.cc/en/software
2. Install following the official instructions for your operating system
3. Open Arduino IDE

### Add ESP32 Board Support

1. Go to **File > Preferences** (or **Arduino > Preferences** on Mac)
2. Find the **Additional Board Manager URLs** field
3. Add this URL: `https://dl.espressif.com/dl/package_esp32_index.json`
4. Click **OK**
5. Go to **Tools > Board > Board Manager**
6. Search for "ESP32"
7. Install "esp32" by Espressif Systems

## Step 2: Download TinyGS Firmware

1. Visit https://github.com/tinygs/tinyGS
2. Click **Code > Download ZIP**
3. Extract the ZIP file
4. Open `TinyGS/TinyGS.ino` in Arduino IDE

## Step 3: Configure for Your Hardware

The firmware includes configuration templates for various boards:

### For ESP32 (default)

No changes needed - default configuration works

### For Heltec LoRa boards

1. Find the configuration section in the code
2. Uncomment the appropriate Heltec template
3. Comment out the default ESP32 configuration

### Custom Board Configuration

If using a custom setup, configure the SPI pins:

```cpp
// LoRa pins configuration
#define LORA_SCK 18      // SCK
#define LORA_MOSI 23     // MOSI
#define LORA_MISO 19     // MISO
#define LORA_CS 5        // NSS (Chip Select)
#define LORA_RST 14      // RESET
#define LORA_DIO0 26     // DIO0
#define LORA_DIO1 35     // DIO1
```

## Step 4: Compile and Upload

1. **Select Board**: Tools > Board > esp32 > "ESP32 Dev Module"
   - (or select your specific board variant)

2. **Select Port**: Tools > Port > (your COM port)
   - Windows: COM3, COM4, etc.
   - Mac/Linux: /dev/cu.SLAB_USBtoUART or similar

3. **Set Upload Speed**: Tools > Upload Speed > 921600
   - (some boards work better with 115200)

4. **Compile**: Click the checkmark (Compile) button
   - Wait for compilation to complete

5. **Upload**: Click the arrow (Upload) button
   - Wait for upload to complete

## Step 5: Initial Configuration

After successful upload:

1. **Open Serial Monitor**: Tools > Serial Monitor (9600 baud)
2. **Look for output** confirming the board started
3. **Note the WiFi network name** - Something like "TinyGS-XXXXXX"

## Step 6: Connect to Dashboard

### Via WiFi Setup

1. Connect your phone/computer to the TinyGS WiFi network
   - SSID: TinyGS-XXXXXX (default)
   - No password required initially

2. Open a web browser
3. Navigate to `http://192.168.1.1` or `http://tinygs.local`
4. Follow the setup wizard to:
   - Set WiFi credentials for your home network
   - Configure station details
   - Set frequency bands

### Via Direct Connection

1. From Serial Monitor, note the IP address
2. Open browser and navigate to that IP address
3. Configure as above

## Step 7: Web Dashboard Access

Once WiFi is configured:

1. **Local Dashboard**: Open browser to `http://192.168.1.X` (your station's local IP)
2. **Remote Access**: Use Personal Bot first (see [[Web Login]])
3. **Monitor packets**: Dashboard displays received satellite packets in real-time

## Step 8: Verify Station is Working

### Check Dashboard

- ✓ WiFi connected
- ✓ Receiving packets
- ✓ Time synchronized
- ✓ Frequency band configured

### Check Test Mode

- Your station may start in "Test Mode"
- See [[Test Mode vs Production]] to enable production mode
- In test mode, packets are received but not counted/uploaded

## Troubleshooting Installation

### Upload Fails

**Problem**: "Failed to connect to ESP32"

**Solutions**:
- Check USB cable is working
- Try different USB port
- Install CH340 driver (for some boards)
- Press BOOT button while uploading (some boards)
- Try lower upload speed (115200)

### Board Not Responding

**Problem**: No output in Serial Monitor

**Solutions**:
- Check baud rate (should be 9600)
- Verify board is selected correctly
- Check USB connection
- Try "Tools > Erase All Flash Before Sketch Upload"

### WiFi Not Starting

**Problem**: Can't find TinyGS WiFi network

**Solutions**:
- Check antenna connection
- Verify board has WiFi capability
- Try resetting the board
- Check Serial Monitor for error messages

### LoRa Not Working

**Problem**: Packets show 0 or errors

**Solutions**:
- Verify LoRa module connections (see [[Supported Hardware]])
- Check SPI pins configuration
- Ensure antenna is properly connected
- See [[Antenna Building Guide]] for antenna issues

## Next Steps

- Build a better antenna: [[Antenna Building Guide]]
- Configure station settings: [[Station Configuration]]
- Understand satellite passes: [[Satellites Supported]]
- Monitor in real-time: [[Web Login]]

---

**Related Pages**: [[Supported Hardware]] | [[Antennas]] | [[Web Login]] | [[Station Configuration]]