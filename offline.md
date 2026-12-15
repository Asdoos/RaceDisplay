# Track days without internet access

Once set up, RaceDisplay can display vehicle data, receive RaceBox data over Bluetooth and save sessions to microSD. Lap timing requires the correct track layout on the device.

## Before leaving

1. Turn off Wi-Fi on the display and restart it.
2. Check that the desired layout is available under **Track**.
3. Check the memory card, clock and RaceBox reception outdoors.

## Create circuits without the portal

Download the [offline editor](downloads/strecken.html) and open the saved HTML file locally. On GitHub, open the file and choose **Download raw file**. The extracted installation package includes it under `docs/downloads/`. For each circuit, enter a name, both ends of the start/finish line and the minimum lap time. Use coordinates you measured yourself. Save all the tracks together as `index.json`. These lines require no outline files. The editor works offline and discards your entries when closed.

The [sample package](downloads/index.json) contains a fictional line. Use “Demo - nur Importtest” only to test imports.

**Back up your current selection.** Importing replaces the existing package. A later portal sync can overwrite your custom tracks. Keep the original file. Before the next import, copy the card’s `racedisplay/tracks` folder to your computer. If present, `index.json.done` holds the last successful card import. The next import replaces it. To import it again, copy it back as `index.json` with its matching `.rdol` files. This copy excludes later portal changes.

## Import tracks from the card

Copy your own `index.json` or the sample to the card as `racedisplay/tracks/index.json`, relative to the card root. On a blank card, create the folders `racedisplay` and `tracks` first. If you received a complete RaceDisplay track package, place its `.rdol` outline files alongside the index. Keep the original filenames.

Unplug the display, insert the card and plug it in again. The device checks the package at startup. The list under **Track** then shows your circuits. With the sample it shows “Demo - nur Importtest”. A single GPS recording cannot replace a track package.

After a successful import the file on the card is named `index.json.done`. If the name is unchanged and the list did not change, the display did not accept the file. Create it again with the editor. The firmware has no preinstalled tracks. You can [update existing firmware by card](installation.md).

Return to the [overview](README.md).
