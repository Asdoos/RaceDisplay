# Which data can your vehicle provide?

Lap times and live deltas require a RaceBox Mini or Mini S and the correct track layout. These features work independently of the vehicle profile.

RaceDisplay reads engine data through OBD-II. The generic profile requests standard readings over Classical CAN with 11-bit identifiers. The available readings depend on the engine, transmission and ECU. A matching connector alone does not guarantee support.

> **CAN FD is unsupported.** RaceDisplay cannot read values that your vehicle provides exclusively over CAN FD at the OBD-II port. RaceBox lap times and live deltas still work.

## Set up your vehicle

Add your car under **Vehicles**. New vehicles start with the generic OBD-II profile, labelled **OBD-II (generisch)**. While parked, check which readings arrive before setting up the dashboard and alerts. Selecting a vehicle name alone leaves the profile unchanged.

## Share your results

Include the model, model year, engine, transmission, firmware version and a list of readings received. Omit the VIN, registration plate, location and personal driving data.

See the [parts list](einkaufsliste.md).
