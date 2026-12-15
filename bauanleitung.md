# Assemble and test the display

You need a [compatible display](hardware.md), a USB data cable and a microSD card formatted as FAT32 or exFAT. Leave the vehicle disconnected during testing.

## 1. Insert the memory card

Place the display on a dry, nonconductive surface. With the power off, slide the card into the slot marked TF. If you feel resistance, check the orientation.

## 2. Connect the display

Connect the display directly to your computer via USB. If the computer fails to detect it, try another data cable or USB port.

**New board or factory test screen?** [Install RaceDisplay over USB](installation.md). After the restart, return to step 3.

**Already running RaceDisplay?** Go straight to step 3. To install a newer version, use the [microSD update](installation.md).

## 3. Test RaceDisplay

- [ ] The home screen appears.
- [ ] The menu in the top left opens and closes.
- [ ] No memory card warning appears. A missing or unreadable card shows a banner and a red **SD** marker. Allow up to 30 seconds after inserting a card.
- [ ] The home screen reappears after a restart. The display has no power switch. Unplug the USB cable to switch it off and plug it in again to switch it on.

Missing readings are normal without a vehicle or RaceBox. See [troubleshooting](faq.md) for help.

**Simulator example.** The screenshot shows the German interface with sample data. On the bench, check that the controls respond.

![Simulated lap times on the display](bilder/seite-1.png)

## 4. Fit the enclosure

1. Unplug USB and remove the card. Lay out the front frame, rear cover and USB collar. Check that the four M2 inserts sit flush in the frame.
2. Leave the liner on the pre-fitted adhesive tape and test-fit the display in the frame. Align the USB and TF openings. Fit the separately printed USB collar at the socket and check its position before closing the case. Avoid pressure on the glass.
3. Once the openings align, lift the display out, remove the tape liner and bond the display to the frame in the position you just checked. If the tape is missing, verify the mounting method before assembly.
4. Fit the rear cover. Check that all four corner holes line up with the inserts and that the cable exit is clear. No wire should be trapped between the halves.
5. Start all four M2 × 16 mm screws and tighten evenly in a diagonal pattern. If a gap remains or the cover bends, check the alignment before continuing.
6. Confirm that the card and USB plug fit without pressing against the enclosure. Repeat the bench test in section 3. The display, touch controls and card should work as they did before assembly.

## 5. Mount example for the Leon 5F

![Enclosure and 15° adapter plate dimensions in millimetres](bilder/mount.svg)

**A – Enclosure.** Overall size 115.8 × 85 × 21.6 mm. The four screw centres form a 99 × 73.2 mm rectangle.

**B – 15° adapter plate.** The flat mounting face measures 119.89 × 78.5 mm. Allow 121.2 × 78.5 × 34.87 mm for the entire angled plate. The two 3.4 × 67.4 mm slots are 38 mm apart. The 64 mm dimension runs between the centres of each slot’s rounded ends. Use the drawing to check dimensions only, not as a drilling template.

1. Compare the location left of the steering wheel with the [ProClip 804891](https://www.brodit24.de/Brodit-ProClip/Seat/Leon/Brodit-ProClip-804891-fuer-Seat-Leon.html) illustration. Follow Brodit’s instructions for the clip.
2. The flat face of the plate screws directly to the ProClip. Check slot alignment and screw head clearance before fastening. No intermediate Brodit adapter is required. The screw size for this joint is still unconfirmed.
3. Align the rear cover guides with the plate. With the vehicle parked, check that the display slides on and off without tools. Keep cables clear of the sliding path.

> **Reference build status.** The additional retaining screw on the slide is unused on this build. The adapter plate itself remains screwed to the ProClip. Retention while driving has not been approved.

Continue to [setup](einrichtung.md). The [general wiring guide](anschlussplan.md) explains what still needs testing before vehicle installation.
