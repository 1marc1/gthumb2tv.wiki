The following list provides details of the variables found in the configuration file gthumb2tv.cfg. Ensure there are no spaces between the = sign and the value you assign the variable. This page is split into two sections: the first deals with general settings, whereas the second section specifically deals with settings related to the "Latest Catalogs" album.

# General settings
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
# Latest catalogs settings
* EXCL000

This variable can be used to exclude certain extensions from the special album "Latest catalogs". This was particularly done to exclude video clips for use with Kodi (16.1) due to unwanted behaviour of Kodi under certain circumstances. However, this variable can also be used to exclude other file types. The file extensions in the list have to be in lower case.

Example: `EXCL000="mov avi mp4 mkv"`
* NUMCATS

Controls the number of catalogs (albums) you want to include in the special album "Latest Catalogs". Set this value to 0 if you do not wish to have a special album created. Note that if you had previously created a "Latest Catalogs" album, setting this value to 0 will not remove the previously created special album.

Example: `NUMCATS=6`
* LATESTCATS

This variable controls the name of the special album "Latest Catalogs".

Example: `LATESTCATS='000 Latest Catalogs'`
* LATCATSIZE, LATCATBACK, LATCATFONT, LATCATFONTSIZE, LATCATFONTCOLOUR

These variables control the album introduction page. Typically, the special album consists of multiple albums. At the start of each album, gthumb2tv will insert an image showing the title of the album. You may experiment with the values of these variables to get the right output for your TV. To get a list of valid colours, run `showrgb` from the command line.
* `LATCATSIZE` controls the size (in pixels) of the album introduction image. 
* `LATCATBACK` controls the background colour of the album introduction image.
* `LATCATFONT` controls the font used to write the album name on the introduction image.
* `LATCATFONTSIZE` controls the font size for the album introduction image.
* `LATCATFONTCOLOUR` controls the colour of the font.

Example:

`LATCATSIZE=1024x768`

`LATCATBACK=Black`

`LATCATFONT=Helvetica`

`LATCATFONTSIZE=40`

`LATCATFONTCOLOUR=White`
* SORT000STYLE

Determines the style by which the albums (catalogs) get sorted before they are added to the "Latest Catalogs" special album. Possible values are "Edited", "AlphaTOP" or "AlphaBOTTOM".

* "Edited" means the "Latest Catalogs" album will be filled with catalogs in the order that they were last edited.
* "AlphaTOP" means the special album will be filled with catalogs from the top of the alphabetically sorted list of catalogs.
* "AlphaBOTTOM" means the special album will be filled with catalogs from the bottom of the alphabetically sorted list of catalogs.

Example: `SORT000STYLE=AlphaTOP`
* SORT000ORDER

Determines the order by which the 