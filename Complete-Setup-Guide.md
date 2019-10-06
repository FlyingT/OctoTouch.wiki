### What you need:
* Raspberry Pi 3B or 3B+
* 5V Micro USB Power Supply, 3A should be more than enough
* Touchscreen for Raspberry Pi, 3,5" should be the best fit for most printers
* USB (Type A) cable to connect to the USB port of your printer, buy accordingly
* A 3D Printer that is [supported by OctoPrint](https://github.com/foosel/OctoPrint/wiki/Supported-Printers)  
  
   
## 1 - OctoPrint Setup
Based on: [OctoPi - How to Use it](https://github.com/guysoft/OctoPi)

1. Download the newest version of [OctoPi](https://octoprint.org/download/)

2. Download [Etcher](https://www.balena.io/etcher/) and run it. Click on settings in the upper right corner and check if "Validate write on success" is checked. Unzip the OctpPrint image with WinRAR / 7Zip and install the contained .img file to an SD card using Etcher. Do not at any point format the SD from your Operating System, even if prompted to do so - that will break it and you’ll have to start over. Just use Etcher to flash the .img file, that is enough!

3. **Important: Do not use WordPad (Windows) or TextEdit (MacOS X) for this, those editors are known to mangle the file, making configuration fail.** Use [Notepad++](https://notepad-plus-plus.org/download/v7.7.1.html). Configure your WiFi connection by editing octopi-wpa-supplicant.txt on the root of the flashed card when using it like a thumb drive. Make sure to get it right, its case-sensitive even for the WiFi name!

4. Boot the Pi from the SD card

5. Download [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and log into your Pi via SSH (it is located at octopi.local or the IP address assigned by your router), default username is “pi”, default password is “raspberry”.  
Run `sudo raspi-config` 

If you can't connect to your Pi with WiFi, check here: [Troubleshooting](https://github.com/FlyingT/OctoTouch/wiki/Troubleshooting#i-cannot-connect-to-my-pi-via-putty-with-ssh)

Once that is open:
Change the password via “Change User Password”  
Optionally: Change the configured timezone via “Localization Options” > “Timezone”.  
Optionally: Change the hostname via “Network Options” > “Hostname”.  Your OctoPi instance will then no longer be reachable under octopi.local but rather the hostname you chose postfixed with .local, so keep that in mind.
You can navigate in the menus using the arrow keys and Enter. To switch to selecting the buttons at the bottom use Tab.

You do not need to expand the filesystem, current versions of OctoPi do this automatically.

6. Access OctoPrint from your PC through http://octopi.local or http://<your pi's ip address> and do the initial setup.  
This might help you for the printer profile: [Known Printer Profiles for OctoPrint](https://community.octoprint.org/t/known-printer-profiles-for-octoprint/3032)  
If you have an Prusa MK3(s), these are the values Prusa is using themself: [Default Prusa Profile](https://github.com/prusa3d/OctoPi/blob/devel/src/modules/octopi/filesystem/home/pi/.octoprint/printerProfiles/_default.profile)  
  
If you can't connect to OctoPrint through your browser, check here: [Troubleshooting](https://github.com/FlyingT/OctoTouch/wiki/Troubleshooting#i-cannot-connect-to-octoprint-with-my-browser)

***

## 2 - Installing LCD / Touchscreen Drivers
Based on: [How to install the LCD driver of Raspberry Pi](https://github.com/goodtft/LCD-show#how-to-install-the-lcd-driver-of-raspberry-pi)

1. SSH into your Pi using PuTTY again. You can copy they command here wih Ctrl + C and paste them with right-click in the SSH windows to your Pi.

2. Download the repository using `git clone https://github.com/goodtft/LCD-show.git`

3. Change permission using `sudo chmod -R 755 LCD-show` and change to the directory `cd LCD-show/`

**The next command depends on the display you are using with your Pi.**  
Check the different options [here](https://github.com/goodtft/LCD-show#3step3-according-to-your-lcds-type-excute-the-corresponding-driver)!  
If you are using any generic 3,5" touchscreen from eBay, AliExpress, Banggood etc. its _3.5” RPi Display(MPI3501)_

4. Install the corresponding driver, for 3,5" GPIO Touchscreens its `sudo ./LCD35-show`  
  
If you get an _cp: cannot create regular file_ error, see [Troubleshooting](https://github.com/FlyingT/OctoTouch/wiki/Troubleshooting#cp-cannot-create-regular-file-usrsharex11xorgconfd99-fbturboconf)

The Pi should reboot itself, if it doesnt use `sudo reboot`

Depending on the way you want to mount your display, you might have to rotate it.
If you want to use it with you Prusa, the default rotation should be fine.  
First use `cd LCD-show/`and then sudo `./rotate.sh XX`  
' XX ' can be changed to 0, 90, 180 and 270, respectively representing rotation angles of 0 degrees, 90 degrees, 180 degrees, 270 degrees

Done!

***

## 3 - Installing TouchUI (or OctoPrint-TFT)
Based on: [Setup: Boot to Browser](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Boot-to-Browser)  
_If you prefer OctoPrint-TFT over TouchUI, it's no longer maintained.  
Try the new fork [OctoScreen](https://github.com/Z-Bolt/OctoScreen) instead!_  
_This guide is for TouchUI only so far, I might add OctoScreen in the future._  

1. Install the TouchUI Plugin within OctoPrint from the Plugins Manager.  
Click on the Settings Icon in the upper right corner and scroll down to OctoPrint > Plugin Manager > Get More ..  
... from URL: `https://github.com/BillyBlaze/OctoPrint-TouchUI/archive/master.zip`
  
2. Get the TouchUI boot files + install scripts:  
`git clone https://github.com/BillyBlaze/OctoPrint-TouchUI-autostart.git ~/TouchUI-autostart/`  
  
3. Run the install helper:  
`sudo ~/TouchUI-autostart/helpers/install`  
  
If you get this error "Installing dependencies" see [TouchUI Installing Dependencies -failed](https://github.com/FlyingT/OctoTouch/wiki/Troubleshooting#touchui-installing-dependencies--failed)

Everything should work now!

***

## 4 - Printing a case
  
I printed these two for my Ender and Prusa MK3s, should should find a fitting case for your printer on Thingiverse too!  
If you got an great case you think should be added here, open an Issue ;)  
  
![Ender 3 Touchscreen Case & Holder for Raspberry Pi](https://cdn.thingiverse.com/renders/c3/2f/d4/d7/0b/beaa338e0044ea0f907d3f66d73fd953_preview_featured.JPG)  
[Ender 3 Touchscreen Case & Holder for Raspberry Pi](https://www.thingiverse.com/thing:3115793)
  

***

![3.5" Touch Screen Mod for Prusa Mk2/2s/3/3s](https://cdn.thingiverse.com/renders/9c/57/de/94/17/223bcbb9114e515801e0c0891f5679e1_preview_featured.jpg)  
[3.5" Touch Screen Mod for Prusa Mk2/2s/3/3s](https://www.thingiverse.com/thing:3372513) (there is a Guide to use Touch-TFT instead of TouchUI too)  
  
***
![](https://cdn.thingiverse.com/renders/56/ae/64/a0/7a/5badc2eeac40e998022db8454d6106c9_preview_featured.JPG)  
[Anet A8 Electronics Enclosure](https://www.thingiverse.com/thing:2748195)
