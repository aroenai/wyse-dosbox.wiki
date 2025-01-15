# Overview
This project was originally inspired by [Packard Bell Mini](https://molten.pw/packard.htm), but I didn't like the idea of wasting resources on a full installation of Windows. DOSBox and ScummVM were written for cross platform compatibility, surely this should be possible on a barebones Linux install! Unfortunately, finding information on this topic yielded guides that were either missing information or make less than secure changes to the underlying OS. [Dosbian-X](https://github.com/weese/dosbian-x/) is closer to what I was wanting, but the [original author](https://cmaiolino.wordpress.com/dosbian) seems to be charging donations for what appears to be a `dialog` script (no bueno!).

# Debian Installation

Fortunately, the Dell Wyse 3040 thin client I'm targeting is already listed as supported hardware on Debian's wiki but in my case I'll be booting from an external USB flash drive for a bit more flexibility than the internal 16 GB internal eMMC storage. I'm using the Debian 12 ("Bookwork") 12.5.0 stable release [amd64 netboot image].

These steps will be a combination of [Install Debian on Dell Wyse 3040], [Install Debian 12 (Bookworm) on an F2FS Partition], and [Arch Linux wiki - F2FS].

Boot the Debian installer and choose **Advanced Options** -> **Expert Install** from the boot menu.

The **Expert Install** mode will pause at each step to allow for manual changes, we'll be taking advantage of this for 2 important steps: formatting the root (`/`) partition as F2FS which is not normally supported by the Debian installer, and forcing the Grub installer to install to the EFI removable media path.

* Complete the installation steps for **Choose language**, **Configure the keyboard**, and **Detect and mount installation media**.
* For the next step (**Load installer components from installation media**), move the cursor to `f2fs-modules` and press space to select the module for loading.
* Proceed through the additional installation steps. *Domain name* can be kept blank, for **Allow login as root** select **No** under **Set up users and password** so proper `Sudo` permissions are configured. This guide assumes the user account name is **dosbox**.
* For the **Partition disks** step, select **Guided - use entire disk**  
Choose the disk to partition - `mmcblk0` will be the internal eMMC storage (typically 8 GB or 16 GB for the Dell Wyse 3040), `sda` or `sdb` may display as the installation media or any additional USB flash drives attached.  
Choose **All files in one partition (recommended for new users)**, but do not write changes to the disk yet.
* Select the `/` partition formatted as ext4 and choose **Delete the partition**
* Select the *FREE SPACE* from the space that was just cleared and **Create a new partition** with a size of **512 MB** at the beginning of the space. Choose **Ext4** with the mount point set to `/boot`. Choose **Done setting up the partition** when complete
* Select the *FREE SPACE* option again and **Create a new partition**. Leave the default size option, or type **max** to fill the remaining space, all other defaults may be kept but the mount point should remain `/` (root). Choose **Done setting up the partition** when complete
* Select **Finish partitioning and write changes to disk**, choose **Yes** to confirm
* Choose **Execute a shell** from the main menu
* Execute **#**`df -hT` and make note of all 3 mount point paths for `/target`, `/target/boot`, and `/target/boot/efi`  
*(Easiest to take a photo for later reference)*  
**It's possible `/target/boot/efi` may be mounted as a partition on `/dev/mmcblk0`, you may want to correct this to your external USB drive later**
* Unmount the 2 nested mount points in order, ie.  
``` shell
umount /target/boot/efi
umount /target/boot
```
* Backup the contents of the `/` partition to the Debian installer's tmpfs for later restore (it's only about 44 KB of data)  
``` shell
cp -a /target /target-copy
```
* Unmount the original `/target` mount point (the `/` partition)  
``` shell
umount /target
```
* Install the `f2fs-tools-udeb` package for access to `mkfs.f2fs` from the Debian installer  
``` shell
anna-install f2fs-tools-udeb
```
* Format the `/` partition as F2FS (substitute `/dev/sdxY` with the identifier for `/target` noted previously):  
``` shell
mkfs.f2fs -f -O extra_attr,inode_checksum,sb_checksum,compression /dev/sdxY
```
* Mount the new F2FS partition as `/target`  
``` shell
mount -t f2fs -o compress_algorithm=zstd:6,compress_chksum,lazytime /dev/sdxY /target
```
If the `f2fs-modules` component was not loaded previously, this command will fail. Fix it with:  
``` shell
anna-install f2fs-modules
depmod
modprobe f2fs
```
* Restore the previous backup of `/target` (note the period is important!):  
``` shell
cp -a /target-copy/. /target
```
* Update the contents of `/etc/fstab` to mount the partition's new UUID:  
``` shell
nano /target/etc/fstab
```
Replace the previous UUID with temporary text (ie. `UUID=newuuid` )  
Replace the previous partition type with f2fs (ie. `ext4` -> `f2fs` )  
Replace the previous partition options (`errors=remount-ro`) with `rw,compress_algorithm=zstd:6,compress_chksum,lazytime`
<br><br>An example line may look like:  
``` shell
UUID=newuuid    /    f2fs    rw,compress_algorithm=zstd:6,compress_chksum,lazytime    0    1
```
Save the file with **Ctrl-O** and close with **Ctrl-X**
* Replace the temporary `UUID=` entry with the new partition value:  
``` shell
sed -i "s/newuuid/$(blkid -s UUID -o value /dev/sdxY)/" /target/etc/fstab
```
* Validate the new value was written:  
``` shell
cat /target/etc/fstab
```
* Mount the remaining partitions to `/target` (substituting `/dev/sdxY` for the values previously noted, ex. `/dev/sdb2` and `/dev/sdb1`) :  
``` shell
mount /dev/sdxY /target/boot
mount -o umask=0077 /dev/sdxY /target/boot/efi
```
* Verify the partitions are mounted to the correct locations with **#**`df -hT` and **#**`exit` when complete to return to the Debian setup
* Complete the setup steps for **Install the base system**, **Configure the package manager**, and **Select and install software**. Clear selections for any desktop environments and only select `SSH server` and `standard system utilities`.
* Under **Install the GRUB boot loader**, select **Yes** when prompted to **Force GRUB installation to the EFI removable media path**.
* **Finish the installation** when prompted.

# Dell Wyse 3040 Hardware Specific

* Install the drivers for the front 3.5 mm audio jack:  
``` shell
sudo apt install firmware-intel-sound
```
* Resolve issues with HSUART DMA hangs on shutdown or restart:  
``` shell
sudo nano /etc/modprobe.d/wyse_blacklist.conf
```
``` shell
blacklist dw_dmac_core
install dw_dmac /bin/true
install dw_dmac_core /bin/true
```
* Reload the systemd modules:  
``` shell
sudo systemctl restart systemd-modules-load.service
```
* Update the `initramfs`:  
``` shell
sudo update-initramfs -u
```
* Reboot to confirm the hang issues are not present:  
``` shell
sudo reboot
```

# Debian Post Install Setup

* Install any missing updates:  
``` shell
sudo apt update && sudo apt upgrade -y
```
* Complete F2FS configuration and quiet boot:  
``` shell
sudo apt install f2fs-tools
sudo nano /etc/defaults/grub
```
Update the following values:
``` shell
GRUB_TIMEOUT=0
GRUB_CMDLINE_LINUX_DEFAULT="quiet loglevel=3 udev.log_level=3 rootflags=atgc splash"
```

``` shell
sudo nano /etc/fstab
```
Update the `/` f2fs options line to include `atgc,gc_merge`, ie.
``` shell
compress_algorithm=zstd:6,compress_chksum,atgc,gc_merge,lazytime
```

``` shell
sudo nano /etc/grub.d/10_linux
```
Modify `quiet_boot="0"` to `quiet_boot="1"`  
Update the GRUB loader:  
``` shell
sudo update-grub
```
* Install dependencies:  
``` shell
sudo apt install git xorg xinit dbus-x11 plymouth plymouth-themes alsa-utils dialog openbox python3-xdg xdg-utils samba cifs-utils curl wsdd2 ufw -y
```
* Allow changes to ALSA:  
``` shell
sudo usermod -a -G audio dosbox
```
* Configure automatic login:  
``` shell
sudo mkdir /etc/systemd/system/getty@tty1.service.d
sudo nano /etc/systemd/system/getty@tty1.service.d/override.conf
``` 
``` shell
[Service]
ExecStart=
ExecStart=-/sbin/agetty --skip-login --nonewline --noissue --autologin dosbox %I $TERM
Type=idle
```
* Disable Message of the day:  
``` shell
touch ~/.hushlogin
```
* Give the **dosbox** account permissions to shutdown and restart without password prompts:  
``` shell
sudo nano /etc/sudoers.d/powerctl
```
``` shell
dosbox ALL=(ALL) NOPASSWD: /sbin/halt, /sbin/poweroff, /sbin/reboot, /sbin/shutdown
```

``` shell
sudo chmod 0440 /etc/sudoers.d/powerctl
sudo visudo -c
```
* Disable GDM from running at boot:  
``` shell
sudo systemctl set-default multi-user
```
* Setup Plymouth:  
``` shell
sudo -i
echo FRAMEBUFFER=y > /etc/initramfs-tools/conf.d/splash
exit
sudo plymouth-set-default-theme -R bgrt
```
**TODO: GRUB is not flicker free in this setup, black screen present during load. [Arch Linux Silent Boot](https://wiki.archlinux.org/title/Silent_boot)**
* Prepare profile for Openbox:  
``` shell
echo 'exec openbox-session' > ~/.xsession
mkdir -p ~/.config/openbox
nano ~/.config/openbox/autostart
```
``` shell
_openapp=`cat "$HOME/._openapp"`
if [ ! -z ${_openapp} ]; then
  $_openapp
  openbox --exit
fi
```
Customize Openbox options:
``` shell
cp /etc/xdg/openbox/rc.xml $HOME/.config/openbox/rc.xml
cat << EOF > /tmp/rc.xml.applications
    <application class="*">
        <fullscreen>yes</fullscreen>
        <iconic>no</iconic>
        <layer>below</layer>
        <decor>no</decor>
        <maximized>true</maximized>
    </application>
EOF
sed -i '/<applications>/r /tmp/rc.xml.applications' $HOME/.config/openbox/rc.xml
rm /tmp/rc.xml.applications
sed -e 's/<keepBorder>yes<\/keepBorder>/<keepBorder>no<\/keepBorder>/g' -i $HOME/.config/openbox/rc.xml
```

# Build and install DOSBox-Staging
These instructions are taken from the [main dosbox-staging Github page](https://github.com/dosbox-staging/dosbox-staging/) and [Build.md](https://github.com/dosbox-staging/dosbox-staging/blob/main/BUILD.md). These pages may have more up to date information, this section is only intended for reference.

## Get the DOSBox sources

Clone the repository:
``` shell
git clone https://github.com/dosbox-staging/dosbox-staging.git ~/dosbox-staging
```

Install the Debian dependencies:
``` shell
sudo apt install ccache build-essential libasound2-dev libatomic1 libpng-dev libsdl2-dev libsdl2-net-dev libopusfile-dev libfluidsynth-dev libslirp-dev libspeexdsp-dev libxi-dev meson -y
```

## Compile and install DOSBox

This example assumes the repository was cloned into `~/dosbox-staging`, adjust any commands to suite your needs.
``` shell
cd ~/dosbox-staging
export CCACHE_COMPRESS=true
export CCACHE_COMPRESSLEVEL=6
export CCACHE_SLOPPINESS="pch_defines,time_macros"
meson setup build
meson compile -C build
cd ./build
sudo meson install
sudo strip /usr/local/bin/dosbox
dosbox -editconf cat >> /dev/null
sed -i "/^fullscreen[[:blank:]]*=/s/=.*/= true/" ~/.config/dosbox/dosbox-staging.conf
sed -i "/^mouse_capture[[:blank:]]*=/s/=.*/= onstart/" ~/.config/dosbox/dosbox-staging.conf
sed -i "/^mouse_middle_release[[:blank:]]*=/s/=.*/= false/" ~/.config/dosbox/dosbox-staging.conf
sed -i "/^mididevice[[:blank:]]*=/s/=.*/= fluidsynth/" ~/.config/dosbox/dosbox-staging.conf
```

# Build and install ScummVM
These instructions are taken from the [ScummVM wiki](https://wiki.scummvm.org/index.php?title=Compiling_ScummVM/GCC). This page may have more up to date information, this section is only intended for reference.

## Get the ScummVM sources

Clone the repository:
``` shell
git clone https://github.com/scummvm/scummvm.git ~/scummvm
```

Install the Debian dependencies:
``` shell
sudo apt install g++ make git nasm libsdl2-dev libsdl2-net-dev liba52-dev libjpeg62-turbo-dev libmpeg2-4-dev libogg-dev libvorbis-dev libflac-dev libmad0-dev libpng-dev libtheora-dev libfaad-dev libfluidsynth-dev libfreetype6-dev zlib1g-dev libfribidi-dev libgif-dev libcurl4-openssl-dev libgtk-3-dev libspeechd-dev libsndio-dev libvpx-dev libmikmod-dev -y
```

## Compile and install ScummVM

This example assumes the repository was cloned into `~/scummvm`, adjust any commands to suite your needs.
``` shell
cd ~/scummvm
CXX=clang++ ./configure
make clean
make -j6
sudo make install
sudo strip /usr/local/bin/scummvm
mkdir -p ~/.config/scummvm
nano ~/.config/scummvm/scummvm.ini
```
``` shell
[scummvm]
gui_browser_native=false
gfx_mode=opengl
fullscreen=true
aspect_ratio=true
```

# Build and install IPXBox
These instructions are taken from the [IPXBox Github](https://github.com/fragglet/ipxbox/blob/master/HOWTO.md). This page may have more up to date information, this section is only intended for reference.  
**TODO: This section is incomplete, I have not run or setup this software.**

## Get the IPXBox sources

Install the Debian dependencies:
``` shell
sudo apt install golang libpcap-dev -y
```

## Compile and install IPXBox

This example assumes the repository was cloned into `~/go`, adjust any commands to suite your needs.
``` shell
mkdir ~/go
cd ~/go
export GOPATH=$HOME/go
go get github.com/fragglet/ipxbox
go build github.com/fragglet/ipxbox
```

# Create the auto-start menu
Normally the system will boot straight into DOSBox, this menu will appear once `exit` is typed at the DOSBox prompt.

A copy of this file can be found here: [menu.sh](../blob/main/scripts/menu.sh)

``` shell
curl -LJO --output-dir ~/ https://github.com/aroenai/wyse-dosbox/raw/main/scripts/menu.sh
chmod +x ~/menu.sh
```
**#**`nano ~/.profile`  
Add the following to the end:
``` shell
# DOSBox menu preparation
if [ $(tty) == "/dev/tty1" ]; then
    # Comment the next line to launch the last opened app instead
    echo dosbox > $HOME/._openapp
    startx -- >/dev/null 2>&1
    ./menu.sh
fi
```

# Samba Configuration
Modify the Samba configuration to allow connectivity from Windows 10/11 and create the Dosbox home folder share.

``` shell
sudo nano /etc/samba/smb.conf
```

Add the following text after `[Global]`:
``` shell
min protocol = SMB2
```

Add the following to the end of the file:
``` shell
[dosbox]
path = /home/dosbox
browsable = yes
valid users = dosbox
read only = no
```
Restart the Samba services, and add the dosbox user to the Samba users list.
``` shell
sudo samba restart
sudo smbpasswd -a dosbox
```

Setup WSDD2 to advertise the Samba shares:
``` shell
sudo nano /etc/ufw/applications.d/wsdd
```

``` shell
[wsdd]
title=Windows Services Discovery Protocol
description=Used to announce Linux Hosts to Win7+ computers while network browsing in their File Managers.
ports=3702/udp|5357/tcp
```
Enable the service:
``` shell
sudo ufw allow wsdd
```

# Wi-Fi Configuration
**TODO: Complete section referencing information in [Debian Wiki WiFi](https://wiki.debian.org/WiFi/HowToUse#IWCtl)**

# Bluetooth Configuration
**TODO: Haven't been able to configure Bluetooth on this hardware using anything other than [RetroPie's setup script](https://github.com/RetroPie/RetroPie-Setup/).**

# Creating Floppy Images
**TODO: Script/menu option, stub section for now...**
``` shell
sudo apt install mtools

# https://www.gnu.org/software/mtools/manual/mtools.html
# 360 KB Floppy
mformat -C -i ~/floppy/imagefile.img -t 40 -h 2 -n 9

# 1.44 MB Floppy
mformat -C -i ~/floppy/imagefile.img -t 80 -h 2 -n 18

mdir -i ~/floppy/imagefile.img
mcopy -i ~/floppy/imagefile.img $file ::/

# Old
dd bs=512 count=2880 if=/dev/zero of=~/floppy/imagefile.img
mkfs.msdos -C ~/floppy/imagefile.img 1440
sudo mkdir /mnt/floppy1
sudo mount -o loop ~/floppy/imagefile.img /mnt/floppy1/
sudo umount /mnt/floppy1/
```

---
[Install Debian on Dell Wyse 3040]: https://wiki.debian.org/InstallingDebianOn/Dell/Wyse%203040
[amd64 netboot image]: https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/
[Install Debian 12 (Bookworm) on an F2FS Partition]: https://howtos.davidsebek.com/debian-f2fs-installer.html
[Arch Linux wiki - F2FS]: https://wiki.archlinux.org/title/F2FS