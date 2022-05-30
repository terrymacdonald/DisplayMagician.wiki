## I can't set up DisplayMagician

If you've just installed DisplayMagician and you're not sure how to use it, have a look at the [Initial DisplayMagician Setup](Initial-DisplayMagician-Setup) page. It will guide you through setting up DisplayMagician properly.

## DisplayMagician won't work on Windows 11

Windows 11 has made some small changes to the display configuration returned from the Windows Display API, but those changes are enough to stop DisplayMagician from working. 

Unfortunately, if you have a Display Profile that you created in Windows 10, it will NOT work with Windows 11. **You will need to delete any Windows 10 Display Profiles, and you will need to recreate them on Windows 11**. These new Windows 11 Display Profiles will work.

If you have any Game Shortcuts that used the Windows 10 Display Profiles then you will need to edit each of them, and select one of the new Windows 11 Display Profiles as the one used by that Game Shortcut.


## Arrgh! DisplayMagician doesn't wait for my game to load!

This error is generally due to the way the game loads. DisplayMagician attempts to figure out what game processes have been loaded, but some games are pretty darn sneaky in how they load up. DisplayMagician's process monitoring sometimes gets confused, and monitors the incorrect process. An example of that is Assetto Corsa Competitione. 

But have no fear! You can **easily ** override the automatic detection by manually choosing the exe to monitor. 

* Run your game yourself from your game launcher (e.g. Steam) and wait for it to start
* Press Ctrl + Shift + Esc to start Task Manager
* Change to the 'Details' tab
* Look through Task Manager for any Process names with the same name as the game (e.g. AC2-Win64-Shipping.exe, acc.exe)
* Look at the memory usage column, and figure out which process is using the most amount of memory...that's probably the game! (AC2-Win64-Shipping.exe in my example at 3GB memory usage versus acc.exe at 3MB)
* Take note of the process name of the game executable you want to monitor and try and shutdown the game.
* Next, find the game executable on your computer (e.g. AC2-Win64-Shipping.exe) so that you know where it is
* Once you have found the game executable, edit your game shortcut in DisplayMagician.
* Click on the 'Choose Game to start' tab
* Check the 'Monitor different executable' checkbox
* Click on the 'Choose' button, and select the game executable you found earlier (e.g. AC2-Win64-Shipping.exe)
* Save your Game Shortcut, and (hopefully) now DisplayMagician will monitor your game correctly!

Note: If DisplayMagician doesn't work with that game executable, try a different one. One of them will work, you just need to find the best one!


## DisplayMagician doesn't apply my NVIDIA 3D Settings properly

The NVIDIA Control Panel doesn't update the 3D Settings window when DisplayMagician makes changes. This means that if your Display Profile makes changes to the NVIDIA 3D Settings, then those updated values won't be shown in the NVIDIA 3D Control Panel until you exit and restart the NVIDIA 3D Control Panel. Once you have restarted the NVIDIA 3D Control Panel and go back to the 3D Settings window you should see the correct values.

This isn't really an NVIDIA bug, but more that the NVIDIA Control Panel believes it should be the only thing changing the NVIDIA 3D settings (which is a fair enough assumption to have!). So just remember that sometimes you may need to restart the NVIDIA Control Panel to be able to see what NVIDIA values are really set.
