You can use virtual machines to test your ScreenInvader builds if you don't have spare hardware at hands.
To boot from a ScreenInvader image you'll need to unpack it first.
<pre>
unxz screeninvader.dd.xz
</pre>

# Qemu

Qemu works very well and is the most flexible choice, though it does not support graphics acceleration which makes it a bad choice for testing video playback related features.
Even without kvm qemu does a good job but if kvm is available for your system you'll have a better experience enabling it (Requirements for KVM support: http://www.linux-kvm.org/page/FAQ#What_do_I_need_to_use_KVM.3F). 

## Enabling kvm
To enable kvm you need to load the kernel modules for your cpu.
<pre>
modprobe kvm
# if your host system has an amd cpu please load kvm-amd instead of kvm-intel
modprobe kvm-intel
</pre>

## Running qemu with kvm support
<pre>
# if you don't have kvm support just ommit the "-enable-kvm" switch
qemu -sdl -soundhw ac97 -sdl -enable-kvm -hda screeninvader.dd -net user,hostfwd=tcp::5555-:80,hostfwd=tcp::5556-:22 -net nic -m 256

# Ubuntu 12.04 LTS
qemu-system-{arch} -sdl -soundhw ac97 -sdl -enable-kvm -hda screeninvader.dd -net user,hostfwd=tcp::5555-:80,hostfwd=tcp::5556-:22 -net nic -m 256
</pre>

Note that "-net user,hostfwd=tcp::5555-:80,hostfwd=tcp::5556-:22" does not allow any incoming network traffic to the guest system except for tcp connections on port 5555 and 5556 of the host system which are forwarded to the webserver and ssh server of the guest system. Please refer to the qemu documentation for more information on how to configure network settings.

# VirtualBox

## Howto make the .vdi ImageFile
<pre>
VBoxManage convertfromraw screeninvader_20_09_2012.dd screeninvader_20_09_2012.dd.vdi
</pre>
