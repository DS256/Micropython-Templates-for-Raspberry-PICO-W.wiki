# Micropython Templates for Raspberry PICO W
_February 28, 2023_

I am in debt to those who came before me in posting information on the web that helped me overcome issues as I explored the PICO W with PICO Display. I obtained these with the idea of creating a handy display from my weather station in the house.

As part of the road travelled, I discovered that in the Mictopython deployment, there are two separate files used; BOOT.PY and MAIN.PY. BOOT is used for housekeeping chores like connecting Wi-Fi. Remember, the PICO W has limited memory. This approach seems to keep the useable space up. GLOBAL variables are shared between BOOT and MAIN so information can be passed. This is important since an error exit from BOOT does not prevent MAIN from running.

In my search, what I didn't find were any templates to start a new project with. This led me to create this project.

I hope you find it useful.

## COMPONENTS

There are several constructs I've included. Some of are stored as separate PY files since they are shared between BOOT and MAIN.
* PICOW_BOOT_TEMPLATE_WITH_COMMENTS.PY - Template for BOOT.PY. The reference to _COMMENTS is that I plan to strip full line comments to reduce the size. I saw this recommendation but can't remember from where. Each full comment line will be retained with a single '#' so that the line numbers still match.
* PICOW_MAIN_TEMPLATE_WITH_COMMENTS.PY - Template for BOOT.PY.
* PARAMS.PY - This is a revision of a link I found on being able to encrypt the SSID and PASSWORD (link in BOOT template). Handy place to store parameters. Also means if you need to share you code when solving problems, you don't have to worry about showing personal information.
* LOG_FILE.TXT - Log/Error file created by BOOT and appended to by BOOT and MAIN. Handy place to store information in the event of an error. If BOOT detects a certain level of RESTART (1 and 3 only on PICO W) then the current LOG_FILE.TXT is renamed to ERR_LOG_FILE.TXT so details don't get over written.
* SET_RTC() - PICO W has a Real Time Clock but not maintained with a battery. This means at power on, it defaults to it's 'epoch' of '2021-01-01 00:00:00'. Micropython also does not handle Time Zones. This means that if use an NTP call to get the GMT, you have to mangle the time to set up your local time. I found a reference to a site that returns the time in the time zone for a specific city. This is used to set the RTC which Micropython uses. One other note if using Thonny with Micropython is that Thonny seems to set RTC which can be confusing when downloading and running programs from Thonny.
* LOG_TIME(module) - Common routine for prefixing a new entry to LOG_FILE.TXT

### PICOW_BOOT_TEMPLATE_WITH_COMMENTS.PY 

The main flow of this template are:
1. Create new LOG_FILE.TXT based on the parameter in PARAMS.PY
2. Disconnect the WiFi if connected to ensure all code is run
3. Connect the WiFi. While this in process, the LED on the PICO W will flash. Once a connection is made, the LED is left on. I found the first time I connected to my home WiFi, this took many attempts. Not sure the reason but others have reported the same experience. One tip was to set the 'COUNTRY' in PICO W to (theoretically) limit the country specific processing.
4. Set RTC with the new local time
5. Set the GLOBAL variable BOOT_OK for MAIN.PY to read.

### PICOW_MAIN_TEMPLATE_WITH_COMMENTS.PY

This template assumes a PICO DISPLAY is attached. Calls to the display are mostly isolated in functions.

The main flow of this template are:
1. Open, append mode, the LOG_FILE.TXT based on the parameter in PARAMS.PY
2. Initialize and clear the PICO DISPLAY. This initial configuration is to support a 6x23 text line display. Changes can be made to other modes.
3. Start main loop
* Check of WiFi is connected. If not, perform a machine.soft_reset() to re-run BOOT.PY
* Check to see if we need to refresh the Real Time Clock and if so, call set_rtc()
* <<< MAINLINE CODE FOR PROJECT >>>
* Perform Micropython garbage collection to maximize RAM

## NOTES ON DEVELOPING FOR THE PICO W WITH MICROPYTHON

Some notes when working with this environment

* I have been advised that the team maintaining Micropython is small. They also port to many platforms with the PICO being just one. I've found in consistencies between the Micropython documentation and the actual behavior on the PICO W. One useful tip I found is to use 'help' to find out what is really implemented. For example, to find out what is exposed for RTC use >>> help(machine.RTC) this will list both the functions as well as variables to test. 
* I ran into a problem where I didn't think MAIN was running after BOOT. I think part of the issue is using Thonny and not completely understanding it's relation to the PICO W. When you apply POWER or perform a MACHINE.RESET both BOOT and MAIN will run. If you perform a MACHINE.SOFT_RESET BOOT will run but not MAIN. Also the MACHINE.RESET_CAUSE for POWER is '1'; for RESET and SOFT_RESET the value is '3'. These can be seen in HELP(MACHINE)
* When using an IDE, like Thonny, beware some of the features such as shared GLOBAL variables may not be shared by manual running.
