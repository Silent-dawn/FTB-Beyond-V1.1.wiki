# Installing The Modpack

###  Legal Copies

* Download the Twitch App/Launcher - [Twitch Link](https://app.twitch.tv/download)
* Install and Launch/Login
* Click Mods and enable Minecraft
* Download FTB Beyond
* Download my latest version from releases here at Github - [My Releases](https://github.com/Silent-dawn/FTB-Beyond-V1.1/releases)
* Go to `C:/Users/YourUserName/Documents/Curse/Instances/FTB Beyond`
* Delete the "mods" and "config" folders
* Go back to the release you downloaded, and drop the "mods" and "config" folders from the downloaded pack into the directory you just deleted the other folders
* Launch FTB Beyond from Twitch

### Illegal Copies

* Download the Twitch App/Launcher - [Twitch Link](https://app.twitch.tv/download)
* Install and Launch/Login
* Click Mods and enable Minecraft
* Download FTB Beyond
* Download my latest version from releases here at Github - [My Releases](https://github.com/Silent-dawn/FTB-Beyond-V1.1/releases)
* Go to `C:/Users/YourUserName/Documents/Curse/Instances/FTB Beyond`
* Delete the "mods" and "config" folders
* Go back to the release you downloaded, and drop the "mods" and "config" folders from the downloaded pack into the directory you just deleted the other folders
* Now download the ShiginimaSE Launcher - [Launcher](http://teamshiginima.com/)
* Then copy the windows.exe (`ShiginimaSE_v3100\Windows\Shiginima Launcher SE %version%.exe`) to `C:/Users/YourUserName/Documents/Curse/Install`
* Rename the existing `minecraft.exe` to `minecraft_official.exe`
* Rename your recently copied `Shiginima Launcher SE %version%.exe` to `minecraft.exe`
* Go download and install Forge 12.18.3.2422 - [Forge 1.10.2 List](http://files.minecraftforge.net/maven/net/minecraftforge/forge/index_1.10.2.html)
* Start the modpack from Twitch and wait for the launcher to appear
* Assign your Nick/Username, and save it, then click edit profile
* Change Game Directory to `C:/Users/YourUserName/Documents/Curse/Instances/FTB Beyond`
* Change Use Version to the Forge you just installed.
* Save changes and start pack

### JVM Flags

If you have more than 6 threads, you can use these JVM flags to decrease RAM requirements to 3.5~ish GB instead of 4-6GB

`-d64 -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:+CMSIncrementalPacing -XX:ParallelGCThreads=4 -XX:+AggressiveOpts`