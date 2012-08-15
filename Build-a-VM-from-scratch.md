This has only been tested on Ubuntu 12.04 LTS so far, on OpenSuse the partition can not be mounted using the /dev/loop0p1 device.

To build a VM image from scratch you can use the makeimage script. The script creates a file (tsarbomba.dd, roughly 1.5G in size) and configures it as block device via losetup. This loopback device is then used as the target for the makedisk script. 

# create and prepare the tsarmbomba.dd file, setup the loopback device and mount the screen invader partition  

<pre>
$ sudo ./makeimage.sh 1000
Creating disk image file tsarbomba.dd: ok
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
Mounting screen invader parition /dev/loop0p1 on mountpoint ../chrootdir: ok
</pre>

# Bootstrap as usual ...

<pre>
$ sudo ./bootstrap.sh $args ../chrootdir/
</pre>

# ... and umount the screen invader partition and detach the loop device afterwards.

<pre>
$ sudo ./cleanup.sh
</pre>
