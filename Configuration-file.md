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

Determines the order by which the catalogs are processed. Possible values are "Ascending" or "Descending".

Example: `SORT000ORDER=Ascending`
## Extended example SORT000STYLE and SORT000ORDER
In order to better understand the usage of the `SORT000STYLE` and `SORT000ORDER` variables, consider the following example. I have the following six catalogs inside my library, which alphabetically sorted, look like this. I purposely use numbers in my catalog files in a reverse order. This makes it so that within gThumb, the latest event that I took photos of, will always show at the top. You do not have to do this, but it makes the example easier to understand. So, in my example, the last event I took photos, was a day at the beach. Before I went to the beach I visited the zoo and before that I went on holidays, etc.
* 995 A day at the beach -- (last edited 5 AUG 2016)
* 996 Visit to the zoo   -- (last edited 27 JUL 2016)
* 997 Holiday            -- (last edited 25 JUL 2016)
* 998 Birthday party     -- (last edited 1 AUG 2016)
* 999 My first photos    -- (last edited 20 JUN 2016)

You notice that the last edited dates of the catalogs are not sequential to when these events took place. This happens when you create a catalog and add more photos to it at a later stage. For example, my birthday party was on 22 June, for which I created a catalog and added photos to it. I came back from my holiday on 25 July and created a catalog and added the holiday photos. Two days later, I returned from a visit to the zoo; for which I created a catalog and added photos. Then, on 1 August a friend who was at my birthday party send me some photos he took. I added his photos to my photo album that same day. As a result, the last edited dates of the catalogs are not necessarily sequential.

Back to our example and how the creation of the "Latest catalogs" special album works.

Let's assume that we set the `NUMCATS` variable to 3. This means that when the special album "Latest catalogs" gets created, three catalogs (albums) will be included. The question now is: what are considered the latest three albums?

This is where the `SORT000STYLE` and `SORT000ORDER` variables come into play.

If we set `SORT000STYLE` to "Edited", gthumb2tv will look at the date/time the catalogs were last edited. So, in ascending order this looks like this:
* 996 Visit to the zoo   -- (last edited 27 JUL 2016)
* 998 Birthday party     -- (last edited 1 AUG 2016)
* 995 A day at the beach -- (last edited 5 AUG 2016)

The result will be that when the special album is created, I will first see my photos from when I visited the zoo, followed by my birthday party, followed by my day at the beach. In descending order (the `SORT000ORDER` variable) it is the opposite of the above list (i.e. first album 995, then 998, then 996).

If we set `SORT000STYLE` to "AlphaTOP", gthumb2tv will look at the alphabetical order of the catalogs. In ascending order this looks like this:
* 995 A day at the beach -- (last edited 5 AUG 2016)
* 996 Visit to the zoo   -- (last edited 27 JUL 2016)
* 997 Holiday            -- (last edited 25 JUL 2016)

The result now is that inside the special album, I will first see the photos from my day at the beach, followed by the photos from the zoo and finally my holiday photos. In descending order (the `SORT000ORDER` variable) the opposite happens - first the holiday photos, then the zoo photos and then the beach photos.

If we set `SORT000STYLE` to "AlphaBOTTOM", gthumb2tv will again look at the alphabetical order of the catalogs, however this time, it will pick catalogs from the bottom of the list of catalogs. In ascending order this looks like this:
* 997 Holiday            -- (last edited 25 JUL 2016)
* 998 Birthday party     -- (last edited 1 AUG 2016)
* 999 My first photos    -- (last edited 20 JUN 2016)

The result now is that inside the special album, I will first see the my holiday photos, then my birthday photos and finally my very first photos. In descending order (the `SORT000ORDER` variable) the opposite happens - first my very first photos, then my birthday photos and finally my holiday photos.

# Ad hoc exporting
* EXPORTDIR - available since version 0.2.5

Specifies a default directory to use when performing an ad hoc export of one or more catalogs. It is not required to specify a value for this variable, however if you do specify a value, ensure you enclose it in double quotes. When using gthumb2tv to perform an ad hoc export, this value of this variable will be suggested as an export destination. If you change the value during interaction with gthumb2tv, the updated value will be stored in the configuration file. If you wish to use a different export directory, without updating the value stored in the configuration file, then specify the value on the command line. For example: `gthumb2tv -e /mnt/myusbkey`.

Example: `EXPORTDIR="/mnt/usb"`