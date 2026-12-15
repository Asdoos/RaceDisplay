# Install the firmware

Check the [board model](hardware.md) first. Use only the **Waveshare ESP32-S3-Touch-LCD-4.3B with 16 MB of flash**. If RaceDisplay is already running, skip USB installation and use Wi-Fi or the microSD update below to keep your settings.

## New board over USB

**USB installation erases all flash data, including settings and device credentials.** Leave the vehicle disconnected. Connect only the new board to your computer with a USB data cable.

### Online

1. Open the [web installer](https://racedisplay.an-ri.com/install) in Chrome or Edge on a computer. The page names the supported board and the version it will install. Compare the board with yours.
2. Click **Prepare USB installation** (**USB-Installation vorbereiten**) and wait for the package check. If no package is available, use the offline method with a published release.
3. Confirm that you agree to erase the board. Click **Select USB device and install** (**USB-Gerät auswählen und installieren**), then choose the board in the browser dialog. It is listed as **USB JTAG/serial debug unit**. If the list is empty, try another cable or USB port. A charging-only cable shows no device.

### Offline

1. Download the offline package from the [installer page](https://racedisplay.an-ri.com/install). Save the displayed version and SHA-256 checksum alongside the ZIP before going offline.
2. Follow the ZIP check below. Extract the entire archive and open `Installation.html` in Chrome or Edge. Keep `usb.js` beside it.
3. Check the board and version, confirm erasure and select the USB device. The install button reads **Select USB device and install** (**USB-Gerät auswählen und installieren**). If Web Serial is unavailable, see `USB.txt` in the ZIP.

For either method, keep the cable connected until installation finishes and the board restarts. Return to [step 3 of the bench test](bauanleitung.md) to check the display, touch controls and card.

### Check the ZIP before extracting it

In the download folder, replace `FILE.zip` with the actual filename. Run `Get-FileHash -Algorithm SHA256 "FILE.zip"` in Windows PowerShell, `shasum -a 256 "FILE.zip"` on macOS or `sha256sum "FILE.zip"` on Linux. Compare the full hash with the SHA-256 value you saved. If they differ, stop and download the package and checksum again.

[GitHub Releases](https://github.com/Asdoos/RaceDisplay/releases) may offer an older version. For that download, use the RaceDisplay ZIP under **Assets** and the entry for that filename in `SHA256SUMS` from the same release. The installer in build 592 is German only.

## Update over Wi-Fi

For the public release firmware, you can check for updates without an account or portal pairing. While stationary, connect to Wi-Fi with internet access and open **Menu → Service → Check for updates**. Check the version before confirming. Keep the display powered through the restart and self-test. If the check fails, use the microSD instructions below.

## Update via microSD

1. Back up the card. Download and verify the offline ZIP as described above. Continue only if the version is newer than the one on the display. Extract it and copy only `firmware.bin` from the top level of the ZIP to the root of the card. The display also offers `.bin` files from a folder named `update`, which an earlier download may have created. Move such files to your computer so only the new one is offered.
2. Unplug the display, insert the card and plug it in again. Open **Menu → Service → Update from SD** (German firmware: **Menü → Dienst → Update von SD**).
3. Check the version and tap **Install** (**Installieren**). Keep the display powered throughout the update, restart and self-test.
4. After about 30 seconds, check the version under **Service** and confirm your settings are intact. If the previous version is still active, check the file and power supply. See [troubleshooting](faq.md).

If the card holds the version that is already running, the display says so and you can skip the update. Right after a USB installation there is nothing newer to install.

Continue to [setup](einrichtung.md).
