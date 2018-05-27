# Unpack the base layout

This command takes a couple of minutes, especially if you want to add `v` to the `xpf` and see what you're getting.

`tar xpf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner`

## Set up config files

### make.conf

The Gentoo Handbook breaks these down in detail. We're going to enjoy some `cat` scratch fever, instead of `nano`. To do this, we have to do something about `bash` variables, which do not survive the pasting cleanly. Hence the slight absurdity of setting a variable equal to itself ahead of `cat`.

***

`CXXFLAGS='${CXXFLAGS}'`

`cat <<EOF > /mnt/gentoo/etc/portage/make.conf`

`CFLAGS="-march=native -O2 -pipe"`

`CXXFLAGS="${CXXFLAGS}"`

`PORTDIR="/usr/portage"`

`DISTDIR="/usr/portage/distfiles"`

`PKGDIR="/usr/portage/packages"`

`LC_MESSAGES=C`

`MAKEOPTS="-j2"`

`EOF`

***
### gentoo.conf

`mirrorselect -D -R 'North America' -s3 -o >> /mnt/gentoo/etc/portage/make.conf`

`mkdir --parents /mnt/gentoo/etc/portage/repos.conf`

`cp /mnt/gentoo/usr/share/portage/config/repos.conf /mnt/gentoo/etc/portage/repos.conf/gentoo.conf`

`cp --dereference /etc/resolv.conf /mnt/gentoo/etc/`

***
### Mount host /proc, /sys, /dev within /mnt/gentoo


`mount --types proc /proc /mnt/gentoo/proc`

`mount --rbind /sys /mnt/gentoo/sys`

`mount --make-rslave /mnt/gentoo/sys`

`mount --rbind /dev /mnt/gentoo/dev`

`mount --make-rslave /mnt/gentoo/dev`

`mount /dev/sda2 /mnt/gentoo/boot`
