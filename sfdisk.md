# sfdisk

list the size of a partition (in 512-byte blocks)

    sfdisk -s /dev/sda1


list all partitions on a device

    sfdisk -l /dev/sda


check partitions on a device for errors

    sfdisk -V /dev/sda


dump the partition table of a device (for backup)

    sfdisk -d /dev/sda > partition_backup.txt


restore a partition table from a backup

    sfdisk /dev/sda < partition_backup.txt

