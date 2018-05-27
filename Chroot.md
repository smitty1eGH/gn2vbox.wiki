# IF INTERRUPTED

You can boot from the .iso, and do this from now on to reenter the new environment. The rest of this page after the HR is not needful:

`swapon /dev/sda3`

`mount /dev/sda4 /mnt/gentoo`

`ntpd -q -g`

`mount --types proc /proc /mnt/gentoo/proc`

`mount --rbind /sys /mnt/gentoo/sys`

`mount --make-rslave /mnt/gentoo/sys`

`mount --rbind /dev /mnt/gentoo/dev`

`mount --make-rslave /mnt/gentoo/dev`

`mount /dev/sda2 /mnt/gentoo/boot`

***
## chroot once the directory tree is fully populated.

`chroot /mnt/gentoo /bin/bash`

`source /etc/profile`

`export PS1="(chroot) ${PS1}"`
***
## unpack the portage tarball

`cd /`
 
`tar xf portage-latest.tar.xz -C /usr/portage`

`rmv -f portage-latest.tar.xz`

`emerge --sync`