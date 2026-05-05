⚙️ Remove Eddy_NG

Connect via SSH and run: 

cd ~/eddy-ng && ./install.sh --uninstall && cd ~/klipper && git pull

But if you experience problems with updating Klipper via git commands, you can manually clear out eddy-ng changes directly with:

cd ~/klipper && git restore src/Makefile klippy/extras/bed_mesh.py

⚙️ Step-by-Step: BTT Eddy USB Setup & Calibration for Sovol SV08 (Mainline Klipper)
https://youtu.be/xnGhGZesipI?si=ITTud6lQNlf95Gel

1. Connect via SSH and ensure you’re on Mainline Klipper:cd ~/klipper && git checkout master
2. With kiauh update all (min version v0.13.0-641)
3. Install katapult in BTT Eddy (https://github.com/Rappetor/katapult-on-btt-eddy)
4. Power off your BTT Eddy (e.g. pulling the USB plug, turning off the printer etc.)
5. Press and hold the little boot button on top of the BTT Eddy and power up the BTT Eddy (e.g. plugging the USB cable back in or turning the printer back on etc.)
6. Once powered on wait a few seconds and you can release the button again, it should now be in boot/DFU mode.
7. Check if BTT Eddy is in boot mode with: lsusb

It should look something like this:

	ID: 2e8a:0003 Raspberry Pi RP2 Boot

8. Now we are going to configure, build and flash the Katapult firmware for the BTT Eddy.

cd ~/katapult && make menuconfig KCONFIG_CONFIG=eddy

Configure the Katapult firmware as shown in the screenshot (Eddy_Katapult_Menuconfig.jpg) . Press [Q] to quit and save changes.

9. We shall now build and flash the Katapult firmware to our BTT Eddy. Remember that address (in 7) ? We need it here.

	make clean KCONFIG_CONFIG=eddy
	make flash FLASH_DEVICE=2e8a:0003 KCONFIG_CONFIG=eddy

10. Check if Katapult has been flashed succesfully

ls /dev/serial/by-id/*

/dev/serial/by-id/usb-katapult_rp2040_45474E621A862D4A-if00

11. Flash Firmware klipper to Eddy

cd ~/klipper/

sudo nano update_klipper_mcus_sv08.sh

Use your serial id

Edit line EDDYSERIAL='' to EDDYSERIAL='45474E621A862D4A-if00'

Save changes and exit -> CTRL + O -> CTRL + X

Run:

./update_klipper_mcus_sv08.sh

Select opyion 3, now configure (Eddy_Klipper_Menuconfig.jpg) . Press [Q] to quit and save changes.

Now flasing and wait

12. Change mcu serial in /options/probe/eddy_tap.cfg (use ls /dev/serial/by-id/* in 10)

Save and restart


🔌 Drive Current Calibration

13. Move manual the toolhead to 20mm above the bed. If you plan to use it as an endstop, move the gantry manually to this position.
14. Run the calibration command in your Klipper terminal:

LDC_CALIBRATE_DRIVE_CURRENT CHIP=btt_eddy 

Result typical value 14 to 16

SAVE_CONFIG

📏 Mapping Eddy Readings to Nozzle Heights

15. Edit saved_variables.cfg

Change show_freq = '' to show_freq = '1'

Save and restart

16. Run:

This macro include G28 X Y and SET_KINEMATIC_POSITION Z=346

PROBE_EDDY_CURRENT_CALIBRATE_AUTO CHIP=btt_eddy

Result:

probe_eddy_current: noise 0.000875mm, MAD_Hz=15.350 in 4038 queries

17. Follow the Klipper UI prompt:Lower the nozzle until it grips a piece of paper placed on the bed (classic paper test method). The paper should slide with some resistance.
18. Accept the prompt and let Eddy map height readings.When finished, run:

SAVE_CONFIG

----------------------------------------------------------------------------------------------------------------------------------------

The NEW

⚙️ Edyy Tap with klipper Automatic way

Check periodically for any changes --> https://www.klipper3d.org/Eddy_Probe.html?h=temperature_probe#tap-calibration

1. Clean nozzle run:

G28

CLEAN_NOZZLE_TAP

TURN_OFF_HEATERS

2. Move the nozzle to center and Z = 30 mm

G28

G0 Z30 F1000

3. Starting the initial setup, hover your mouse over the emergency stop button.

PROBE_EDDY_CURRENT_TAP_CALIBRATE TAP=guess

		Ideally the above command will cause the probe to descend until it hits the bed, lift away from the bed, and then report a valid probe result. If the attempt was successful then continue to the next step.

4. Second Setup tap_threshold

G28

G0 Z30 F1000

PROBE_EDDY_CURRENT_TAP_CALIBRATE TAP=refine

		Ideally this command will also succeed. If the attempt was successful then continue to the next step.

5. Verify tap_threshold

G28

G0 Z30 F1000

PROBE_EDDY_CURRENT_TAP_CALIBRATE TAP=verify

		This command will probe the bed five times in a row. Ideally the above command will also succeed. If the attempt was successful then continue to the next step.

6. If all of the above steps are successful then one can issue a SAVE_CONFIG command to save the "tap_threshold" parameter to the printer.cfg file. Calibration should now be complete.

7. How to fix save_config problem

SAVE_CONFIG section 'probe_eddy_current btt_eddy' option 'tap_threshold' conflicts with included value

Edit /config/options/probe/eddy_tap.cfg

tap_threshold: 10 to #tap_threshold: 10

Save this file (only save)

Now:

SAVE_CONFIG

⚙️ Edyy Tap with klipper Manual way

1. If any of the steps above did not succeed then it may be necessary to troubleshoot and manually determine an appropriate tap_threshold. 

2. When running the command

PROBE_EDDY_CURRENT_CALIBRATE_AUTO CHIP=btt_eddy

Result:

probe_eddy_current: noise 0.000756mm, MAD_Hz=8.909 in 2525 queries

tap_threshold = 8.909 * 2 = 17.818

3. Run this command to configure

G28

G0 Z10 F1000

PROBE METHOD=tap TAP_THRESHOLD=17.818

		In general, if a probe attempt halts before making contact with the bed, then this indicates that the provided TAP_THRESHOLD parameter is too low. Try increasing it by about 10% and retry. Similarly, if a probe attempt does not halt after making contact with the bed then it indicates that TAP_THRESHOLD is too high. Consider decreasing the attempted value in half.

----------------------------------------------------------------------------------------------------------------------------------------

🌡️ Temperature Compensation Calibration (Eddy USB Only)

This command include autotemp for better calibrattion

Run:

	PROBE_EDDY_TEMP_CALIBRATE

When prompted, use the paper method to pinch the paper between the nozzle and the bed and click accept. And continue to finish

SAVE_CONFIG

If the printer does not have the enclosure, edit /config/options/probe/eddy_tap.cfg. Search [gcode PROBE_EDDY_TEMP_CALIBRATE]

Change TARGET=70 to TARGET=50

Finish:

Run:

G28

QGL

BED_MESH_CALIBRATE

Save_Config