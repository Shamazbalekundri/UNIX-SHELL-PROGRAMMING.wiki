The options can be categorized into two types : 
* ## -l:  
    Lock the whole-disk device by an exclusive flock. This option can be used with one device only (i.e: -l are mutually exclusive). This option is recommended when more fsck instances are executed in the same time. The option is ignored when used for multiple devices or for non-rotating disks.
  * **Syntax:fsck -l dev/sda2/**

* ## -r:
    When checking all filesystems with the -A flag, skip the root filesystem. This is useful in case the root filesystem has already been mounted read-write.
     * **Syntax:fsck -l dev/sda2/**