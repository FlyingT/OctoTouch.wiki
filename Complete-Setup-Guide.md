## OctoPrint Setup
Compiled from: https://github.com/guysoft/OctoPi

1. Download the newest version of [OctoPi](https://octoprint.org/download/)

2. Download [Etcher](https://www.balena.io/etcher/) and run it. Click on settings in the upper right corner and check if "Validate write on success" is checked. Unzip the OctpPrint image with WinRAR / 7Zip and install the contained .img file to an SD card using Etcher. Do not at any point format the SD from your Operating System, even if prompted to do so - that will break it and you’ll have to start over. Just use Etcher to flash the .img file, that is enough!

3. **Important: Do not use WordPad (Windows) or TextEdit (MacOS X) for this, those editors are known to mangle the file, making configuration fail.** Use [Notepad++](https://notepad-plus-plus.org/download/v7.7.1.html). Configure your WiFi connection by editing octopi-wpa-supplicant.txt on the root of the flashed card when using it like a thumb drive. Make sure to get it right, its case-sensitive even for the WiFi name!

4. Boot the Pi from the SD card

5. Download [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and log into your Pi via SSH (it is located at octopi.local or the IP address assigned by your router), default username is “pi”, default password is “raspberry”.  Run sudo `raspi-config` 

If you can't connect to your Pi with WiFi, check here: [Troubleshooting](https://github.com/FlyingT/OctoTouch/wiki/Troubleshooting)

Once that is open:
Change the password via “Change User Password”  
Optionally: Change the configured timezone via “Localization Options” > “Timezone”.  
Optionally: Change the hostname via “Network Options” > “Hostname”.  Your OctoPi instance will then no longer be reachable under octopi.local but rather the hostname you chose postfixed with .local, so keep that in mind.
You can navigate in the menus using the arrow keys and Enter. To switch to selecting the buttons at the bottom use Tab.

You do not need to expand the filesystem, current versions of OctoPi do this automatically.

6. Access OctoPrint from your PC through http://octopi.local or http://<your pi's ip address>  
Just check if its online, we will configure it later!

***

## Installing LCD / Touchscreen Drivers
Compiled from: https://github.com/goodtft/LCD-show

1. SSH into your Pi using PuTTY again. You can copy they command here wih Ctrl + C and paste them with right-click in the SSH windows to your Pi.

2. Download the repository using `git clone https://github.com/goodtft/LCD-show.git`

3