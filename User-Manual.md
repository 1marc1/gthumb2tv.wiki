# Welcome
Welcome and thank you for using gthumb2tv.

This software allows you to make your digital photo collection available to your TV. Implied in the name of this software is that you are using gThumb to manage your photos. gthumb2tv Extends gThumb by exporting your photos to an external drive. You can then use this external drive to plug into your TV to view your photos in the same catalogs (albums) as you have configured in gThumb.

An external drive can be a USB stick, a USB hard drive or a NAS.

# General program flow
For an overview of how gthumb2tv works, please see the [General program flow](https://github.com/1marc1/gthumb2tv/wiki/General-program-flow) page.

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
After installation you will need to configure the application to work in your environment. During the installation you placed the gthumb2tv.cfg file in your home directory. Use your favourite text editor to edit this file. Please visit the [Configuration file](https://github.com/1marc1/gthumb2tv/wiki/Configuration-file) page for full details on the variables.
# Before running gthumb2tv
Now that you have configured gthumb2tv, it is time to prepare for running the program. You should be running ghtumb2tv on the same machine you are using for gThumb. It is assumed that this machine has access to your photos.

Plug in your USB (hard) disk or mount your NAS device to your computer. Ensure it is mounted in the location you expect (in relation to the configuration you specified in gthumb2tv.cfg file).
# Running gthumb2tv
## Command line options
The following command line options are available:
* `-s` or `--skiprsync`

Will skip the rsync process. This can be useful when you are busy updating multiple libraries.
* `-v` or `--version`

Will display the gthumb2tv version you are running.
* `-h` or `--help`

Will show a brief message regarding the usage of gthumb2tv.
## Program execution
To start gthumb2tv, simply enter `gthumb2tv` on the command line. The program will start and will display a list of available gThumb libraries. For example:
~~~~
1marc1@ubuntu:~$ gthumb2tv
List of available gThumb Libraries:
1 - <default>
2 - Classic Mercedes-Benz
3 - Children
Enter the number of the library you wish to synchronise: 1
~~~~
After entering the number corresponding to a library - number 1 in the example above - gthumb2tv will use rsync to synchronise the source directory containing your photo files to the destination directory.


--- WORK IN PROGRESS ---