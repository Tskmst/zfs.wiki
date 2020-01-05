Original Documentation and all credit goes to:
* [Ubuntu 18.04 Root on ZFS](https://github.com/zfsonlinux/zfs/wiki/Ubuntu-18.04-Root-on-ZFS)
* [Installing Ubuntu on a ZFS root, with encryption and mirroring](https://saveriomiroddi.github.io/Installing-Ubuntu-on-a-ZFS-root-with-encryption-and-mirroring/)

### Step 1. Downloading the ISO
***
1.1 [Download Ubuntu 18.04 64bit Desktop ISO](https://ubuntu.com/download/desktop)

1.2 Create a bootable USB using [Rufus](https://rufus.ie/) (You need at least a 3GB USB)

### Step 2. Booting using UEFI
***
2.1 Boot into the system using UEFI with the USB you just created.

2.2 At GRUB, Select Try Ubuntu.

Once you boot into the system, one of the ways you can check if EFI is enabled run in terminal:

`ls -l /sys/firmware/efi`

if you see content, you are set and good to go.

### Step 3. Prepare The Install Environment
***
3.1 (Optional but highly recommended): Install and start OpenSSH server in the Live CD environment.

Set ubuntu user password to login through SSH:

`passwd`

Install OpenSSH Server:

`sudo apt install --yes openssh-server`

Hint: You can find your IP address with `ip addr show scope global | grep inet`. Then, from your main machine, connect with ssh ubuntu@IP.

3.2 Setup and update the repositories:

`sudo apt-add-repository universe`

`sudo apt update`

3.3 Become root:

`sudo -i`

3.4 Install ZFS in the Live CD environment:

`apt install --yes debootstrap gdisk zfs-initramfs`

### Step 4. Disk Formatting (Two disks)
***
4.1 Grab disk information by running:

`ls -la /dev/disk/by-id`

4.2 If you are re-using a disk, clear them:

If the disk was previously used in an MD array, zero the superblock:

`apt install --yes mdadm`

`mdadm --zero-superblock --force /dev/disk/by-id/scsi-SATA_disk1`

`mdadm --zero-superblock --force /dev/disk/by-id/scsi-SATA_disk2`

Clear the partition table:

`sgdisk --zap-all /dev/disk/by-id/scsi-SATA_disk1`

`sgdisk --zap-all /dev/disk/by-id/scsi-SATA_disk2`

4.3 Partition your disks:
Run this if you need legacy (BIOS) booting:

`sgdisk -a1 -n1:24K:+1000K -t1:EF02 /dev/disk/by-id/scsi-SATA_disk1`

`sgdisk -a1 -n1:24K:+1000K -t1:EF02 /dev/disk/by-id/scsi-SATA_disk2`

Run this for UEFI booting:

`sgdisk     -n2:1M:+512M   -t2:EF00 /dev/disk/by-id/scsi-SATA_disk1`

`sgdisk     -n2:1M:+512M   -t2:EF00 /dev/disk/by-id/scsi-SATA_disk2`

### Step 5. Create you rpool and bpool
***
Run this for the boot pool:

`zpool create -o ashift=12 -d \`
      `-o feature@async_destroy=enabled \`
      `-o feature@bookmarks=enabled \`
      `-o feature@embedded_data=enabled \`
      `-o feature@empty_bpobj=enabled \`
      `-o feature@enabled_txg=enabled \`
      `-o feature@extensible_dataset=enabled \`
      `-o feature@filesystem_limits=enabled \`
      `-o feature@hole_birth=enabled \`
      `-o feature@large_blocks=enabled \`
      `-o feature@lz4_compress=enabled \`
      `-o feature@spacemap_histogram=enabled \`
      `-o feature@userobj_accounting=enabled \`
      `-O acltype=posixacl -O compression=lz4 -O devices=off \`
      `-O normalization=formD -O relatime=on -O xattr=sa \`
      `-O mountpoint=/ -R /mnt \`
      `bpool mirror /dev/disk/by-id/scsi-SATA_disk1-part3 /dev/disk/by-id/scsi-SATA_disk2-part3`

Create the root pool:

`zpool create -o ashift=12 \`
      `-O acltype=posixacl -O compression=lz4 \`
      `-O dnodesize=auto -O normalization=formD -O relatime=on -O xattr=sa \`
      `-O mountpoint=/ -R /mnt \`
      `rpool mirror /dev/disk/by-id/scsi-SATA_disk1-part4 /dev/disk/by-id/scsi-SATA_disk1-part4`



`TEST`