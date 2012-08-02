# Prerequisites
* A screen
* A speaker system.
* An ethernet connection since wifi is currently not supported.
* A x86 compatible PC/Notebook. (Though there is some basic support for ARM - see: [[Hacking]])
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

## Building the ScreenInvader system from scratch

Creating a custom ScreenInvader file system from scratch is only supported on Linux.
First you need to fetch the latest source code.
<pre>
git clone https://github.com/Metalab/ScreenInvader.git
</pre>

In the base directory of the ScreenInvader project tree there are two scripts of interest: makestick.sh and bootstrap.sh.

* makestick.sh is reponsible for preparing a storage device (e.g. USB stick) for a ScreenInvader file system.
* bootstrap.sh is responsible for doing all necessary steps for creating a ScreenInvader file system.

<pre>
makestick.sh - Prepare a file system for installation of the ScreenInvader system.

Usage: ./makestick.sh &lt;device-file&gt; [&lt;sizeInM&gt;]

&lt;device-file&gt;    a block special device.
&lt;sizeInM&gt;        the size of the resulting file system in megabytes.
</pre>

<pre>
./bootstrap.sh [-a &lt;arch&gt;][-l &lt;logfile&gt;][-c &lt;apt-cacher-port&gt;][-i -d -u ] &lt;bootstrapdir&gt;
Options:
  -a &lt;arch&gt; Bootstrap a system of the given architecture
  -g &lt;num&gt;  Build with selected graphics card
  -l &lt;file&gt; Specify the log file
  -p &lt;port&gt; Enables using apt-cacher-ng on the specified port
  -i        Don't configure and install packages
  -d        Don't debootstrap
  -u        Combined -d and -i
  -x        Install extra packages for debugging
</pre>

### Prepare a storage device

#### **WARNING**: The following commands will destroy all data on the storage device.
First create a bootable partition layout and a file system using makestick.sh. 
(Replace /dev/sdX with the block device of your storage device in the following sections)

<pre>
cd ScreenInvader
# See makestick.log for verbose output
sudo ./makestick.sh /dev/sdX 500
</pre>

### Bootstrap the file system
Mount the first partition and bootstrap the file system.
<pre>
sudo mount /dev/sdX1 /media/screeninvader
cd ScreenInvader
# see bootstrap.log for verbose output
sudo ./bootstrap.sh /media/screeninvader
</pre>

## Boot it!
You just need to insert the storage device into the PC/Notebook you want to host the ScreenInvader and power it on though you might need to configure the boot order in the bios settings to boot from the storage device first.
