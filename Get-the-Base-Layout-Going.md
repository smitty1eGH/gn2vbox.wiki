# Unpack the base layout

This command takes a couple of minutes, especially if you want to add `v` to the `xpf` and see what you're getting.

tar xpf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner

nano -w /mnt/gentoo/etc/portage/make.conf