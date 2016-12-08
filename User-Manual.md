# Welcome
Welcome and thank you for using gthumb2tv.

This software allows you to make your digital photo collection available to your TV. Implied in the name of this software is that you are using gThumb to manage your photos. gthumb2tv Extends gThumb by exporting your photos to an external drive. You can then use this external drive to plug into your TV to view your photos in the same catalogs (albums) as you have configured in gThumb.

An external drive can be a USB stick, a USB hard drive or a NAS.

# General program flow
The following outlines the general flow of the program.
* Display a list of gThumb libraries to the user. The user selects which library needs to be updated at the destination.
* Use rsync to copy the photos from the source to the destination, making sure that the destination is an exact copy of the source. Please note that this process is library-agnostic as there is a common source directory containing the photos. For more details, see the chapter "Directory structure".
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

# Directory structure
gthumb2tv Works on the concept that there is one location which contains all your photos. From within gThumb you (optionally) create a library. Within that library you create catalogs. The catalogs are essentially your photo albums. You can use multiple libraries to separate subjects. For example, I have a library called "Family Photos" and a separate library called "Classic Mercedes-Benz". This way my car photo albums do not get mixed with my family photo albums.

If you do not create a library, then the default (unnamed) library is used, which is fine too.

You assign photos to a catalog inside a library. You do this by selecting photos from your photo source; the location where you download photos from your camera and phone. Then right-click the photos and assign them to a catalog (album). Note that gthumb2tv expects all photos to be under a common location. For example, you could have the following directory structure:
~~~~
/data/photos/camera/2016-12-01
/data/photos/camera/2016-12-04
/data/photos/myphone/100-Photos
/data/photos/wifesphone
/data/photos/others/Dad/Family Event 1
/data/photos/others/Dad/Family Event 2
~~~~

In the above example, the location that contains all your photos is /data/photos. gthumb2tv Would not work properly if your structure looked like this:
~~~~
/data/accounting
/data/documents
/data/camera
/data/personal/myphone
/data/personal/documents
/data/others/wifesphone
/data/work-related
~~~~
In the above example, the common location that contains all your photos would be /data. However, this directory also contains many other directories and documents that would be copied to your external drive.


# Download
To download the latest release of gthumb2tv, [click here](https://github.com/1marc1/gthumb2tv/releases).
# Installation
Included with the archive you downloaded is a file called INSTALL. This file contains the complete installation instructions.
# Configuration
After installation you will need to configure the application to work in your environment.