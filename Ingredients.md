These are the tools employed.

## 0. Windows system, web browser
Enough about that

## 1. Latest [VirtualBox](https://www.virtualbox.org/)
Currently 5.2

## 2. [MobaXterm](https://mobaxterm.mobatek.net/)
PuTTY could also work, but Moba is a better experience

## 3. [MD5 utility](https://raylin.wordpress.com/downloads/md5-sha-1-checksum-utility/)
Important to ensure all of the Gentoo materials arrive intact.

## 4. (storage)
I use a 1Tb external drive for these experiments, but ~64Gb of local storage should be acceptable.
Carve out a folder with enough room both to take the downloadables, and manage the storage folder for the bootable project.

## 5. Project downloadables
For this project, we need to acquire and verify three files:
* An .iso to boot into for a command prompt
* A stage3 .tar.xz to become the new filesystem/initial toolchain
* A portage snapshot to build our profile

![manifest](https://github.com/smitty1eGH/gn2vbox/blob/master/images/manifest.PNG)
From your [nearest mirror](https://www.gentoo.org/downloads/mirrors/), I use [Delaware](http://mirror.lug.udel.edu/pub/gentoo/releases/amd64/autobuilds/) and choose [hardend+minimal-nomultilib](http://mirror.lug.udel.edu/pub/gentoo/releases/amd64/autobuilds/current-stage4-amd64-hardened%2bminimal-nomultilib/)

I obtained
* stage3-amd64-hardened+nomultilib-20180524T214502Z.tar.xz
* stage3-amd64-hardened+nomultilib-20180524T214502Z.tar.xz.DIGESTS.asc

### Verification example using stage 3
We will use the second, tiny file to validate the first
![verification](https://github.com/smitty1eGH/gn2vbox/blob/master/images/verify.PNG)
Here we've got File Explorer opened to show where we put the objects.
We use the MD5 utility Browse button to find our .tar.xz file. The digests are calculated automatically.
We right click and open the DIGESTS.asc file in, say, Wordpad. We will copy out the correct digest (CTRL+C)
![digests](https://github.com/smitty1eGH/gn2vbox/blob/master/images/DIGESTS.asc.PNG) 
. . .and paste it into the Hash box at the bottom of the MD5 utility, and click verify to obtain your prize:
![check](https://github.com/smitty1eGH/gn2vbox/blob/master/images/check.PNG)
While here obtain the portage snapshot and MD5 file:

### Repeat with portage snapshot and .iso:
*[portage](http://mirror.lug.udel.edu/pub/gentoo/snapshots/portage-latest.tar.xz)

*[portage md5](http://mirror.lug.udel.edu/pub/gentoo/snapshots/portage-latest.tar.xz.md5sum)

The goodness of obtaining all the ingredients at once is that we can check them all and push them to the project without having to pull them at the command line inside the project (an admittedly tiny win).

