# Prerequisites
* A screen
* A speaker system.
* An ethernet connection since wifi is currently not supported.
* A x86 compatible PC/Notebook. (Though ARM has some basic support - see: [[Hacking]])
* An external storage device with at least 512MB. (e.g. a USB stick or SD card)

## Install the pre-built image

There is a pre built image that you can simply write to an external storage devices as is. It should work out of the box for most systems since it includes all available kernel modules as well as xorg graphics drivers.

### Linux

Open a Terminal. And use wget to download the latest image.
<pre>
wget https://github.com/downloads/Metalab/ScreenInvader/screeninvader.dd.xz
</pre>

Change to root user and write the image to the storage device.
You need xz-utils to decompress the image.
<pre>
xzcat screeninvader.dd.xz > /dev/sdX
</pre>


### Windows

* First, extract the .xz image, if you don't have any software to do so, you can use ''7-zip for Windows''.
* Download 7-zip from [here](http://www.7-zip.org/).
* Install 7-zip
* The extracted image file will have the extension .dd, but the program we use to write the image doesn't associate with this extension, so right click the file and choose rename, and replace the .dd with .img
* Download the image writer from [here](https://launchpad.net/win32-image-writer/+download), choosing the latest release of the binary (the first download link).
* Extract the contents of the .zip to a known directory.
* Run the .exe labled 'W32DiskImager.exe'
* Select the ScreenInvader Image file
* Select the drive letter/mount point for the storage device (please verify this is the correct device)
* Click 'Write' to begin writing the image to the storage device.

## Build the ScreenInvader system from scratch

Creating a custom ScreenInvader file system from scratch is only support on Linux.
First you need to fetch the latest source code.
<pre>
git clone https://github.com/Metalab/ScreenInvader.git
</pre>

# Bootstrap the file system
In the base directory of the ScreenInvader project tree there is a script called "bootstrap.sh"
That script is responsible for doing all necessary steps for creating a ScreenInvader file system.

<pre>
Bootstrap a ScreenInvader file system.

./bootstrap.sh [-a <arch>][-l <logfile>][-c <apt-cacher-port>][-i -d -u ] <bootstrapdir>"
Options:"
  -a <arch> Bootstrap a system with of the given architecture
  -g <num>  Build with selected graphics card
  -l <file> Specify the log file
  -p <port> Enables using apt-cacher-ng on the specified port
  -i        Don't configure and install packages
  -d        Don't debootstrap
  -u        Combined -d and -i
  -x        Install extra packages for debugging
</pre>

cd ScreenInvader