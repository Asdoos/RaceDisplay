# Which display should I buy?

Check the **full model number** in the listing. The number 4.3 describes the screen size. The **B** suffix identifies the variant used in the reference build.

| Waveshare model | Part number | Selection guide |
|---|---|---|
| ESP32-S3-Touch-LCD-4.3B | 27848 | Reference board. Budget for a separate enclosure. |
| ESP32-S3-Touch-LCD-4.3B-BOX | 28141 | Includes an enclosure. Check clearance for cables and mounting hardware before buying. Installation of this variant remains untested. |

The reference board combines an 800 × 480 touchscreen, an ESP32-S3 with 16 MB of flash and 8 MB of PSRAM, a CAN connector and a microSD slot. The CAN transceiver is on the board. An ELM327 Bluetooth adapter is unsuitable for this build.

## Identify the connectors

| Label | Use |
|---|---|
| USB-C | Data and 5 V bench power |
| TF | microSD card for recordings and updates |
| CANH and CANL | Vehicle diagnostics |
| VIN and GND | Separate DC input for vehicle power |

Compare your board with the [Waveshare connector diagram](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3B). The manufacturer specifies 7–36 V for the DC input. This rating alone does not establish that the board can withstand voltage spikes in a vehicle.

Continue to the [parts list](einkaufsliste.md).
