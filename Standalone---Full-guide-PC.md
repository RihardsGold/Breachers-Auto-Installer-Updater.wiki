# !!!Only for Quest 2/Pro!!!
Any other headset will need to use [PCVR](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/wiki/PCVR) to play the game.
# Most common installation method
Requirements:  
1. Developer mode 
2. ADB drivers
3. SideQuest
4. Any type of PC ([Chromebooks follow the android tutorial](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/wiki/Installing-from-Android))
5. Breachers game files
6. USB `type c to type c` or `type a to type c cable`
<img src="https://user-images.githubusercontent.com/96265862/214909847-a1477340-9d21-426f-9a26-7baf571e1d0f.png" width="250" height="250">  
or  
<img src="https://user-images.githubusercontent.com/96265862/214909973-f36aa498-7754-4b94-bff4-f443b27b672f.png" width="250" height="250">  

## Enabling Developer mode
### 1. Go to [Oculus Developer Portal](https://developer.oculus.com/manage/organizations/create/)
### 2. Create an organization. (Can be any name)
![image](https://user-images.githubusercontent.com/96265862/214916788-af55ec6b-abb5-41d8-b897-e28c29816202.png)
Don't forget to check the `I understand` box and press `Submit`.
![image](https://user-images.githubusercontent.com/96265862/214917487-0b83a7c9-4311-4ea4-ad6a-9755abf2b656.png)
### 3. Make sure your headset is on and open `Meta Quest` app on your phone.
1. Turn on `Bluetooth` on your phone and connect to your headset.
2. Open `Headset settings`.
3. `Developer mode`.
4. Enable Developer mode.  
![image](https://user-images.githubusercontent.com/96265862/214920012-e6d4d4b8-71dc-4607-9ffc-f3476d4430df.png)  
![image](https://user-images.githubusercontent.com/96265862/214920393-2f52160e-dd49-485b-acba-f71a4bfe5c35.png)  
![image](https://user-images.githubusercontent.com/96265862/214920465-c40b779a-5f8d-4448-9cf7-43a95be747e2.png)  
![image](https://user-images.githubusercontent.com/96265862/214920567-c5e3a4de-1722-47e6-a15f-eb60e3f8995a.png)  
5. It may take a few minutes for Developer mode to enable on your headset.
## Installing ADB drivers. (You may skip this part if you have Oculus Rift Software installed on your pc)
1. Download [Oculus ADB Drivers](https://developer.oculus.com/downloads/package/oculus-adb-drivers/)
2. Extract the zip files.
3. Right click on `android_winusb` file and install.  
![image](https://user-images.githubusercontent.com/96265862/214922135-4f5d0eb4-907a-4e6b-96f4-6ac62fe4e09b.png)  
`Right click` on the file on Windows 10 or `Shift + Right Click` on Windows 11  
![image](https://user-images.githubusercontent.com/96265862/214922431-501b3773-1541-4f45-958f-aa75cc446a55.png)

## Installing SideQuest
1. Download [SideQuest](https://sidequestvr.com/setup-howto)  
2. Run and Install the `SideQuest-Setup-X.X.X-x64-win.exe` file.  
![image](https://user-images.githubusercontent.com/96265862/214923260-259462ec-8cd2-488b-b5fd-79271bd481dc.png)  
`DOWNLOAD THE ADVANCED INSTALLER`  
![image](https://user-images.githubusercontent.com/96265862/214923440-31f3b4e9-3f8c-4763-9589-b81288fe9357.png)  

## Downloading Breachers Files
1. Go to [Breachers releases](https://github.com/TriangleFactory/Breachers/releases)
2. Download `Breachers_Quest2_AlphaX.X.X.zip`
3. Unzip the game files.  
![image](https://user-images.githubusercontent.com/96265862/214943698-d071066b-75f9-49a4-8b35-47158d26a1ac.png)  
![image](https://user-images.githubusercontent.com/96265862/214944408-928138c4-0385-4bb7-9a71-89dc9677641f.png)


## Installing Breachers

1. Open SideQuest
2. Connect your headset with USB `type c to type c` or `type a to type c cable`.
3. Put on your headset and Allow USB debugging.  \
4. Install Breachers just as it is shown in the gif below. 
* If you run into the problem `need 1 more byte` go to [here](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/wiki/Common-problems-&-troubleshoots#obb-transfer----task-failed-need-1-more-byte)  
![image](https://user-images.githubusercontent.com/96265862/214941581-cd9e87d1-cf1a-4a37-8302-1adec0e030dd.png)  
Make sure the indicator is green and recognizes your headset.
<img src="https://user-images.githubusercontent.com/96265862/214941537-08d6474b-4613-4482-9314-261747e1d93e.png" width="700" height="500">  
<img src="https://user-images.githubusercontent.com/96265862/214944517-1e84a89b-3d8c-4927-9f63-5b3518133b7c.gif" width="700" height="450")

## Done!

### Problems a few users encounter
1. Black screen & Crash on startup.
Make sure you are using Quest 2/ Pro. Restart your headset up to 4 times. If that still doesn't work. Go to [Common Problems and troubleshoots](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/wiki/Common-problems-&-troubleshoots)


# My method (Python & batch script that I wrote)
## Requirements
1. Python (Download from [MS store](https://apps.microsoft.com/store/detail/python-311/9NRWMJP3717K) or [internet](https://www.python.org/downloads/))
2. Windows 10/11 PC
3. [Script](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/archive/refs/heads/main.zip)
4. Developer account. [Setting up the developer account](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater/wiki/Standalone---Full-guide-PC/_edit#enabling-developer-mode)  
Script can be seen [here](https://github.com/RihardsGold/Breachers-Auto-Installer-Updater), if you are skeptical of it and want to read the code yourself.

Run `Install.bat` and follow the instructions that are given by the code..

If after the script is done, you still get black screen - restart your headset one more time.
