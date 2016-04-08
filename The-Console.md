We have a [Raspberry Pi][raspberry-pi] with [RetroPie][retropie] on it, i.e. a small computer with some console emulators. We currently have some games (and demos!) for [NES][nes] and [SNES][snes] on it.

# Powering On

1. Make sure that the HDMI cable and the controller(s) are connected.
2. If the micro USB cable power is already plugged in, unplug it.
3. Plug in the micro USB cable.
4. Wait until [EmulationStation][emulationstation] starts. (Be patient!)

Sometimes just a red LED on the board turns on and the console doesn't boot. In that case, it usually helps to unplug the power cable, wait for >10 seconds and plug it in again (and repeat if necessary).

# Using the Interface

Navigating and starting games should be self-explanatory as there are some hints on the screen.

Please don't mess around with the RetroPie configuration, just play some games or enjoy some demos...

# Exiting a Game

`Select` + `Start` should do the job.

# Powering Off

Use the menu of EmulatorStation and chose `Quit` -> `Shut Down System`.

It doesn't really matter if you unplug the power cable afterwards, but if you want to do so, please do it after the screen is off and only one red LED on the board remains on.

# Troubleshooting

If the console becomes unresponsive at some point, please be gentle to it:

1. If you are in a game, press `Select` + `Start`.
2. Wait for a few minutes.
3. If the problem persists, unplug the power cable.
4. If you power off the console by unplugging the power cable, plug it in again and shut down the console properly after it boots up. (This will give the console the chance to do a file system check during the boot.)

# Emulator and ROM Management

RetroPie actually supports a lot more emulators than just NES and SNES. However, before using a new emulator one has to make sure that our old Raspberry Pi has enough performance to run it decently and we have a suitable controller for that emulator. Feel free to dig the [list of emulators RetroPie supports][emulator-list] and find some new ones which fit to our setting...

The ROMs are located in `/home/pi/RetroPie/roms`, sorted by emulators. You can manage them by accessing the SD card directly or use a convenient RetroPie feature to add new ROMs from a USB stick (as [described][how-to-usb] in the RetroPie documentation):

1. Make sure that the stick is formatted to FAT32 or NTFS.
2. Create a directory called `retropie` on the stick.
3. Plug it into the console and wait for the blinking (on the board and/or on the stick) to finish.
4. Pull the USB out and plug it into a computer.
5. Add the ROMs to their respective directories (in `retropie/roms`).
6. Plug it back into the console.
7. Wait for te blinking to finish.
8. Refresh EmulationStation by choosing `Quit` -> `Restart EmulationStation` from the menu.

The [RetroPie documentation][retropie-docs] has also other useful information about the system.

# Backups

Can be found [in our shared Dropbox folder][dropbox-backups].

**TODO**: Find a better solution for this.

# Caution

Please be careful about the power cable and try not to unplug it while something is running on the console. The SD card is very sensitive and the file system is likely to be corrupt after a sudden power outage.


[raspberry-pi]: https://www.raspberrypi.org/help/what-is-a-raspberry-pi/
[retropie]: https://retropie.org.uk/
[nes]: https://en.wikipedia.org/wiki/Nintendo_Entertainment_System
[snes]: https://en.wikipedia.org/wiki/Super_Nintendo_Entertainment_System
[emulationstation]: http://www.emulationstation.org/
[emulator-list]: https://github.com/retropie/retropie-setup/wiki/Supported-Systems
[how-to-usb]: https://github.com/retropie/retropie-setup/wiki/First-Installation#usb
[retropie-docs]: https://github.com/RetroPie/RetroPie-Setup/wiki
[dropbox-backups]: https://www.dropbox.com/sh/w0mxqwp85k6kwi1/AAD8jIsGYNXEOKyVOB-_jMnga?dl=0
