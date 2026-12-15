# First start

Begin with the [bench test](bauanleitung.md). Basic setup works without Wi-Fi. Bilingual firmware starts in English. To change it, open **Settings → Display → Language** and restart the display. Units are independent of language.

Newer firmware opens a **setup wizard** on the first start and after a factory reset. It leads through language, units, memory card check, vehicle, RaceBox, Wi-Fi and driver portal. Choosing the other language restarts the display once and continues with the units. **Next** passes any step and **Skip setup** leaves the wizard, so you reach the dashboard without a vehicle, RaceBox, internet connection or account. Start it again under **Settings → System → Setup wizard**. Its last page and **Settings → System → Demo lap** show a simulated lap without a vehicle; the status bar reads DEMO, nothing is recorded, and a tap on DEMO ends it. If your firmware starts directly on the dashboard, set the same things in the menu as described below. For older German-only builds, use the [German setup guide](de/einrichtung.md).

## Time and display

Tap the three lines in the top left to open the menu. Choose the time and units under **Settings**. If the clock shows `--:--`, set it manually or wait for the RaceBox time. Select a dashboard under **Pages**.

## Connect a RaceBox

1. Turn on the RaceBox Mini or Mini S and take it outdoors to test reception.
2. Open **Settings → RaceBox**, enable Bluetooth and tap **Search**.
3. Select your device. Enable **Connect automatically** if desired.
4. Check the satellite icon in the menu. Green indicates a 3D position fix.

## Check the track layout

Open **Track** and match the selected variant to the layout you will drive. Bluetooth alone provides no start line. If the list is empty, install a [track package](offline.md).

## Check the vehicle profile

Open **Vehicles** and check the active vehicle. Use **Add** to add another. New vehicles start with the generic OBD-II profile. Check [available readings](fahrzeuge.md) on your car before configuring alerts or the shift light.

## Optional driver portal connection

Connect to a 2.4 GHz network under **Settings → Wi-Fi → Add network**. For a new account, select **Sign up for free** in the [driver portal](https://racedisplay.an-ri.com/app) and request a link. Follow it within 30 minutes. For an existing account without an email address, sign in and open **Password → Add email address**. Copy the emailed link into the form and confirm with your current password. You can also delete an account under **Password** if no devices are linked.

Pairing requires a driver account and Wi-Fi with internet access. Stay parked and end any active session. If the display already has device credentials, you can continue using them.

1. On the display, open **Menu → Service → Request code**.
2. Sign in to the driver portal. Open **My devices → Connect display**.
3. Enter the eight-character code and a display name. Select **Submit code**. The code expires after five minutes.
4. Tap **Check** on the display. Select **Confirm → Connect** only if you see your own username. For any other name, select **New code**.
5. In the portal, tap **Refresh device list**. You can now select offline tracks. Automatic uploads remain off initially.

Request a new code if time runs out or the service restarts. If the connection drops during confirmation, you can retry.

### Unlink or transfer a device

In the portal, select the correct display under **My devices** and choose **Disconnect**. Existing sessions stay in your account. Then select **Service → Remove access** on the display. This second step removes only the local credentials.

Before handing over a device, remove the microSD card and reset the display to factory settings. The card may still contain sessions and backups with credentials. Use your own empty card in a secondhand display.

Continue to [controls](bedienung.md).
