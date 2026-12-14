 # **Installation instructions**
 ## **PlayStation 2** (PCSX2)
 1. Put the downloaded pnach file(s) into PCSX2/cheats/ folder (by default in Documents/PCSX2/, or next to PCSX2 if portable)
 2. Boot your game
 3. Settings -> Game Properties -> Cheats -> tick Enable Cheats
 4. Tink on any cheats you'd like to use
 5. Click Reload Cheats

 ## **PlayStation 3** (RPCS3)
 1. Merge your game patches together
 2. Name the file imported_patch.yml
 3. Place the file into RPCS3/patches/
 4. Open RPCS3, and go to Manage -> Game Patches
 5. Find your game and tick on any patch you'd like to use
 6. Click Save

 ## **PlayStation Portable** (PPSSPP)
 1. Copy the file(s) into PPSSPP/memstick/PSP/Cheats/
 2. Boot your game and pause it or right click the game
 3. Click Cheats
 4. Tick anything you'd like to use

 ## **PlayStation Vita/TV** (hardware and Vita3K)
 ### **VitaCheat database files (*.PSV)**
 #### **PS Vita/TV**
 1. Install and setup VitaCheat (https://github.com/r0ah/vitacheat/wiki/Quick-Start)
 2. Place the files into ux0:vitacheat/db/
 3. Enable it on the overlay (or edit _V0 to _V1)

 #### **Vita3K**
 1. Place the files into Vita3K/cheats/
 2. Enable it in Manage -> Cheats (or edit _V0 to _V1)

 ### **Multiplayer tai plugin (\*.skprx, \*.suprx, config.txt)**
 If you're on a handheld Vita, install and setup MiniVitaTV (https://github.com/TheOfficialFloW/MiniVitaTV) and pair your controllers.

 #### **PS Vita/TV**
 1. Add the following line below *KERNEL in config.txt in ux0:tai/ (create it if it doesn't exist) (_*This step is required for controller 2 to work._)
 ```
 ux0:tai/toir_hr_ctrl.skprx
 ```
 2. Add the following line below your game serial in config.txt in ux0:tai/ (if it's not in the config, add it)
 ```
 ux0:tai/toir_hr_coop.suprx
 ```

 3. Reboot the system.

 Once in-game, player 2-4 can either change their control mode from the field arte menu, or in battle with select.

 #### Vita3K
 1. Place the files into ux0:tai/ (by default, ux0 is in %APPDATA%\Vita3K\Vita3K\ and tai folder does not exist, create it inside ux0)
 2. Open Vita3K and go to Settings -> System.
 3. Enable PlayStation TV Mode (PSTV)
 4. Click Save.
 5. Add the following line below your game serial in config.txt in ux0:tai/ (create config.txt if it doesn't exist and if it's not in the config, add it)
 ```
 ux0:tai/toir_hr_coop.suprx
 ```
 
 Once in-game, player 2-4 can either change their control mode from the field arte menu, or in battle with select.

 #### **Troubleshooting**
 If all controllers control slot 1, MiniVitaTV hasn't been setup properly or PS TV mode hasn't been enabled.
   
 If the button hint doesn't appear in the arte menu, the patch isn't loaded. Check if you put the patch in the correct place, and if you setup your config.txt properly.

 ### Nintendo DS (melonDS)
 1. Place the file next to the game (make sure it has the same name as the ROM itself)
 2. Boot the game
 3. Click System -> Setup cheat codes
 4. Tick any cheat you would like to use
 5. Restart the game

 ### Game Boy Advance (mGBA)
 1. Place the file next to the game (make sure it has the same name as the ROM itself)
 2. Boot the game
 3. Click Tools -> Cheats
 4. Tick any cheat you would like to use
 5. Restart the game