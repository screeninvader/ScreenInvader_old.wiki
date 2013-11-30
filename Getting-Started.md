# Prerequisites
* A screen
* A speaker system.
* A x86 compatible PC/Notebook. (Though there is some basic support for ARM - see: [[Hacking]])
* An external storage device with at least 1024MB. (e.g. a USB stick or SD card)

## Install the pre-built image

There is a pre built image that you can simply write to an external storage devices as is. It should work out of the box for most systems since it includes all available kernel modules as well as xorg graphics drivers.

### Linux

Open a Terminal. And use wget to download the latest image.
<pre>
wget https://dl.dropboxusercontent.com/u/90533294/screeninvader_0.8.dd.xz
</pre>

Change to root user and write the image to the storage device.
You need xz-utils to decompress the image.
<pre>
xzcat screeninvader_0.8.dd.xz > /dev/sdX
</pre>


### Windows

* First, extract the .xz image, if you don't have any software to do so, you can use ''7-zip for Windows''.
* Download 7-zip from [here](http://www.7-zip.org/).
* Install 7-zip
* The extracted image file will have no extension, but the program we use to write the image doesn't associate with this extension, so right click the file and choose rename, and add .img to the end of the filename.
* Download the image writer from [here](https://launchpad.net/win32-image-writer/+download), choosing the latest release of the binary (the first download link).
* Extract the contents of the .zip to a known directory.
* Run the .exe labled 'W32DiskImager.exe'
* Select the ScreenInvader Image file
* Select the drive letter/mount point for the storage device (please verify this is the correct device)
* Click 'Write' to begin writing the image to the storage device.

## Boot it
On first boot you are presented with a configuration menu. You need to connect a screen and a keyboard for initial configuration

## Connect
Connect the PC/Notebook to your network and insert the storage device.
When you power it on it will automatically be assigned a network address according to the first boot configuration. That address is displayed on screen.

### Open the web interface in your browser 
![webinterface](https://raw.github.com/Metalab/ScreenInvader/master/src/lounge/www/_inc/img/webinterface.png)

### Configure
Click the admin button. The default user is root and the password is lounge.

![admininterface](https://raw.github.com/Metalab/ScreenInvader/master/src/lounge/www/_inc/img/admininterface.png)