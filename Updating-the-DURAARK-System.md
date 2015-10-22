1. Download the newest **duraark-installer** from https://github.com/DURAARK/duraark-installer/releases and unzip it. That results in a folder **duraark-installer-windows-vX.Y.Z** (where X.Y.Z is the version number of the newest installer).

2. Start **Kitematic** to ensure that it is working properly.

3. To update the system first stop the current system in running **duraark-installer-windows-vX.Y.Z/duraark-stop.exe**.

4. Kitematic should look like in the following screenshot:

![System stopped screenshot](https://github.com/DURAARK/duraark-installer/blob/master/windows-installer/images/duraark-installer-stopped.png)

It is important that the list on the left (marked red) is empty. If there are entries left remove them manually via the **X** symbol that appears when moving the mouse over the entry.

4. Now execute **duraark-installer-windows-vX.Y.Z/duraark-install.exe**. This will update the system to the newest version. After the process is finished use the **duraark-installer-windows-vX.Y.Z/duraark-start.exe** executable to start the system.

5. Your Kitematic should now look like this:

![System started screenshot](https://github.com/DURAARK/duraark-installer/blob/master/windows-installer/images/duraark-installer-started.jpg)