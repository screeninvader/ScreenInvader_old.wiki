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