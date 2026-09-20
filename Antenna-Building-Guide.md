# Antenna Building Guide

## Introduction

The antenna is **the most critical component** of your TinyGS ground station. Even with perfect hardware, a poor antenna will receive few packets. This guide provides practical, tested designs from the TinyGS community.

## Quarter-Wave Ground Plane Antenna (Recommended for Beginners)

This is the most popular and recommended antenna for new TinyGS builders - simple, effective, and inexpensive.

### Antenna Design Illustration

**Quarter-Wave Ground Plane Antenna - Technical Drawing**

```
                    ↑
                    │
                    │ 165 mm
                    │ Main Radiator
                    │ (Vertical)
                    │
          ┌─────────●─────────┐
          │    SMA Connector  │
          └─────────┬─────────┘
                    │
            Radial  │  Radial
          ╱ ╱ ╱ ╱ ╱ │ ╱ ╱ ╱ ╱ ╱
         ╱         │         ╱
        ╱ 165mm    │   165mm ╱
       ╱       45°/│\45°    ╱
      ╱___________/ │ \___________╱
      │       (NORTH)       │
      │                     │
(WEST)│         VIEW        │(EAST)
      │      FROM TOP        │
      │                     │
      ╲___________       ___╱
       ╲       45°\│/45° ╱
        ╲       │   │   ╱
         ╲ 165mm│   │165mm╱
          ╲ ╲ ╲ │   │ ╲ ╲ ╲
           ╲ ╲ ╲ │   │ ╲ ╲ ╲
             (SOUTH)

Radial Spacing: 90° apart (N, S, E, W)
All elements: 165 mm length
```

**Image Reference**: Community examples of working quarter-wave antennas can be found in the [TinyGS Telegram Antenna Building Channel](https://t.me/tinyGScom) - See SHIRAKAMI's photos from Sept 12, 2026 showing makeshift dipole achieving excellent results.

### Why This Antenna?

✅ **Pros**:
- Easiest to build and understand
- Omnidirectional reception (receives in all directions)
- ~50Ω impedance with minimal tuning
- Very cost-effective (under $5 in materials)
- Reliable reception for 437 MHz satellites
- Community validated and tested

### Design Specifications for 437 MHz

**Critical measurement - Cut exactly to this length:**
```
Main radiator: 165 mm (cutting to exactly 165mm provides optimal SWR)
Four ground plane radials: 165 mm each
Radial spacing: 90° apart (North, South, East, West positions)
```

**Formula for other frequencies:**
```
Length in mm = 75,000 / Frequency in MHz

Examples:
- 137 MHz (NOAA): 547 mm
- 400 MHz satellite: 187.5 mm
- 868 MHz: 86 mm
```

### Materials Needed

1. **Copper wire**
   - 1 mm diameter recommended (AWG 18)
   - Solid or stranded, doesn't matter
   - 660 mm total (165 mm × 4 radials)

2. **SMA Connector** (right angle is easier)
   - RP-SMA (for standard antennas)
   - Ensure compatibility with your LoRa module

3. **Optional but recommended**:
   - Small plastic or ceramic insulator
   - PVC pipe or plastic tubing for support
   - Solder and soldering iron
   - Heat shrink tubing for weatherproofing

### Step-by-Step Construction

#### Step 1: Prepare the Main Radiator

1. Cut copper wire to exactly **165 mm**
2. Strip about 5 mm of insulation from one end (if using insulated wire)
3. Tin the stripped end with solder
4. Solder to center pin of SMA connector
   - Use minimal heat to avoid damaging the connector
   - Connection should be solid and smooth

#### Step 2: Create Ground Plane Radials

1. Cut **4 pieces** of copper wire, each **165 mm** long
2. Strip and tin the ends like the main radiator
3. Solder to the connector ground ring (the outer part)
   - Space the radials 90° apart
   - Use a ceramic insulator if available to hold spacing
   - Alternatively, build a small plastic bracket

#### Step 3: Support Structure

1. **Vertical mounting** (recommended)
   - Main radiator points straight up
   - Radials extend at 45° downward angle
   - Creates "umbrella" pattern

2. **Mount the antenna**
   - Weatherproof the SMA connector
   - Use PVC tubing or plastic support
   - Keep coax cable short (very important - see cable loss section)

**Soldering Connection Detail**:
```
              SMA Connector
                  │
        ┌─────────┼─────────┐
        │         │         │
        │      (Center)     │
        │         │         │
   ┌────┴──┐      │      ┌──┴────┐
   │ Radial│      │      │Radial │
   │  90°  │      │      │  90°  │
   │       │      │      │       │
   └───────┴──────●──────┴───────┘
                  │
                  │ To 165mm
                  │ Main Radiator
                  │ (VERTICAL UP)
```

#### Step 4: Weatherproofing

1. **Seal the connector**
   - Heat shrink tubing around connection
   - Silicone sealant for extra protection
   - Prevents corrosion

2. **Radial support**
   - Small plastic tubing or zip ties
   - Keep radials at ~45° angle
   - Allows ground reflection to improve gain

### Performance Expectations

**Indoor Setup** (from window or attic):
- Range: 100-200 km depending on signal strength
- Packet receive rate: Moderate (highly variable)
- Best for: Testing and learning

**Outdoor Setup** (roof or mast):
- Range: 200-500+ km
- Packet receive rate: Good to excellent
- Clear sky view is critical

**Community Results** (from Telegram discussions):
- **SHIRAKAMI's Makeshift Dipole**: "180 packets in 12h from indoors is very good indeed!"
  - Used vertical 1/4 wave radiator with ground plane
  - Achieved ~+1dB SNR improvement with proper mounting
  - Source: Telegram Antenna Building channel, Sept 12, 2026
  - Photo: unnamed (46).jpg - showing physical antenna setup with vertical orientation

### Tuning Your Antenna (SWR Optimization)

**Standing Wave Ratio (SWR) Diagram**:
```
SWR Performance Indicator
│
│ Excellent ✓     ▁▂▃
│                ▂▃▄▄▃
│ Good ✓        ▃▄▅█▅▄
│              ▄▅▆███▆▅
│ Poor ✗       ▅▆███████▆
│ ─────────────────────────
│ SWR< 1.5  1.5<SWR<2.0  SWR>2.0
│
```

**Standing Wave Ratio (SWR)** measures how well your antenna is matched to 50Ω impedance:

- **SWR < 1.5**: Excellent ✓
- **SWR 1.5-2.0**: Good ✓
- **SWR > 2.0**: Needs tuning ✗

**How to measure SWR:**
1. Use SWR meter between transmitter and antenna
2. Record readings at lowest and highest frequency
3. Note frequency with worst SWR

**Fine-tuning length:**
- If SWR is high at lower frequencies: antenna too long, trim 2-3 mm
- If SWR is high at higher frequencies: antenna too short, extend slightly
- Trim incrementally - even 1 mm makes a difference!

**Note for TinyGS**: Since TinyGS is receive-only, SWR is less critical than for transmit, but proper impedance matching still improves sensitivity.

## Advanced: "Tape Magic" Ground Plane Enhancement

Community members (including SHIRAKAMI) reported significant improvements by adding copper tape to the antenna ground plane:

### Tape Magic Enhancement Illustration

```
WITHOUT "TAPE MAGIC"          WITH "TAPE MAGIC"
(Standard Quarter-Wave)      (Copper-Taped Ground Plane)

     ↑ Radiator                    ↑ Radiator
     │                            │
    SMA                          SMA
     ●                            ●
     │ Radials                    │ Radials
    ╱ ╲                          ╱ ╲
     ↓                           │ │
                                 │ │ Copper Tape
  Small Ground                   │ │ Wrapped Around
  Plane Effect                   │ │ PVC Cylinder
                                 │ │
                                 ▀▀▀▀▀▀▀
                                 
  Gain: +2-3 dBi              Gain: +3-4 dBi
  SNR: Baseline               SNR: +1dB Improvement
```

**What is "Tape Magic"?**
- Wrap copper tape (adhesive-backed conductive tape) around a cylinder or PVC pipe
- Mount antenna on this larger ground plane
- Dramatically improves ground reflection and antenna gain

**Community Report**:
"Thanks for keeping an eye on the numbers, Stefan! Looks like the tape magic actually worked."
- Improvement: +1 dB SNR gain documented
- Reference: Telegram Antenna Building, Sept 13, 2026
- Photo: unnamed (48).jpg - showing antenna with tape-enhanced ground plane achieving measurable SNR improvement
- Effect: More stable reception and better packet capture

**How to implement:**
1. Use PVC pipe (50-100 mm diameter, ~200 mm length)
2. Wrap with copper tape (adhesive-backed)
3. Mount quarter-wave antenna on top
4. Connection to electronics below
5. Creates artificial ground plane increasing effective gain

## Dipole Antenna (Alternative Design)

**When to use:** When you want slightly better performance than 1/4 wave

**Dipole Antenna Technical Drawing**:
```
Dipole Antenna Front View (Horizontal Mounting)

    171.5 mm          171.5 mm
    ╱────────┐  5mm  ┌────────╲
           gap (gap between elements for isolation)
           
           ●───────●
           │       │
         SMA Connector
           
    Impedance: ~73Ω (close to 50Ω)
    Gain: 2.15 dBi

Side View:
      Top-down orientation (Omnidirectional in azimuth)
      
            RSSI Pattern (viewed from above)
                    │ N
                    │
              ──────●──────  E
              W           
                    │
                    │ S
                    
    Omnidirectional reception in horizontal plane
    Best for satellites with horizontal polarization
```

**Specifications:**
```
Total length: 343 mm (for 437 MHz)
Each arm: 171.5 mm
Gap between arms: 5 mm
Mounting: Horizontal (perpendicular to ground)
```

**Advantages over 1/4 wave:**
- Slightly higher gain (2.15 dBi vs 2-3 dBi)
- Better impedance match (~73Ω, very close to 50Ω)
- Omnidirectional in azimuth

**Disadvantages:**
- Requires gap and insulator between elements
- Slightly more complex construction

## Mounting Guidelines

### Outdoor (Recommended)

**Optimal Mounting Configuration**:
```
                    ANTENNA
                      ▲
                      │ Clear Sky View
                      │ (Ideal: 360° horizon)
                     ╱│╲
                    ╱ │ ╲ Elevation angle
                   ╱  │  ╲ minimizes
                  ╱   │   ╲ obstacles
                 ╱    │    ╲
    ═══════════╱     │     ╲════════════
                 Building/Ground
                 
    Clear View: Most critical factor
    for satellite reception
```

✅ **Location**:
- Roof of building (best altitude)
- Mast or pole on flat ground
- Away from large metal structures
- Clear view of sky (horizon to horizon if possible)
- Vertical mounting for LoRa satellites
- Horizontal mounting for FM satellites

⚠️ **Distance from interference sources**:
- 3+ meters from WiFi router
- 5+ meters from microwave oven
- 10+ meters from cell tower if possible
- Away from power lines

**Weatherproofing**:
- Waterproof connector seals
- Silicone or conformal coating
- UV-resistant materials
- Lightning protection if on mast

### Indoor (For Testing)

✓ Window location (best indoor option)
✓ Attic near roof
✓ Basement window (worst indoor option)

**Expected range reduction**: 30-50% compared to outdoor

## Cable Considerations (Very Important!)

**Cable Loss at 433 MHz - Visual Reference**:
```
Signal Loss by Cable Type & Length

Attenuation (dB)
│
 6│  ╭─────── 10m RG-58 (cheap coax)
 5│  │        ~5-8 dB loss
 4│  │
 3│  ├──────  5m LMR-195 (~2 dB loss)
 2│  │        1m LMR-195 (~0.4 dB loss)
 1│  │
 0├──┴─────────────────────────
   └──────────────────────────
   1m   5m   10m   15m   20m
   Distance (meters)

IMPACT ON RECEPTION:
3 dB loss = 50% signal reduction = ~4x range loss
```

**⚠️ Critical: Cable Loss at 433 MHz**

High-frequency coaxial cables lose signal strength with distance:
- 1 meter LMR-195: ~0.4 dB loss
- 5 meters LMR-195: ~2 dB loss
- 10 meters cheap coax: ~5-8 dB loss

**This loss directly impacts reception range!**

**Recommendations:**
1. **Keep cable as short as physically possible** - This is the #1 priority
2. **Use quality low-loss cable**:
   - LMR-195 or equivalent (0.8mm diameter)
   - LMR-240 for longer runs
   - Avoid cheap RG-58 for long distances

3. **Minimize connectors**:
   - Each connector adds 0.2-0.5 dB loss
   - Direct soldering is best if possible

4. **Routing**:
   - Keep cable away from metal
   - Avoid sharp bends (minimum 2-3 cm radius)
   - Don't coil tightly

## Commercial Antenna Options

**If DIY is not your preference:**

### HYS 433MHz 3dBi Omni Antenna
- **Cost**: ~$15-25
- **Performance**: Good all-around
- **Connector**: SMA (standard)
- **Source**: Amazon and eBay
- **Pro**: Ready to use, consistent quality
- **Con**: Lower gain than optimized DIY

### Diamond Antenna X30A
- **Cost**: ~$50-80
- **Performance**: Excellent (~5.5 dBi gain)
- **Connector**: UHF (requires adapter)
- **Pro**: Professional quality, high gain
- **Con**: More expensive, requires UHF-SMA cable

## Testing Your Antenna

### Initial Testing

1. **Connect and power up** your TinyGS station
2. **Monitor dashboard** for packet reception
3. **Check signal strength** values
4. **Compare with community** averages in your region

### Optimization Process

1. **Day 1**: Install basic antenna, note reception rates
2. **Day 2**: Try different orientations (vertical/horizontal)
3. **Day 3**: Add ground plane improvements (tape magic)
4. **Day 4**: Adjust position if poor results
5. **Day 5+**: Fine-tune based on results

### Common Issues & Solutions

| Problem | Likely Cause | Solution |
|---------|------------|----------|
| No packets | Bad antenna connection | Check solder joints, SMA connector secure |
| Very few packets | Poor antenna design | Verify 165mm length, add radials |
| Intermittent reception | Antenna placement | Move to higher ground, clear obstructions |
| Low SNR values | Weak signal or interference | Reposition antenna, away from WiFi |
| Packets then nothing | Temperature drift | Add TCXO board, ensure ventilation |

## Community Resources

**Related TinyGS Discussions** (Telegram):
- Antenna Building channel: Best practices and tests
- SHIRAKAMI's experiments: Real-world dipole antenna results ([Photos from Sept 12, 2026](https://t.me/tinyGScom))
- Stefan/OE6ISP's technical advice: Advanced antenna design

**External Resources**:
- [AMSAT: Lindenblad Antenna Design](http://www.amsat.org/amsat/articles/w6shp/lindy.html)
- [Double Cross Antenna Theory](http://www.qsl.net/py4zbz/4ant.htm)
- [TinyGS Official Tutorial: Ground Station BOM](https://tinygs.com/tutorials/tinygs_bom/)
- [SWR Measurement and Optimization](https://www.electronics-notes.com/articles/antennas/swr/what-is-swr.php)

## Progression Path

**Start here** → Build 1/4 wave ground plane
↓
**Intermediate** → Add tape magic ground plane
↓
**Advanced** → Build dipole or Yagi with tracking
↓
**Expert** → Multiple antennas, LNA systems, feed horns

---

**Related Pages**: [[Antennas]] | [[Installation Guide]] | [[Supported Hardware]] | [[Common Issues]]  
**Community**: [TinyGS Telegram Antenna Building Channel](https://t.me/tinyGScom)  
**Source**: Community discussions + https://tinygs.com/ official resources