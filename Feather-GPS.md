#### [**welcome aboard**](https://github.com/Ark-IoT/ark-hackprinceton/wiki) > [**kit**](https://github.com/Ark-IoT/ark-hackprinceton/wiki/kit) > [**modules**](https://github.com/Ark-IoT/ark-hackprinceton/wiki/modules/) > **Adafruit Ultimate GPS FeatherWing**

## **Adafruit Ultimate GPS FeatherWing**
<img src="https://cdn-shop.adafruit.com/1200x900/3133-05.jpg" width="800"> 

## pinout

| https://learn.adafruit.com/adafruit-ultimate-gps-featherwing/pinouts |
| :---: |

## specs
- -165 dBm sensitivity, 10 Hz updates, 66 channels
- Only 20mA current draw
- RTC with coin battery backup
- Built-in datalogging
- PPS (pulse per second) output on fix
- Internal patch antenna + u.FL connector for external active antenna
- Fix status LED
- Technical specs
  - Satellites: 22 tracking, 66 searching
  - Patch Antenna Size: 15mm x 15mm x 4mm
  - Update rate: 1 to 10 Hz
  - Position Accuracy: < 3 meters (all GPS technology has about 3m accuracy)
  - Velocity Accuracy: 0.1 meters/s
  - Warm/cold start: 34 seconds
  - Acquisition sensitivity: -145 dBm
  - Tracking sensitivity: -165 dBm
  - Maximum Velocity: 515m/s
  - MTK3339 Operating current: 25mA tracking, 20 mA current draw during navigation
  - Output: NMEA 0183, 9600 baud default
  - DGPS/WAAS/EGNOS supported
  - FCC E911 compliance and AGPS support (Offline mode : EPO valid up to 14 days )
  - Up to 210 PRN channels
  - Jammer detection and reduction
  - Multi-path detection and compensation
- https://www.adafruit.com/product/3133

> The Wing is built around the MTK3339 chipset, a no-nonsense, high-quality GPS module that can track up to 22 satellites on 66 channels, has an excellent high-sensitivity receiver (-165 dB tracking!), and a built in antenna. It can do up to 10 location updates a second for high speed, high sensitivity logging or tracking. Power usage is incredibly low, only 20 mA during navigation.
<br> src: adafruit.com

## guides

| guide | url |
|:--- |:--- |
| | |
| **Adafruit: Ultimate GPS Featherwing Overview**| https://learn.adafruit.com/adafruit-ultimate-gps-featherwing |
| | |
| **MTK3329/MTK3339 command set sheet** | https://cdn-shop.adafruit.com/datasheets/PMTK_A11.pdf |
| | |
| **MTK3329/MTK3339 Datasheet**| https://cdn-shop.adafruit.com/datasheets/GlobalTop-FGPMMOPA6H-Datasheet-V0A.pdf |
| | |
| **LOCUS (built-in-datalogging system) user guide**| https://cdn-shop.adafruit.com/datasheets/GTop+LOCUS+Library+User+Manual-v13.pdf |
| | |
| **Arduino: GPS Tutorials** | https://playground.arduino.cc/Tutorials/GPS |

## libraries

| library | url |
|:--- |:--- |
| | |
| **github: Adafruit GPS Library** | https://github.com/adafruit/Adafruit-GPS-Library |
| | |
| **github: OpenTracker** | https://github.com/geolink/opentracker |
| | |
| **github: TinyGPS** | https://github.com/mikalhart/TinyGPS |
| | |
| **github: NeoGPS** | https://github.com/SlashDevin/NeoGPS |
| | |
| **github: GPSLogger** | https://github.com/grafalex82/GPSLogger |
| | |
| **github: CarEngineDatalogger** | https://github.com/practicalarduino/CarEngineDatalogger |
