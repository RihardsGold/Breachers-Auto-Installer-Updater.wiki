# Black screen

Black screen can be caused by a few reasons. Most likely it is caused by the game not detecting the `.obb` file. 
Open file manager and check if under `Android/obb/com.TriangleFactory.Breachers` there is a file that starts with `main.TriangleFactory.Breachers` and ends with `.obb`.

### If the file is present
1. Restart your headset up to 4 times. 
2. Check if the game boots between restarts. First boot may take up to a minute.

### If the file is not present

1. Go to `Android/obb/` and create a folder named `com.TriangleFactory.Breachers`
2. Paste the largest file `(main.TriangleFactory.Breachers....obb)`
3. Restart your headset and try to launch the game again.

# Can't see the game under `Unknown sources`
This can be caused by 2 things. Something went haywire or you have multiple accounts on your headset.
If you have multiple accounts on your headset, check if the game is there. If there is not then `↓`

### If you did the install with SideQuest
1. Make sure your headset is connected to SideQuest.
2. Open ADB terminal.
3. Type `adb uninstall com.TriangleFactory.Breachers` and press run.
4. Repeat the [install steps](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/wiki/PCVR#installation) once again.  
![image](https://user-images.githubusercontent.com/96265862/215075277-78fe11e9-7c89-4447-a293-d7e9f086ee6d.png)


# Obb transfer -  Task failed “need 1 more byte”
1. Connect your headset to the PC using a `type-c to type-a` or `type-c to type-c` cable aka charger cable.
2. Open SideQuest and press on the wifi logo. Make sure your headset and pc is on the same network.
3. Switch your headset to wifi debugging and try again.  
![image](https://user-images.githubusercontent.com/96265862/215076023-199b165a-fa2e-4842-a869-dbad22888686.png)  
# Breachers PCVR Framerate is in single digits.
The only cause I've seen so far is Partitioning GPU for GPU-P.
(In my knowledge) the only fix right now is to re-install windows or GPU drivers (Unconfirmed).

# Fix Breachers stuttering with SteamVR.
1. Open SteamVR developer settings.
2. Enable Direct Display Mode.
3. Restart SteamVR.
4. Enjoy the game.  
  
![image (3)](https://user-images.githubusercontent.com/96265862/215352711-b4aa8cc3-eb8a-45d3-850f-d96a3d4beef2.png)  


![image](https://user-images.githubusercontent.com/96265862/215352507-b62baec8-9525-4457-9012-e23fce31f1ac.png)  


# Using with Virtual Desktop
1. Add `Breachers.exe` to Steam library.
2. Open Shortcut settings on the game you just added in Steam and enable `Include in VR Library`
3. Open `Start_SteamVR.bat` file properties and copy the path in Security tab.
4. Change Target to the path you just copied.
5. Enjoy the game.  
![image](https://user-images.githubusercontent.com/96265862/215286921-9780e666-335b-44e3-aac3-d4af96645358.png)  
![image](https://user-images.githubusercontent.com/96265862/215286866-708f3fc4-1a49-4a9e-90dd-05a16684db92.png)  

# SteamVR Bindings
## [HERE](https://github.com/TriangleFactory/Breachers/wiki/SteamVR-Bindings)