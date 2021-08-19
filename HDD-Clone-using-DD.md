This procedure will create image files from source drive then write them to second drive partitions therefore a third drive large enough to hold these images is required.
 - Clone the MBR as mbr.img:
```bash
dd if=/dev/sda of=/path/mbr_file.img bs=512 count=1
```
 - Clone partition as p#.img (repeat step for every partition)
```bash
dd if=/dev/sda of=/path/p1.img bs=1024
```
 - Restore the MBR to new disk
```bash
dd if=/path/mbr_file.img of=/dev/sdb bs=512
```
 - Restore Partitions to new disk (repeat step for every partition)
```bash
dd if=/path/p1.img of=/dev/sdb bs=1024
```
 - [Extend LVM](https://blog.stevedong.com/post/how-to-extend-lvm-allocted-pe-with-freee-pe/)
&nbsp;

 - Extend File System (from [link](https://www.redhat.com/sysadmin/resize-lvm-simple))
```bash
xfs_growfs /dev/mapper/cl-root
```