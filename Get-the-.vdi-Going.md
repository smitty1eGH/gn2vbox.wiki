# Begin installation on the .vdi
At this point, we have an SSH login to a LiveCD image running in RAM, and a .vdi file to target therewith. We are going to partition it, add filesystems to the partitions, and mount those filesystems against the /mnt/gentoo point in the LiveCD filesystem.

The bottom layer of all block storage systems is, of course, partitions. If you like the default handbook partitioning, and we do, accept it by pasting this unreadable block of code into your MobaXterm. We are making a set of variables, one per partition, that represent the menu choices used by fdisk, and then using `echo -e` to feed them to fdisk:

## Partitioning

`P1='o\nn\np\n1\n\n+2m\nt\n4\n'        #bios`

`P2='n\np\n2\n\n+128m\na\n2\n'         #boot`

`P3='n\np\n3\n\n+512m\nt\n3\n82\n'     #swap`

`P4='n\np\n4\n\n\nw\nq\n'              #root`

`echo -e ${P1}${P2}${P3}${P4} | fdisk /dev/sda` 

## Filesystems

With a set of partitions, we can add filesystems where desired:

`mkfs.ext2 /dev/sda2`

`mkswap /dev/sda3`

`mkfs.ext4 /dev/sda4`

`swapon /dev/sda3`

`mount /dev/sda4 /mnt/gentoo`

## In MobaXterm

In MobaXterm `cd /mnt/gentoo` and use the freeby `sftp` session to beam the stage3 and portage snapshot .xz files over to /mnt/gentoo. Make sure you're in /mnt/gentoo; the filesystem root / is still the LiveCD, and unpacking stage3 there will not advance our cause.

The filesystem tree navigation on the VM is straightforward. When `pwd` is `/mnt/gentoo` the up arrow (3rd from left) opens a file picker to locate the .xz files to push.

![sftp](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox8.PNG)