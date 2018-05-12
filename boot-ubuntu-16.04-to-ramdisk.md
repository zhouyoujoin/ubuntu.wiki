I want to boot the ubuntu 16.04 from remote host to local ramdisk, since my booting device have none hard disk. Before this I already have the necessary files: kernel, initrd images, squashfs for ubuntu 16.04.

There are many ways to boot linux with kernel and initramfs, so all i need is to mount squashfs in a property way.

I assumpte that the squashfs can be treated like '/dev/sda1', in normal hard disk installation, the '/dev/sda1' is the root directory for ubuntu 16.04, this time I will using the squashfs like '/dev/sda1':

Step 1: make the squashfs a fake device like '/dev/sda1', first unzip the initrd.gz to directory 'initrd-root', and then move the squashfs into '/initrd-root/ramdev/sqram'.

Step 2: remake initrd.gz from 'initrd-root'.

Step 3: when booting from kernel and initrd.gz, pass the 'root=/ramdev/sqram' option to boot arguments.
