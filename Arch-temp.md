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
1. WiFi `iwctl`
   <d1><dd>
   <pre>
   # iwctl
   [iwd]# station wlan0 get-networks
   [iwd]# station wlan0 connect &lt;Name of WiFi access point&gt;
   [iwd]# exit
   # ping 8.8.8.8
   </pre>
   </dd></d1>
2. Update packages
   <d1><dd>
   <pre>
   # pacman -Syy
   </pre>
   </dd></d1>

---
[Arch Linux Install Guide]: https://github.com/silentz/arch-linux-install-guide/blob/main/README.md
[Modern Arch linux installation guide]: https://gist.github.com/mjkstra/96ce7a5689d753e7a6bdd92cdc169bae