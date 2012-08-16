To build a VM image from scratch you can use the makeimage script. The script creates a file (tsarbomba.dd) and configures it as block device via losetup. This loopback device is then used as the target for the makedisk script.
Don't forget to check your max_part setting of the loop module. On e.g. openSUSE 12.1 this is not set at all and means that you don't get devices for the partitions on your loop devices ([lwn article](http://lwn.net/Articles/274113/)).

# Create and prepare the tsarmbomba.dd file, setup the loopback device and mount the screen invader partition  

<pre>
$ sudo ./makeimage.sh 1000
Mountpoint ../chrootdir is unused: ok
Creating disk image file tsarbomba.dd of size 1000 MB: ok
Setting up disk image file on loopback device /dev/loop0: ok
'extlinux' installed: ok
'parted' installed: ok
Make disk label: ok
Make partition: ok
Make filesystem: ok
Enable writeback mode: ok
Disable journaling: ok
Make temporary mount dir: ok
Mount file system: ok
Prune syslinux dir: ok
Install extlinux: ok
Make syslinux.cfg: ok
Umount file system: ok
Remove temporary mount dir: ok
Install syslinux mbr: ok
Check file system: ok
Detaching disk image file: ok
Mounting screen invader partition on ../chrootdir: ok
</pre>

# Then bootstrap as usual

<pre>
$ sudo ./bootstrap.sh $args ../chrootdir/
</pre>

# Unmount chrootdir ...

<pre>
$ sudo umount ../chrootdir/
</pre>

# ... and run the disk image in qemu with

<pre>
$ ./runimage.sh
</pre>