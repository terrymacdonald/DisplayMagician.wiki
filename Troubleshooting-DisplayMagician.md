## Arrgh! DisplayMagician doesn't wait for my game to load!

This error is generally due to the way the game loads. DisplayMagician attempts to figure out what game processes have been loaded, but some games are pretty darn sneaky in how they load up. DisplayMagician's process monitoring sometimes gets confused, and monitors the incorrect process. An example of that is Assetto Corsa Competitionz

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


