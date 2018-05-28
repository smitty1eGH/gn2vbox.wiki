# Locale, TZ

`echo 'en_US ISO-8859-1'   > /etc/locale.gen`

`echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen`

`locale-gen`

`eselect locale set 241 && . /etc/profile && export PS1="(chroot) $PS1"`

`echo "America/New_York" > /etc/timezone`

`emerge --config sys-libs/timezone-data`

`make install`

***
## Network and profile configuration

`echo 'hostname="gn2vbox"' > /etc/hostname`

`echo 'config_enp0s3="dhcp"' /etc/conf.d/net`

`cd /etc/init.d`

`ln -s net.lo net.enp0s3`

`rc-update add net.enp0s3 default`

`eselect profile set 22`

#### #You have to set passwd to something reasonable.

`passwd`

#### #This step generated ~17 updates, and takes upwards of 6 hours to complete

`emerge --ask --update --deep --newuse @world`

***
## Kernel

`emerge sys-kernel/gentoo-sources sys-apps/pciutils sys-boot/grub:2`

`cd /usr/src/linux`

#### #Upload .config

`make && make modules_install`

`make install`

`cat <<EOF > /etc/conf.d/modules` 

`modules="e1000"`

`modules="snd_hda_intel"`

`modules="ohci_pci"`

`modules="ehci_pci"`

`modules="ahci"`

`EOF`

***
## grub

`grub-install /dev/sda`

`grub-mkconfig -o /boot/grub/grub.cfg`
***
### eject

`exit`

`cd`

`umount -l /mnt/gentoo/dev{/shm,/pts,}`

`umount -R /mnt/gentoo`

`shutdown`

### #back in the VirtualBox interface, you need to eject the .iso from the CD drive so that the VM doesn't reboot that.
