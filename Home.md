# Micropython Templates for Raspberry PICO W
I am in debt to those who came before me in posting information on the web that helped me overcome issues as I explored the PICO W with PICO Display. I obtained these with the idea of creating a handy display from my weather station in the house.

As part of the road travelled, I discovered that in the Mictopython deployment, there are two separate files used; BOOT.PY and MAIN.PY. BOOT is used for housekeeping chores like connecting Wi-Fi. Remember, the PICO W has limited memory. This approach seems to keep the useable space up. GLOBAL variables are shared between BOOT and MAIN so information can be passed. This is important since an error exit from BOOT does not prevent MAIN from running.

In my search, what I didn't find were any templates to start a new project with. This led me to create this project.

I hope you find it useful.

## MAJOR COMPONENTS

There are several constructs I've included. Some of are stored as separate PY files since they are shared between BOOT and MAIN.
* PARAMS.PY - This is a revision of a link I found on being able to encrypt the SSID and PASSWORD (link in BOOT template). Handy place to store parameters. Also means if you need to share you code when solving problems, you don't have to worry about showing personal information.

