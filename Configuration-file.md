The following list provides details of the variables found in the configuration file gthumb2tv.cfg. Ensure there are no spaces between the = sign and the value you assign the variable.

* SRCRSYNCDIR

The value of this variable controls the location of the source directory of your photos.

Example: `SRCRSYNCDIR=~/Pictures`
* TARGETDIRS

This variable contains a list of directory names 
Example: `declare -a TARGETDIRS=("/mnt/usb/Photos" \
                       "Library1" \
                       "/mnt/usb/Photos_Library1" \
                       "Library2" \
                       "/mnt/usb/Photos_Library2")`