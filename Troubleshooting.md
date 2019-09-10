*pew pew*

# I cannot connect to my Pi via PuTTY with SSH

***

# I cannot connect to OctoPrint with my browser

***

# TouchUI Installing Dependencies -failed
If you get this error  
_Installing dependencies (xinit xinput xserver-xorg xserver-xorg-video-fbdev x11-xserver-utils matchbox unclutter chromium-browser): - failed_  
then execute the following commands one by one:  
1. `sudo apt-get update`  
2. `sudo apt-get install --no-install-recommends xinit xinput xserver-xorg xserver-xorg-video-fbdev x11-xserver-utils matchbox unclutter chromium-browser`  

If it follows with this error: _Unmet dependencies. Try 'apt --fix-broken install' with no packages (or specify a solution)._  
3. `sudo apt --fix-broken install`  
4. `sudo apt-get install --no-install-recommends xinit xinput xserver-xorg xserver-xorg-video-fbdev x11-xserver-utils matchbox unclutter chromium-browser`  

This should complete without an error now!

***