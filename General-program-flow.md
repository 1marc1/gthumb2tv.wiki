# General program flow
This page gives an outline of the general flow of how this software works.
## High level overview
The general workflow is as follows:
* Make photos.
* Upload photos to your computer.
* Assign photos to catalogs in gThumb.
* Use gthumb2tv to synchronise catalogs to external device.
* Connect external device to TV.
* Enjoy your photos on your TV.

## Detailed overview - synchronisation
This mode is invoked by not specifying any options on the command line.
* Display a list of gThumb libraries to the user. The user selects which library needs to be updated at the destination.
* Use rsync to copy the photos from the source to the destination, making sure that the destination is an exact copy of the source. Please note that this process is library-agnostic as there is a common source directory containing the photos. For more details, see the chapter "Directory structure".
  The user can specify to not rsync the photos via the -s command line parameter.
* Compare the file names of the gThumb catalogs between the source and destination.
  * If a catalog is found in the source, which does not exist at the destination, then...
    * Copy the catalog from the source to the destination.
    * Create a directory based on the name of the catalog at the destination for the symlinks belonging to this catalog.
    * Create the symlinks to the actual photos for this catalog inside the newly created directory.
  * Endif

  * If a catalog is found in the destination, which does not exist at the source, then...
    * Delete the directory for symlinks belonging to this catalog at the destination.
    * Delete the catalog file at the destination.
  * Endif

  * If a catalog is found that exists in the source and the destination, then...
    * If the source and destination catalog files are identical, then...
      * Do nothing.
    * Else
      * Delete the directory for symlinks belonging to this catalog at the destination.
      * Delete the catalog file at the destination.
      * Copy the catalog from the source to the destination.
      * Create a directory based on the name of the catalog at the destination for the symlinks belonging to this catalog.
      * Create the symlinks to the actual photos for this catalog inside the newly created directory.
    * Endif
  * Endif

* Create a special album containing the latest catalogs (albums). Through the configuration file, the user can specify what are deemed to be the "latest catalogs", as well as how many catalogs are included in this special album. Please see the [User manual](https://github.com/1marc1/gthumb2tv/wiki/User-Manual) for more details.

## Detailed overview - exporting
This mode is invoked by specifying the -e option on the command line.
* Find out where the user wants to export the libraries to.
* Display a list of gThumb libraries to the user. The user selects the library that contains the catalogs that need exporting.
* Display a list of catalogs contained in the library. Get user input (via regex) to determine which catalog(s) need to be exported.
* For each user selected catalog:
  * Forcefully remove the destination directory (album/catalog name).
  * Create the destination directory (name based on the name of the album/catalog).
  * Copy the photos found in the catalog to the destination directory.
* End For-loop