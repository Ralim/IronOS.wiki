Downloads for the hex files to flash are available on the [releases page.](https://github.com/Ralim/ts100/releases)
If you run into issues with flashing the firmware this is usually down to issues in the DFU bootloader that comes with the iron. **As this is closed source, there is nothing I can do to try and fix these issues.**

# Windows

Upgrading on Windows works following the published Miniware guide.
Please note that you need to use the windows explorer for file copying. Using Terracopy, or other explorer replacements will make it fail.

1. Hold the button closest to the tip, and plug in the USB to the computer.
2. The unit will appear as a USB drive.
3. Drag the .hex file onto the USB drive.
4. The unit will disconnect and reconnect.
5. The filename will have changed to end in .RDY or .ERR
6. If it ends with .RDY you're done! Otherwise, something went wrong
7. Disconnect the USB and power up the iron. You're good to go.

# Mac

sgr1ff1n (Shane) commented in [issue 11](https://github.com/Ralim/ts100/issues/11) that upgrading worked on their Mac as per normal:

> I just wanted to say that I was able to update the firmware on my ts100 from the stock version to 1.08 found in this repository using my Mac. I simply followed the same steps however through Finder. I have a MacBook Pro (13-inch, Mid 2012) running Sierra 10.12.4 (16E195).
# Linux

Balrog-kun contributed a note in [issue 11](https://github.com/Ralim/ts100/issues/11) to note that the following method allowed them to upgrade the firmware under Linux.

> Also, I've just updated to 1.08 from Linux but it wasn't automatic. Just copying the file to the automounted volume would cause the file to be renamed TS100.NOT and TS100.ERR if I tried it from the command line.

> So I disabled automounting with `$ gsettings set org.gnome.desktop.media-handling automount false` (or as indicated by googling "disable gnome automount"), unplugged and replugged, then mounted the volume as _msdos_ instead of _vfat _type using, in my case, ` mkdir tmp; mount -t msdos /dev/sdc tmp` (as root) and `cp /home/user/Downloads/ts100.hex tmp/TS100.HEX; sync`. I'm not sure which part is the key to making it work really, possibly the msdos FS type. Automounting can be re-enabled once you see 1.08 on the TS-100 display.

Note: The destination file name must be all caps.

## However
User doegox has commented on Issue #11 that they could not get the unit's DFU updated to work under Linux. So that this point it is unknown if there is a reliable method that works under Linux.