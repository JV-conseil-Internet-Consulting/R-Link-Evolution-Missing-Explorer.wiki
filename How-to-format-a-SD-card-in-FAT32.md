First look at the partition table by running this command:

```bash
diskutil list
```

You should see something like this:

```bash
/dev/disk0 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *121.3 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:                 Apple_APFS Container disk2         121.1 GB   disk0s2

...

/dev/disk3 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *8.0 GB     disk3
   1:                 DOS_FAT_32 TOMTOM                  8.0 GB     disk3s1
```

The partition we want to format is `/dev/disk3`.

To format `/dev/disk3` to an MBR-formatted FAT32 partition, run this command:

```bash
sudo diskutil eraseDisk FAT32 TOMTOM MBRFormat /dev/disk3
```

* *`TOMTOM`* is the name you want to give to the disk, it should be UPPERCASE otherwise it may fail.

* *`MBRFormat`* is a generic format recognize on MacOS & Linux.
