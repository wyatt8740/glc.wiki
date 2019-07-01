# How to install glc

## WARNING. This wiki contains almost exclusively information from the original wiki, now dead, which was last updated on 30 November 2013.
#### Apart from one section under 'Ubuntu' where some information was blatantly wrong, out of date, and misleading, I have made no attempt to update this page apart from getting the markdown to match the original wiki's.
#### I make no guarantee that any of this advice is accurate, factual, or is a healthy part of any balanced breakfast.
#### Additionally, I'd recommend reading [[Develop|Develop]] instead of this, if you just want to build the source code.
#### --Wyatt Ward, 2019.

### Gentoo

If you don't have layman installed, you should emerge and configure it:
```
emerge layman
echo "source /usr/portage/local/layman/make.conf" >> /etc/make.conf
```
### Official overlay

For gentoo users there is an official [portage overlay](http://github.com/nullkey/glc-overlay) hosted on github. To install it, use layman:

    layman -f -a glc -o 'http://nullkey.ath.cx/glc/overlays.xml'

Currently (2012-07-08) the xml description points to what appears to be a defunct mirror of the same overlay (at `git://nullkey.ath.cx/~pyry/glc-overlay`). In addition, all of the non-live ebuilds point to a non-existant source file mirror (`http://nullkey.ath.cx/glc/archive/` & c.), which causes fetching failures.
### Unofficial overlay

An [unofficial, user maintained fork](https://github.com/eroen/glc-overlay) of the overlay, which is up to date as of 2012-07-08 but might become out of sync at any time, can similarly be installed with layman:

    layman -f -a glc -o "https://raw.github.com/eroen/glc-overlay/master/overlays.xml"

If you are not running the testing branch globally, you need to accept unstable keywords for glc, packetstream and elfhacks:
```
echo "media-video/glc
dev-libs/packetstream
dev-libs/elfhacks" >> /etc/portage/package.accept_keywords
```
Finally, you can emerge glc just like any other package:

    emerge glc

## Arch Linux

There are regular [release](http://aur.archlinux.org/packages.php?ID=16947) and live [git packages](http://aur.archlinux.org/packages.php?ID=16946) for glc.
## Arch Linux 64bit

Install the following dependencies to allow the install of the 32bit libraries as root or sudo:

    pacman -S gcc-multilib gcc-libs-multilib binutils-multilib libtool-multilib lib32-glibc

Then install from [build script](http://github.com/wyatt8740/glc/blob/master/scripts/glc-build.sh) for non-gentooers (again as root or sudo):
```
wget https://github.com/nullkey/glc/raw/master/scripts/glc-build.sh
chmod a+x glc-build.sh
./glc-build.sh
```
to ensure glc will successfully run after reboot include the following line in you .bashrc file in your home folder:

    export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:/usr/lib64:/usr/lib32"

## Other distributions

There is a [build script](http://github.com/wyatt8740/glc/blob/master/scripts/glc-build.sh) for non-gentooers:

wget https://github.com/nullkey/glc/raw/master/scripts/glc-build.sh
chmod a+x glc-build.sh
./glc-build.sh

Once you have installed glc you might want to know how to [[Capture|Capture]].
### Ubuntu (and derivatives)
## PPA

A ppa with packages for glc and the required libraries are available at

[https://launchpad.net/~arand/+archive/ppa](http://web.archive.org/web/20190216093852/https://launchpad.net/~arand/+archive/ppa)

you can install it with:

    sudo add-apt-repository ppa:arand/ppa
    sudo apt-get update
    sudo apt-get install glc

Source for packaging is available at

* https://github.com/ienorand/glc
* https://github.com/ienorand/packetstream
* https://github.com/ienorand/elfhacks

(Report packaging bugs there ;)
## From source

Ubuntu users need following packages installed in order to compile glc:

    build-essential cmake libx11-dev libxxf86vm-dev libgl1-mesa-dev libasound2-dev libpng12-dev

Additionally on (**older**) 64-bit distributions, the following commands may be necessary:
```
sudo apt-get install gcc-multilib
sudo ln -s /usr/lib32/libGL.so.1 /usr/lib32/libGL.so
sudo ln -s /usr/lib32/libasound.so.2 /usr/lib32/libasound.so
sudo ln -s /usr/lib32/libXxf86vm.so.1 /usr/lib32/libXxf86vm.so
sudo ln -s /usr/lib32/libX11.so.6 /usr/lib32/libX11.so
sudo ln -s /usr/lib32/libpng12.so.0 /usr/lib32/libpng.so
```
Note that as of Ubuntu 11.10 64-bit (possibly before), this may only need to be done for `libasound.so` - the others are already existing files/links.

#### After Building

In Ubuntu 11.10, and possibly before, one must add `/usr/lib64` to the list of directories to be scanned for libraries to be loaded by the dynamic linker (`ld`).

The original page on Nullkey's now dead wiki suggested symbolically linking all of the libraries in `/usr/lib64` to `/usr/lib`, but if a system still has `/usr/lib64` it'd be simpler and more "correct" to simply add `/usr/lib64` to `/etc/ld.so.conf` or a file inside directory `/etc/ld.so.conf.d`. As root, run something like:

```
cat >> fakeld.so.conf << EOF
# Legacy biarch compatibility support
/usr/lib32
/lib32
/libx32
/usr/libx32
/lib64
/usr/lib64
EOF
```
`glc-play` looks for `.so.0` variants, while glc-capture looks for the plain `.so` variants of the libraries.

> This could probably be avoided with the right linker flags (seems to be hardcoded to lib rather than lib64 and lib32 as on 64-bit *buntu), but I (Yushatak) am not proficient enough with C/C++ compilation to solve it myself.
### Pardus

For Pardus 2011 users there is a custom repo which contains glc, elfhacks, and packetstream. To use this repo and install **glc**:
```
sudo pisi ar happy-kitty http://happy-kitty.googlecode.com/svn/trunk/pisi-index.xml.xz
sudo pisi em glc
```
## Fedora x86_64

Some additional tricks were required to get glc compiling correctly under Fedora 64-bit. Firstly, you'll need to get the system to stop complaining about gcc-multilib. Multilib should already be installed and working on Fedora, but you'll probably need the 32-bit development tools for the script to compile correctly. The command:

    yum install glibc-devel.i686

should take care of that.

You'll need to make a couple changes to the build script, firstly by changing the GIT_CLONE and GIT_PULL variables under the gitfetch() function (line 39 or so) to this:

    GIT_CLONE=`git clone`
    GIT_PULL=`git pull`

Which skips using the nonincluded dashed syntax variants of the git command. Then, edit the line around 117:

    GIT_CLONE=`which git-clone 2> /dev/null`

to this:

    GIT_CLONE=`which git 2> /dev/null`

which will prevent the script from failing due to the lack of the git-clone command.

Then, you'll need to grab the 32-bit dependencies listed above in the Ubuntu section; my method was to simply execute:

    yum provides */libGL.so

Or similar for each of the unlocatable dependencies shown after attempting to compile (and shown above) and install the corresponding .i686 package to provide 32-bit variants of the necessary files. Depending on which package you get you might need to add an extra symbolic link or two (I had to for the nvidia version of libGL.so that I grabbed) so check the /usr/lib folder to make sure everything is in its correct place. If you used a non-default installation directory be sure to listen to the installer and add the export lines to your .bashrc so you can run glc from anywhere easily.
## Slackware 32/64
**Editor's note: Pastebin automatically gives everything MS-DOS CRLF line endings. It would be wise to proceed with caution, and maybe try a tool like [dos2unix](https://waterlan.home.xs4all.nl/dos2unix.html) ([apparent mirror](http://dos2unix.sourceforge.net/)) or some other means of turning those `CRLF`'s into `LF`'s.**

Like the above instructions, download the glc-build.sh script.

    wget https://github.com/wyatt8740/glc/raw/master/scripts/glc-build.sh

In the same directory you downloaded the glc-build.sh create a file called diff-glc-build. Cut and paste the following into that file.

Because the code tags suck, the diff has been placed on pastebin for your convenience. :D http://pastebin.com/XysdYfc8

Alternatively you can download it like this as well.

    wget http://pastebin.com/raw.php?i=XysdYfc8 -O diff-glc-build

Now to patch the file with the diff.

    patch -p1 glc-build.sh < diff-glc-build

Pastebin wasn't letting me have the linebreak that is at the end of the actual diff file i created so you will get patch warnings.

(Stripping trailing CRs from patch.)
patching file glc-build.sh
Hunk #12 succeeded at 337 with fuzz 1.

Ignore the above errors and execute the build script.

    chmod a+x glc-build.sh
    ./glc-build.sh

This will create a slackware package and put it in the /tmp directory. Go ahead and install like you normally would!

    upgradepkg --reinstall --install-new /tmp/glc-git-0.5.8-x86_64-1_AC.tgz

Enjoy using glc!

**Feel free to make a slackbuild for this, I was just too lazy. :D -agentc0re