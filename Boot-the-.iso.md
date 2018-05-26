# Boot 'er up
In this step, we configure and boot the VM in VirtualBox. TODO: figure out how to script this with VBoxManag.exe

## Create the VM and associated disk
![vbox0](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox0.PNG)
![vbox1](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox1.PNG)
## Configure the VM
We want to use our shell VM (which has nothing bootable anyway) to point to our .iso.

We also want to make sure that we are using a bridged network adapter, so that the guest borrows the host's NIC, and uses DHCP to obtain an IP address.

If your DHCP does not support granting IP addresses to guests, then refer to the Gentoo Handbook for detailed manual configuration options. Using a NAT is doable, but would bog this presentation down to elaborate.
![vbox2](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox2.PNG)
![vbox3](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox3.PNG)
![vbox4](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox4.PNG)

## Boot the VM 
This is one of the only time-sensitive, manually accomplished pieces of the project.

Once you start the VM in the VirtualBox interface, a dumb (no-paste) boot loader terminal pops up.
Your task is to start typing:

`gentoo passwd=passwd dosshd nox noload=ipv6`

within a couple of seconds, or the BIOS will roll past the .iso to the (currently) un-bootable .vdi.