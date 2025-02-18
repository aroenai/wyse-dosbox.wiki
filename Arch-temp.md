<div align="center">

[![Author](https://img.shields.io/badge/Author-Aroenai-blue)](https://github.com/aroenai)

</div>

# Arch Install
## Download Arch Image
1. https://archlinux.org/download/
2. https://etcher.balena.io/
3. https://wiki.archlinux.org/title/Netboot#Boot_from_a_USB_flash_drive<br>
   If not done yet, create a [partition table](https://wiki.archlinux.org/title/Partition_table) on `/dev/sdX` and a [partition](https://wiki.archlinux.org/title/Partition) (`/dev/sdXn`) on the device.<br>
   <d1><dd>
   <pre>
   # mkfs.fat -F 32 /dev/sdXn
   # mount /dev/sdXn /mnt
   # mkdir /mnt/EFI /mnt/EFI/BOOT
   # cp pxe-arch.efi /mnt/EFI/BOOT/BOOTx64.EFI
   # umount /mnt
   </pre>
   </dd></d1>

## Synchronize packages
1. Ethernet `ip link`
2. WiFi `iwctl`
   <d1><dd>
   <pre>
   # iwctl
   [iwd]# station wlan0 get-networks
   [iwd]# station wlan0 connect &lt;Name of WiFi access point&gt;
   [iwd]# exit
   </pre>
   </dd></d1>
2. Verify connectivity
   <d1><dd>
   <pre>
   # ping -c 5 archlinux.org
   # timedatectl

   <i>; If not synchronized</i>
   # timedatectl set-ntp true
   <i>; Or</i>
   # systemctl enable systemd-timesyncd.service
   </pre>
   </dd></d1>
3. Update packages
   <d1><dd>
   <pre>
   # pacman -Syy
   </pre>
   </dd></d1>

## Disk setup
1. List the disks with `fdisk -l`
2. Partition the disk
   <d1><dd>
   <pre>
   <i>; Substitute the device name, ie. "sdb"</i>
   # fdisk /dev/<i>disk_to_partition</i>

   <i>; Create a GPT partition table</i>
   Command (m for help): <b>g</b>

   <i>; Create a new EFI partition</i>
   Command (m for help): <b>n</b>
   Partition number (1-128, default 1): <b>&lt;ENTER&crarr;&gt;</b>
   First sector (..., default 2048): <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;&nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>+100M</b>
   &nbsp;&nbsp;<i>; Change the partition type to uefi</i>
   Command (m for help): <b>t</b>
   Partition number (1, default 1): <b>1</b>
   Partion type or alias (type L to list all): <b>uefi</b>

   <i>; Create a new XBOOTLDR partition</i>
   Command (m for help): <b>n</b>
   Partition number (2-128, default 2): <b>&lt;ENTER&crarr;&gt;</b>
   First sector (..., default ...): <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;&nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>+1G</b>
   &nbsp;&nbsp;<i>; Change the partition type to xbootldr</i>
   Command (m for help): <b>t</b>
   Partition number (1-2, default 2): <b>2</b>
   Partion type or alias (type L to list all): <b>xbootldr</b>

   <i>; Create a new SWAP partition</i>
   Command (m for help): <b>n</b>
   Partition number (3-128, default 3): <b>&lt;ENTER&crarr;&gt;</b>
   First sector (..., default ...): <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;&nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>+4G</b>
   &nbsp;&nbsp;<i>; Change the partition type to swap</i>
   Command (m for help): <b>t</b>
   Partition number (1-3, default 3): <b>3</b>
   Partion type or alias (type L to list all): <b>swap</b>

   <i>; Setup the Root partition</i>
   Command (m for help): <b>n</b>
   Partition number (4-128, default 4): <b>&lt;ENTER&crarr;&gt;</b>
   First sector (..., default ...): <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;&nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>+30G</b>
   &nbsp;&nbsp;<i>; Change the partition type to Linux root (x86-64)</i>
   Command (m for help): <b>t</b>
   Partition number (1-4, default 4): <b>4</b>
   &nbsp;&nbsp;<i>; Linux root value may change, L to list all, scroll with arrow keys, q to exit list
   Partion type or alias (type L to list all): <b>23</b>

   <i>; Setup the Home partition</i>
   Command (m for help): <b>n</b>
   Partition number (5-128, default 5): <b>&lt;ENTER&crarr;&gt;</b>
   First sector (..., default ...): <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;&nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;&nbsp;<i>; Change the partition type to Home</i>
   Command (m for help): <b>t</b>
   Partition number (1-5, default 5): <b>5</b>
   Partion type or alias (type L to list all): <b>home</b>

   <i>; Preview the changes to write to the disk, verify all partitions are present and the correct type</i>
   Command (m for help): <b>p</b>

   <i>; Write the changes to disk</i>
   Command (m for help): <b>w</b>
   </pre>
   </dd></d1>
3. Format partitions
   <d1><dd>
   <pre>
   <i>; Verify the partition device names</i>
   # fdisk -l

   ; Assuming you followed the order above with /dev/sdb:
   ; EFI System    - sdb1
   ; Extended Boot - sdb2
   ; Swap          - sdb3
   ; Root          - sdb4
   ; Home          - sdb5

   # mkfs.fat -F 32 -n "ESP" /dev/<i>sdb1</i>

   # mkfs.ext4 -L "XBOOTLDR" -O fast_commit /dev/<i>sdb2</i>

   # mkswap -L "Swap" /dev/<i>sdb3</i>

   # mkfs.ext4 -L "Arch" -O fast_commit /dev/<i>sdb4</i>

   # mkfs.ext4 -L "Home" -O fast_commit,casefold /dev/<i>sdb5</i>
   </pre>
   </dd></d1>
4. Mount partitions
   <d1><dd>
   <pre>
   <i>; Enable the swap partition</i>
   # swapon /dev/<i>sdb3</i>

   <i>; Mount the root partition</i>
   # mount /dev/<i>sdb4</i> /mnt

   <i>; Mount the EFI and extended boot loader partitions</i>
   # mount --mkdir /dev/<i>sdb1</i> /mnt/efi
   # mount --mkdir /dev/<i>sdb2</i> /mnt/boot

   <i>; Mount the home partition</i>
   # mount --mkdir /dev/<i>sdb5</i> /mnt/home
   </pre>
   </dd></d1>

## Base system setup
1. Install the base packages
   <d1><dd>
   <pre>
   # pacstrap -K /mnt base base-devel linux linux-firmware sof-firmware sudo nano
   # genfstab -U /mnt >> /mnt/etc/fstab
   </pre>
   </dd></d1>
2. Configure the new system
   <d1><dd>
   <pre>
   # arch-chroot /mnt

   # timedatectl list-timezones | grep "<i><b>region</b></i>"
   # ln -sf /usr/share/zoneinfo/<i><b>Region</b></i>/<i><b>City</b></i> /etc/localtime
   # hwclock --systohc

   # cat /etc/locale.gen | grep "<i><b>en_US</b></i>"
   # sed -i "/<i><b>en_US.UTF-8</b></i>/s/^#//g" /etc/locale.gen
   # locale-gen
   # echo "LANG=<i><b>en_US.UTF-8</b></i>" > /etc/locale.conf

   # echo "<i><b>yourhostname</b></i>" > /etc/hostname
   # echo -e "  127.0.0.1 localhost\n  ::1       localhost\n  127.0.1.1 $(cat /etc/hostname)" >> /etc/hosts
   # cat /etc/hosts

   # useradd -m -G wheel -s /bin/bash <i><b>arch</b></i>
   # passwd <i><b>arch</b></i>
   # EDITOR=nano visudo
   ; uncomment the "%wheel ALL=(ALL:ALL) ALL" line
   </pre>
   </dd></d1>
3. Install systemd-boot
   <d1><dd>
   <pre>
   ; Install EFI drivers and file system utilities for FAT, exFAT, and ext4
   # pacman -S efifs dosfstools exfatprogs e2fsprogs

   ; Install the systemd-boot EFI loader
   # bootctl --esp-path=/efi --boot-path=/boot install

   # mkdir /efi/EFI/systemd/drivers
   ; Only ext2_x64.efi needed?
   # cp /usr/lib/efifs-x64/* /efi/EFI/systemd/drivers/

   ; Add an entry for Arch Linux on the Extended Boot partition so we can specify Kernel parameters
   # cp /usr/share/systemd/bootctl/arch.conf /boot/loader/entries/arch.conf

   ; Replace sample text with the UUID for the Root volume to make it bootable, substitute sdb4 for your partition
   # sed -i "s/PARTUUID=XXXX/UUID=$(blkid -s UUID -o value /dev/<i>sdb4</i>)/" /boot/loader/entries/arch.conf
   # sed -i "/rootfstype=/s/XXXX/ext4/" /boot/loader/entries/arch.conf

   # nano /boot/loader/entries/arch.conf
   ; add rw quiet splash to the end of options

   ; Is this needed?
   # mkinitcpio -P

   # pacman -S dhcpcd networkmanager resolvconf
   # systemctl enable dhcpcd
   # systemctl enable NetworkManager
   # systemctl enable systemd-resolved

   # exit
   # umount -R /mnt
   # reboot
   </pre>
   </dd></d1>

---
[Arch Linux Install Guide]: https://github.com/silentz/arch-linux-install-guide/blob/main/README.md
[Modern Arch linux installation guide]: https://gist.github.com/mjkstra/96ce7a5689d753e7a6bdd92cdc169bae
[Paru]: https://github.com/morganamilo/paru