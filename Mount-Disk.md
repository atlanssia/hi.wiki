# List the disks
```
fdisk -l
```
This will display all disks, ex. `/dev/xvda1` and `/dev/xvda2` and more other names.

# Create partition
```
HostName:/ # fdisk /dev/xvde

Device contains neither a valid DOS partition table, nor Sun, SGI or OSF disklabel
Building a new DOS disklabel with disk identifier 0xce619f15.
Changes will remain in memory only, until you decide to write them.
After that, of course, the previous content won't be recoverable.

Warning: invalid flag 0x0000 of partition table 4 will be corrected by w(rite)

Command (m for help): m
Command action
   a   toggle a bootable flag
   b   edit bsd disklabel
   c   toggle the dos compatibility flag
   d   delete a partition
   l   list known partition types
   m   print this menu
   n   add a new partition
   o   create a new empty DOS partition table
   p   print the partition table
   q   quit without saving changes
   s   create a new empty Sun disklabel
   t   change a partition's system id
   u   change display/entry units
   v   verify the partition table
   w   write table to disk and exit
   x   extra functionality (experts only)
```
In this case the disk named `/dev/xvde` witch displayed in the `fdisk -l` command.
```
Command (m for help): n
Command action
   e   extended
   p   primary partition (1-4)
e
```
```
Command (m for help): n
Command action
   l   logical (5 or over)
   p   primary partition (1-4)
l
```
```
Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
```
```
HostName:/ # fdisk -l

......

    Device Boot      Start         End      Blocks   Id  System
/dev/xvde1            2048   335544319   167771136    5  Extended
/dev/xvde5            4096   335544319   167770112   83  Linux
```
# Format the new partition
```
mkfs.ext3 /dev/xvde5
```
# Mount it
```
mkdir /opt
```
```
vi /etc/fstab
```
Add this line at the bottom:
```
/dev/xvde5   /opt   ext3   defaults  0 0
```
The last step:
```
mount -a
```