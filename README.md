# 🔭 ETX-LINK-506 for Stellarium Plus (Mobile)

> ⚠️ **Project Status:** Still under active development — contributions and help are greatly appreciated!

![ETX-LINK-506 Module](FQBJNFGMULLV49W.webp)

---

## 📖 Scope of Project

The **ETX Link 506** module enables wireless Bluetooth communication between **Stellarium Plus (Mobile)** and the **Meade\* ETX-70AT** telescope via the **#506 CCS** (*Connector Cable Set*) module.

> **Note:** This module does **not** replace the Autostar #494 hand controller or the #506 CCS module—both are still required.

### Compatibility
While originally designed for the **ETX-70**, this module can also be used with other Meade telescopes sharing the **Autostar #494** hand controller:
* **ETX Series:** ETX-60 / 70 / 80 (AT/TC)
* **DS Series:** DS-2060 / 2070 / 2080 / 2090 / 1114 / 2114 / 2130 (AT)
* **Other Series:** DSX and Starfinder Series
* ❌ **Not Compatible:** LX Series

*\* Meade Instruments, founded in 1972 in California by John Diebel, became famous for popularizing Schmidt-Cassegrain telescopes such as the LX200 and ETX lines. Following asset auctions in early 2025, replacement parts have become increasingly scarce.*

---

## 🛠️ Bill of Materials (BOM)

| Component | Notes |
| :--- | :--- |
| **Meade #506 CCS** | *No longer available from the original seller* |
| **ESP32 WROOM D1 Mini** | Main microcontroller |
| **5V–3.3V Level Shifter** | Logic level conversion |
| **DD4012SA 5V Converter** | Step-down voltage regulator |
| **1N5819 Schottky Diode** | Reverse polarity / voltage drop protection |
| **Piezo Buzzer** | Audio status & button feedback |
| **Tactile Push Button** | Multi-function user control |
| **LED + 3.9kΩ Resistor** | *Optional — Visual COMMS indicator* |
| **100nF / 100–470µF Capacitor** | *Optional — Power rail filtering* |

> ⚠️ **IMPORTANT:** Always verify the pinout of your **RJ-11 connector** (RS-232 SUB-D9 side) before wiring, as it may differ from the provided diagram.

---

## 🚀 Quick Start

### 🟢 Starting a Session
1. **Power on** the telescope.
2. On the Autostar hand controller, set the **Date, Time, Time Zone, and Location** (if not already configured).
3. Place the telescope in the **HOME position** (*optical tube leveled and aligned North*).
4. **Hold the ETX Link button** until the **1st beep** to register the HOME position.
5. Perform the **star alignment** on the Autostar controller.
6. Open **Stellarium Plus (Mobile)** and connect via Bluetooth to **`EXT Link 506`**.
7. Verify that **Time and Position** are synced *(if not, disconnect and reconnect Bluetooth)*.

### 🔴 Ending a Session
1. **Hold the ETX Link button** until the **2nd beep** to park the telescope.
2. **Power off** the telescope.
3. **Disconnect and quit** Stellarium Plus.

---

## ⚙️ Operation & Button Controls

### Normal Power-Up
Power on the telescope. After ~2 seconds, you will hear a **2-tone READY beep** from the ETX Link module alongside a low-tone beep from the Autostar handset. The system is now ready.

> 💡 **IMPORTANT:** The Autostar LCD screen automatically turns off after a timeout and cannot be woken up. Always use the **ETX Link physical button** to park the telescope at the end of your session.

### Button Reference Guide

| Action | Button Hold Time | Audio Feedback | Description |
| :--- | :---: | :---: | :--- |
| **Set HOME / Sync Info** | `~2 seconds` | 1 beep &#8594; 2-beep confirm | Transfers HOME position & telescope info to the module after alignment. |
| **Park Telescope** | `~4 seconds` | 2nd beep &#8594; 3-tone warning | Moves the telescope tube back to the HOME (parking) position. |
| **Reboot Module** | `~6 seconds` | 3 beeps | Immediately reboots the ETX Link module. |
| **Factory Reset** | *Hold at power-on* | 1 beep | Restores all parameters to factory defaults. |

#### Detailed Workflow
* **Aligning the Telescope:** On the Autostar handset, enter your Date/Time, Time Zone, and Location. Navigate to `Setup > Alignment > Easy` (using the scroll keys near the `SPEED` button) and complete the alignment. Hold the ETX Link button for **~2 seconds** until the beep, then release. A **2-beep confirmation** indicates that the HOME position and telescope data have been transferred.
* **Parking the Telescope:** At the end of your session, hold the button for **~4 seconds** until the second beep and release. A **3-tone warning beep** will sound right before the motors move the tube back to the HOME position.

---

## 💻 Development & Debugging

### Serial Console Setup
You can communicate directly with the ETX Link module over USB using a serial terminal (such as **Termite** or **PuTTY**) with the following settings:
* **Baud Rate:** `115200`
* **Data Bits:** `8`
* **Parity:** `None`
* **Stop Bits:** `1`

### PC Debugging with Stellarium
A secondary Serial Port is available for debugging using **Stellarium for PC** and a **3.3V USB-to-Serial cable adapter**.
In Stellarium's *Telescope Configuration* menu, select:
* **Connection:** Direct with serial port
* **Coordinate System:** `JNow`
* **Device Model:** `Meade ETX-70 (#494 Autostar, #506 CCS)`

---

## ⌨️ Console Commands

### Module Commands
Send the following commands via the USB serial console:

| Command | Description |
| :--- | :--- |
| `PARK` | Park the telescope tube to the HOME position. |
| `HOME` | Set current position as HOME and fetch Autostar info (Date, Time, TZ, Lat, Long). |
| `MOUNT=` | Set mount type: `0` = Polar, `1` = AltAz *(reboot required)*. |
| `COMMS=` | Select astro app source: `0` = AUX, `1` = BLT *(reboot required)*. |
| `PARAMS` | Print current ETX Link module parameters. |
| `LOG` | Print LX200 debug messages. |
| `SAVE` | Save parameters permanently to survive reboots. |
| `BOOT` | Reboot the module. |

### LX200 Protocol Commands
Standard LX200 commands can also be sent through the console to configure the module or the Autostar handset:

```text
#:SGsHH.H#     Set Time Zone* (e.g., Paris #:SG-02.0# to GMT)
#:SCMM/DD/YY#  Set Date (e.g., #:SC09/25/26#)
#:SLHH:MM:SS#  Set Local Time (e.g., #:SL17:35:00#)
#:StsDD*MM#    Set Latitude (e.g., Paris #:St+48*51# | +North, -South)
#:SgsDDD*MM#   Set Longitude (e.g., Paris #:Sg002*20# | [0-360] CW)
```
*\* Note: The LX200 protocol requires an inverted sign for the time zone offset.*

### Contributing to the Code
Source files for the **ESP32 WROOM D1 Mini** (built with **Arduino IDE**) are located in the `SRC` folder. If you wish to tackle remaining issues or improve the firmware, feel free to contribute and share your progress!

---

## 📱 Mobile App Optimization (Stellarium Plus)

If Stellarium Plus stops responding or loses connection during observation, adjust the following settings on your mobile device or tablet:

1. **Keep the Screen Awake**
   * Go to **Settings > Display > Screen timeout** (or *Sleep / Auto screen off*).
   * Set to **10 minutes**, **30 minutes**, or **Never**.
   * *Alternative:* Enable **Keep screen on** inside your astronomy app under **Settings > User Interface**.
2. **Disable Battery Optimization**
   * Go to **Settings > Apps > [Your Astro App] > App battery usage**.
   * Switch from *Optimized* to **Unrestricted**.
3. **Configure Location Permissions**
   * Go to **Settings > Location > App permissions > [Your Astro App]**.
   * Select **"Allow all the time"** *(avoid "Allow only while using the app")*.
   * Enable **"Use precise location"**.

---

## 🔧 Troubleshooting & Known Issues

For live diagnostics, monitor the USB serial output using **PuTTY** or **Termite**.

> **Acknowledgments:** Most technical challenges stem from the complex firmware design of the Autostar #494 / #506 CCS and the lack of official documentation. Special thanks to the astronomy community members who reverse-engineered and documented the Meade protocol.

### 1. Intermittent Communication Hangs (~10 seconds)
* **Symptom:** Serial communication occasionally freezes for about 10 seconds before resuming, temporarily blocking the telescope marker or causing `GOTO`/`SYNC` commands to be ignored.
* **Cause:** This behavior is inherent to the ETX / Autostar #494 + #506 CCS hardware. The Autostar continuously polls the #506 CCS with the byte pattern `0x03 0x11 0x03`, expecting a message byte length in return. Random shifts in datagram synchronization can cause the line to read high (`0xFF`), tricking the Autostar into waiting for 255 characters before timing out.

### 2. `SYNC` Command Crashes the Autostar
* **Symptom:** Sending `SYNC` commands (`Sr`/`Sd`/`MS`/`CM`) from Stellarium or a serial terminal can occasionally crash the Autostar #494 controller.
* **Workaround:** `SYNC` commands sent from Stellarium are intentionally ignored in the firmware to prevent crashes.
* **Known Side Effect:** Because `SYNC` is disabled in the code, sidereal tracking is not automatically re-enabled after a `GOTO` command.
