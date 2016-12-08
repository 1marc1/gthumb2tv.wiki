# Configuration file
The following list provides details of the variables found in the configuration file gthumb2tv.cfg. Ensure there are no spaces between the = sign and the value you assign the variable. This page is split into two sections: the first deals with general settings, whereas the second section specifically deals with settings related to the "Latest Catalogs" album.

## General settings
* SRCRSYNCDIR

The value of this variable controls the location of the source directory of your photos. Among others, the sychronisation process within gthumb2tv uses this to determine where to copy your photos from.

Example: `SRCRSYNCDIR=~/Pictures`

* DSTRSYNCDIR

The value of this variable controls the location of the target directory of your actual photos. Among others, the sychronisation process within gthumb2tv uses this to determine where to copy your photos to.

Ensure that nothing else is in this directory, other than your photos. Due to the way the synchronisation process works inside gthumb2tv, all data will be overwritten in the directory you specify for `DSTRSYNCDIR`.

Example: `DSTRSYNCDIR=/mnt/usb/photos`
* TARGETDIRS

This variable contains a list of directory names and library names. Based on the library selection the user makes at the start of the program, gthumb2tv determines the value of the variable `TARGETDIR` on the basis of the list `TARGETDIRS`. The `TARGETDIR` variable is used to determine where in the destination to create and store the photo albums. Each photo album in the destination contains symbolic links (symlinks) to the actual photo. The actual photos are stored on the destination in the directory specified by the `DSTRSYNCDIR` variable.

The first item in the list of TARGETDIRS refers to the directory to be used when the user specifies the <default> library. The second and third item specify the name of a library and a directory at the destination, respectively. The fourth and fifth items are again a pair of gThumb library name and destination directory.

Example: `declare -a TARGETDIRS=("/mnt/usb/Photos" "Library1" "/mnt/usb/Photos_Library1" "Library2" "/mnt/usb/Photos_Library2")`
* DEFCATDIR

Specifies the directory that holds your gThumb catalogs. The value should point to the location of your default library. The example value presented below should work for most users.

Example: `DEFCATDIR=~/.local/share/gthumb/catalogs`
* DSTCATDIRS

Similar to the `TARGETDIRS` variable, `DSTCATDIRS` contains a list of values that are used by gthumb2tv to determine the value of `DSTCATDIR`, on the basis of which library was selected by the user. The `DSTCATDIR` variable. The `DSTCATDIR` variable holds the directory name of where the gThumb catalog files reside at the destination.

The very first item in the list is used for when the user selects the default gThumb library. Subsequent pairs of items specify a library name (as it is known to gThumb) and a directory name at the destination that will be used to store the gThumb catalog files for that library.

Example: `declare -a DSTCATDIRS=("/mnt/usb/Photo_Catalogs" "Library1" "/mnt/usb/Photo_Catalogs_Library1" "Library2" "/mnt/usb/Photo_Catalogs_Library2")`
* LOGFILE

Specifies the location of where to place the log file that is created while running gthumb2tv.

Example: `LOGFILE=/tmp/gthumb2tv.log`
* SKIPYEARLIBS - available since version 0.2.1

When you import photos via gThumb from your camera, it will create a library structure for the years and dates when you imported your photos. Not everyone uses this library structure to manage their photos, therefore you can use this variable to tell gthumb2tv not to display these libraries during the library selection process. The value of this variable is case-sensitive and should be `"yes"` or `"no"`.

Example: `SKIPYEARLIBS="yes"`
* EXIFEXT

This variable holds a list of file extensions that can contain EXIF data. To query a file for EXIF data costs time. Therefore, gthumb2tv is limited to only query files with the extensions listed in the `EXIFEXT` for EXIF data. The default value should work for most users. The extensions have to be specified in upper case.

Example: `EXIFEXT=( JPG JPEG PNG TIFF TIF )`
## Latest catalogs settings
* EXCL000

This variable can be used to exclude certain extensions from the special album "Latest catalogs". This was particularly done to exclude video clips for use with Kodi (16.1) due to unwanted behaviour of Kodi under certain circumstances. However, this variable can also be used to exclude other file types. The file extensions in the list have to be in lower case.

Example: `EXCL000="mov avi mp4 mkv"`

* NUMCATS

Example: `NUMCATS=6`