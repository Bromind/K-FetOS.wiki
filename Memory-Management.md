# Memory management

## On arm

## Conventions we respect 

The kernel code should be in the upper part of the memory (i.e.: smallest adresses). It goes from adress 0x0 to MAX_KERNEL. Thus, we use TTBR0 to eventually map kernel addresses, and TTBR1 to map userspace addresses.

## Links & References
Chapter 5, Section 4 in Computer Organization and Design, David A. Patterson and John L. Hennessy, ISBN 978-0-12-374750-1

[See Chapter 6](http://infocenter.arm.com/help/topic/com.arm.doc.ddi0301h/DDI0301H_arm1176jzfs_r0p7_trm.pdf)

[MMU wikipedia](https://en.wikipedia.org/wiki/Memory_management_unit)

[Stack Overflow on Translation Table](http://stackoverflow.com/questions/14460752/linux-kernel-arm-translation-table-base-ttb0-and-ttb1)