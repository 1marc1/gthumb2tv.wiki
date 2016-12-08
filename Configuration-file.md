The following list provides details of the variables found in the configuration file gthumb2tv.cfg. Ensure there are no spaces between the = sign and the value you assign the variable.

* SRCRSYNCDIR

The value of this variable controls the location of the source directory of your photos. Among others, the sychronisation process within gthumb2tv uses this to determine where to copy your photos from.

Example: `SRCRSYNCDIR=~/Pictures`

* DSTRSYNCDIR

The value of this variable controls the location of the target directory of your actual photos. Among others, the sychronisation process within gthumb2tv uses this to determine where to copy your photos to.

Example: `DSTRSYNCDIR=/mnt/usb`
* TARGETDIRS

This variable contains a list of directory names and library names. gthumb2tv Has the ability to synchronise photos to a 
Example: `declare -a TARGETDIRS=("/mnt/usb/Photos" "Library1" "/mnt/usb/Photos_Library1" "Library2" "/mnt/usb/Photos_Library2")`