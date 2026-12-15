# Parts list

Start with the bench test. Add a RaceBox for lap timing, an OBD cable for vehicle readings, or both. You can try the display before buying a mount.

## Budget for Germany · December 2026

| Build | Estimated total | Included |
|---|---|---|
| Bench test | €45–85 | Board, microSD and USB data cable, allowing for reuse of accessories |
| Leon reference build without GPS | €125–220 | Bench parts, ProClip, self-printed enclosure and adapter, hardware and OBD cable |
| Same build with GPS | €315–540 | Reference build plus one RaceBox Mini or Mini S |

These are planning ranges based on the supplier links below. The lower end assumes some parts are already on hand. The upper end allows for buying a [500 g spool of PA12-CF](https://filamentsdb.com/de/filaments/fiberlogy-pa12-cf-black). Budget separately for shipping, computer, reader, tools, printer, vehicle wiring, power supply and workshop labour. Ask for a separate quote if you need printed parts.

## Bench test

| Qty | Part | Selection and source |
|---|---|---|
| 1 | [Waveshare ESP32-S3-Touch-LCD-4.3B](https://www.waveshare.com/esp32-s3-touch-lcd-4.3b.htm) | **27848**, 16 MB flash, bare board. [Manufacturer specifications](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3B). Check for the 16-pin terminal block before ordering spares. See [board variants](hardware.md). |
| 1 | USB data cable | USB-C at the display, matching plug at the computer. A charging-only cable cannot install firmware. |
| 1 | microSD card | 8–32 GB recommended, FAT32 or exFAT. Needed for the storage check, offline circuit import, recordings and card updates. [Card examples](https://www.berrybase.de/multimedia-office/speicherkarten-usb-sticks/) |
| 1 | Computer with a built-in or USB card reader | Chrome or Edge for USB installation. Use the reader to transfer files. |

## Enclosure and mount

**Mechanical kit on request.** Write to [admin@race-display.com](mailto:admin@race-display.com). The kit includes the enclosure with USB collar, one adapter plate of your choice, fitted inserts and matching screws. You supply the display, electronics and vehicle mount. If you have the kit, skip the first three rows. The print files are not published yet. They follow after the trial print, see the [roadmap](roadmap.md).

| Qty | Part | Reference build |
|---|---|---|
| 1 set | Enclosure and USB collar | PA12-CF front, rear cover and collar. Print the collar separately. A trial print of the new files is pending. |
| 1 | Adapter plate | 15° on the reference Leon. The straight and 10° versions are alternatives. Choose one. |
| 4 pairs | [ruthex RX-M2x4 inserts](https://www.ruthex.de/collections/gewindeeinsatze/products/ruthex-gewindeeinsatz-m2-70-stuck-rx-m2x4-messing-gewindebuchsen) and M2 × 16 mm screws | Four enclosure corners. Check that the screw heads fit the Ø4.2 mm recesses, 2.5 mm deep. |
| 1 | [Brodit ProClip 804891](https://www.brodit24.de/Brodit-ProClip/Seat/Leon/Brodit-ProClip-804891-fuer-Seat-Leon.html) | Seat Leon 5F, left of the steering wheel. Check model year and dashboard layout. The plate screws directly to the clip. For another vehicle check the mount against the [dimensioned drawing](bauanleitung.md). |
| 1 set | Plate-to-ProClip fasteners | Quantity, length and head type are still unconfirmed. The four M2 × 16 mm screws are for the enclosure only. |

The reference display came with adhesive tape already fitted. Check your display before buying any additional tape.

Use drivers matching the screw heads. Self-printing also requires a printer suitable for PA12-CF and a tool for fitting the inserts.

## Optional functions and vehicle installation

| Qty | Purpose | What to buy |
|---|---|---|
| 1 | GPS lap timing and live delta | [RaceBox Mini or Mini S](https://racebox-shop.eu/). You also need a matching [circuit layout](offline.md). OBD is optional. |
| 1 | [Vehicle readings](fahrzeuge.md) | 16-pin J1962 plug with free wire ends and documented pinout. Measure the cable route. [KDS 38072-D5](https://kds-online.de/de/obd-2-kabel-offen-l-d3-5-0m-hiq-plus-j1962m-typ-b-offen.html) illustrates the cable type only. This specific cable and length have not been tested. |
| 1 set | Vehicle power and cable protection | Allow for connectors, fuse, wiring, insulation, abrasion protection and strain relief. Have an automotive specialist specify the parts. Read the [wiring test status](anschlussplan.md) before buying. |

Continue to [assembly and bench testing](bauanleitung.md).
