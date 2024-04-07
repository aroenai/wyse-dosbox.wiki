# Overview
This project was originally inspired by [Packard Bell Mini], but I didn't like the idea of wasting resources on a full installation of Windows. DOSBox and ScummVM were written for cross platform compatibility, surely this should be possible on a barebones Linux install! Unfortunately, finding information on this topic yielded guides that were either missing information or make less than secure changes to the underlying OS.

## Debian Installation

Fortunately, the Dell Wyse 3040 thin client I'm targeting is already listed as supported hardware on Debian's wiki but in my case I'll be booting from an external USB flash drive for a bit more flexibility than the internal 16 GB internal eMMC storage. I'm using the Debian 12 ("Bookwork") 12.5.0 stable release [amd64 netboot image].

These steps will be a combination of [Install Debian on Dell Wyse 3040], [Install Debian 12 (Bookworm) on an F2FS Partition], and [Arch Linux wiki - F2FS].

Boot the Debian installer and choose **Advanced Options** -> **Expert Install** from the boot menu.

The **Expert Install** mode will pause at each step to allow for manual changes, we'll be taking advantage of this for 2 important steps: formatting the root (`/`) partition as F2FS which is not normally supported by the Debian installer, and forcing the Grub installer to install to the EFI removable media path.

* Complete the installation steps for **Choose language**, **Configure the keyboard**, and **Detect and mount installation media**.
* For the next step (**Load installer components from installation media**), move the cursor to `f2fs-modules` and press space to select the module for loading.
* Proceed through the additional installation steps. *Domain name* can be kept blank, for **Allow login as root** select **No** under **Set up users and password** so proper `Sudo` permissions are configured. This guide assumes the user account name is **dosbox**.
* For the **Partition disks** step, select **Guided - use entire disk**, proceed and choose **All files in one partition (recommended for new users)**, but don't write the changes to disk yet.
* Select the `/` partition formatted as ext4 and choose **Delete the partition**
* Select the *FREE SPACE* from the space that was just cleared and **Create a new partition** with a size of **512 MB** at the beginning of the space. Choose **Ext4** with the mount point set to `/boot`. Choose **Done setting up the partition** when complete
* Select the *FREE SPACE* option again and **Create a new partition**. Leave the default size option, or type **max** to fill the remaining space, all other defaults may be kept but the mount point should remain `/` (root). Choose **Done setting up the partition** when complete
* Select **Finish partitioning and write changes to disk**, choose **Yes** to confirm
* Choose **Execute a shell** from the main menu
* Execute **#**`df -hT` and make note of all 3 mount point paths for `/target`, `/target/boot`, and `/target/boot/efi`  
*(Easiest to take a photo for later reference)*
* Unmount the 2 nested mount points in order, ie.  
**#**`umount /target/boot/efi`  
**#**`umount /target/boot`
* Backup the contents of the `/` partition to the Debian installer's tmpfs for later restore (it's only about 44 KB of data)  
**#**`cp -a /target /target-copy`
* Unmount the original `/target` mount point (the `/` partition)  
**#**`umount /target`
* Install the `f2fs-utils-udeb` package for access to `mkfs.f2fs` from the Debian installer  
**#**`anna-install f2fs-utils-udeb`
* Format the `/` partition as F2FS (substitute `/dev/sdxY` with the identifier for `/target` noted previously):  
**#**`mkfs.f2fs -f -O extra_attr,inode_checksum,sb_checksum,compression /dev/sdxY`
* Mount the new F2FS partition as `/target`  
**#**`mount -t f2fs -o compress_algorithm=zstd:6,compress_chksum,lazytime /dev/sdxY /target`
<br><br>If the `f2fs-modules` component was not loaded previously, this command will fail. Fix it with:  
**#**`anna-install f2fs-modules`  
**#**`depmod`  
**#**`modprobe f2fs`
* Restore the previous backup of `/target` (note the period is important!):  
**#**`cp -a /target-copy/. /target`
* Update the contents of `/etc/fstab` to mount the partition's new UUID:  
**#**`nano /target/etc/fstab`
<br><br>Replace the previous UUID with temporary text (ie. `UUID=newuuid` )  
Replace the previous partition type with f2fs (ie. `ext4` -> `f2fs` )  
Replace the previous partition options (`errors=remount-ro`) with `rw,compress_algorithm=zstd:6,compress_chksum,lazytime`
<br><br>An example line may look like:  
`UUID=newuuid    /    f2fs    rw,compress_algorithm=zstd:6,compress_chksum,lazytime    0    1`  
Save the file with **Ctrl-O** and close with **Ctrl-X**
* Replace the temporary `UUID=` entry with the new partition value:  
**#**`sed -i "s/newuuid/$(blkid -s UUID -o value /dev/sdxY)/" /target/etc/fstab`
* Validate the new value was written:  
**#**`cat /target/etc/fstab`

---
[Packard Bell Mini]: https://molten.pw/packard.htm
[Install Debian on Dell Wyse 3040]: https://wiki.debian.org/InstallingDebianOn/Dell/Wyse%203040
[amd64 netboot image]: https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/
[Install Debian 12 (Bookworm) on an F2FS Partition]: https://howtos.davidsebek.com/debian-f2fs-installer.html
[Arch Linux wiki - F2FS]: https://wiki.archlinux.org/title/F2FS