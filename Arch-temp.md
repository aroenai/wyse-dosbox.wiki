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
   &nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>+100M</b>

   <i>; Create a new XBOOTLDR partition</i>
   Command (m for help): <b>n</b>
   Partition number (1-128, default 2): <b>&lt;ENTER&crarr;&gt;</b>
   First sector (..., default ...): <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>+1G</b>

   <i>; Create a new SWAP partition</i>
   Command (m for help): <b>n</b>
   Partition number (1-128, default 3): <b>&lt;ENTER&crarr;&gt;</b>
   First sector (..., default ...): <b>&lt;ENTER&crarr;&gt;</b>
   &nbsp;<i>; Specify the size of the partition, use + notation and unit size (ie. K,M,G,T,P)
   Last sector ...: <b>+4G</b>

   <i>; Specify the partition types</i>
   Command (m for help): <b>t</b>
   Partition number (1-3, default 1): <b>1</b>
   Partion type or alias (type L to list all): <b>uefi</b>

   Command (m for help): <b>t</b>
   Partition number (1-3, default 2): <b>2</b>
   Partion type or alias (type L to list all): <b>xbootldr</b>

   Command (m for help): <b>t</b>
   Partition number (1-3, default 3): <b>3</b>
   Partion type or alias (type L to list all): <b>swap</b>
   </pre>
   </dd></d1>

---
[Arch Linux Install Guide]: https://github.com/silentz/arch-linux-install-guide/blob/main/README.md
[Modern Arch linux installation guide]: https://gist.github.com/mjkstra/96ce7a5689d753e7a6bdd92cdc169bae