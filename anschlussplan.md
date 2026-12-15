# Reference wiring diagram

> **Beta test status** · Permanent installation on ignition-switched power is not approved yet. Cranking, start-stop and shutdown tests are pending. A removable supply for portable use also remains untested. Leave the vehicle disconnected for the [bench test](bauanleitung.md).

| Source | Waveshare board connection | Function |
|---|---|---|
| OBD-II pin 6 | CANH | CAN High |
| OBD-II pin 14 | CANL | CAN Low |
| Ignition-switched power, terminal 15, with a dedicated fuse | VIN | Switched supply |
| Suitable vehicle ground point | GND | Supply return |
| OBD-II pin 16 | Leave disconnected and insulate | Battery voltage may be present even with the ignition off |

**Terminal 15** refers to ignition-switched positive voltage in the vehicle electrical system. It does not refer to an OBD connector pin.

This diagram uses the [Waveshare connector overview](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3B) and the [CSS Electronics OBD-II pinout](https://www.csselectronics.com/pages/obd2-explained-simple-intro). The wiring diagram for your specific vehicle takes precedence.

Return to the [assembly guide](bauanleitung.md).
