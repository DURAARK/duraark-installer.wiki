## Setup DURAARK System on Windows

The **duraark-installer** - as the name says - installs the [DURAARK System](http://github.com/duraark/duraark-system) on Windows. 

### Follow those steps to get DURAARK up and running

1. Install [Docker Toolbox](https://www.docker.com/toolbox) as a prerequisite

2. Download the latest version of the installer [here](https://github.com/DURAARK/duraark-installer/releases) (it is a ZIP file)

3. Extract the ZIP file and run the **duraark-install** executable. Wait until the installer finishes, which may take several minutes to download the system, depending on the internet connection. Don't get confused by weird console windows, everything will be fine.

4. Open **Kitematic** (which should be available on your Desktop after installing [Docker Toolbox](https://www.docker.com/toolbox) in step 1)

5. You should see something similar to this screenshot:

![DURAARK System started](https://github.com/DURAARK/duraark-installer/blob/master/windows-installer/images/duraark-installer-started.jpg)

Klick on the **duraarkinstaller_web_1** item (see marker '1') and wait until you see the the DURAARK system in the preview windows. It can take a few minutes until the preview window is loaded, as DURAARK is starting in the background, which may take some minutes.

After that click on the cog symbol (see marker '2'). This opens a window where you click on the URL (marked in the screenshot below). As web browser we strongly suggest Chrome or Thunderbird (opening the URL with Microsoft Edge on Windows 10 is not working for some reason).

![DURAARK System started](https://github.com/DURAARK/duraark-installer/blob/master/windows-installer/images/duraark-installer-url.jpg)

The DURAARK System opens up in your browser:

![DURAARK System started](https://github.com/DURAARK/duraark-installer/blob/master/windows-installer/images/duraark-workbench.jpg)

## Update the DURAARK System

To update the system simply execute the **duraark-update** executable which comes with the installer. After the update is finished use the **duraark-start** executable to restart the system.
