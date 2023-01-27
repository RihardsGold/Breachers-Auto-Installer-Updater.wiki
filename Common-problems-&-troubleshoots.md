# Black screen

Black screen can be caused by a few reasons. Most likely it is caused by the game not detecting the `.obb` file. 
Open file manager and check if under `Android/obb/com.TriangleFactory.Breachers` there is a file that starts with `main.TriangleFactory.Breachers` and ends with `.obb`.

### If the file is present
1. Restart your headset up to 4 times. 
2. Check if the game boots between restarts. First boot may take up to a minute.

### If the file is not present

1. 
2.
3.

# Can't see the game under `Unknown sources`
### If you did the install with SideQuest
1. Make sure your headset is connected to SideQuest.
2. Open ADB terminal.
3. Type `adb uninstall com.TriangleFactory.Breachers` and press run.
4. Repeat the [install steps](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/wiki/PCVR#installation) once again.
