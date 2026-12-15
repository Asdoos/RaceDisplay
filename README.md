# Build your own RaceDisplay

[Deutsch](de/README.md)

Follow each lap on a 4.3-inch touchscreen and review your session later in the driver portal. A RaceBox can time laps without an OBD connection. The engine data you can display depends on your vehicle.

RaceDisplay is intended for track days and private, noncommercial builds. The firmware and portal are free to use. The source code remains private. See the [license and terms of use](LICENSE.md).

> **Public beta** · Firmware for new boards is available for USB installation. Test the board on the bench first. Permanent installation on ignition-switched power is still under evaluation and has yet to be approved.

For the **Waveshare ESP32-S3-Touch-LCD-4.3B (16 MB flash)**, use the [web installer](https://racedisplay.an-ri.com/install). The same page provides the offline ZIP and its SHA-256 checksum for USB installation and microSD updates. Follow the [installation guide](installation.md) for either method.
[GitHub Releases](https://github.com/Asdoos/RaceDisplay/releases) may list an older version. Check a ZIP from there against its own release’s `SHA256SUMS`.

## What do you want to try?

| Goal | What you need |
|---|---|
| Test the display and touch controls on the bench | Board, USB data cable and computer. Add a microSD card for the storage check. |
| Display vehicle data | A compatible vehicle profile, OBD cable and power supply in addition to the board |
| View lap times and live deltas | RaceBox Mini or Mini S with satellite reception and the correct track layout |
| Save sessions and best times | microSD card |

## From buying parts to your first drive

1. Check [vehicle compatibility and available data](fahrzeuge.md) before ordering parts.
2. Compare [hardware options](hardware.md) and work through the [parts list](einkaufsliste.md).
3. Follow the [assembly guide](bauanleitung.md) and [install the firmware](installation.md).
4. [Set up the display](einrichtung.md) and try the [controls](bedienung.md) while parked.
5. Check [what works offline](offline.md) before your track day. See [troubleshooting](faq.md) if you run into problems. The [roadmap](roadmap.md) shows what is available and what is planned.

## Simulator screenshots

![Lap times](bilder/seite-1.png)
![Temperatures](bilder/seite-2.png)
![Time comparison](bilder/seite-3.png)

These screens use sample data. Find approved installation packages under **Releases**.
To report a problem, open **Issues** and select the build or vehicle test template.
