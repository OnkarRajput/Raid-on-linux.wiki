# blkid

===============remove faulty hdd from md0
# mdadm --manage /dev/md0 --fail /dev/sdc1 

=== remove faulty hdd from md127                 
# mdadm --manage /dev/md127 --fail /dev/sdc1 

=== add faulty hdd                
# mdadm --manage /dev/md0 --add /dev/sdc1                       

# mdadmin --assemble --scan
                       

== stop md0
# mdadm --stop /dev/md0                       
                         

== check rebuild status of attached hdd on md0
# watch -n1 cat /proc/mdstat                  
# mdadm --examine /dev/sdb /dev/sdc /dev/sdd                  
# mdadmin --assemble --scan
# mdadm -A -s --force

# mdadm -A /dev/md0
# mdadm -E /dev/sd[bcd]1
# cat /proc/mdstat

== mount md0 on OS 
# mount /dev/md0                                      

====== add all hdd on md0 forcefully
# mdadm --assemble --force /dev/md0 /dev/sd[bcd]1                 


===Verifying Configuration
# cat /proc/mdstat 

===To get detailed information
# mdadm --detail /dev/md0

===Stop/Start(assemble) and remove RAID array
# mdadm --stop /dev/md0
# mdadm --remove /dev/md0

===To start (assemble) a stopped array
# mdadm --asemble /dev/md0

===Managing devices in array==

====adding a device
To add a new device to the array :

# mdadm --add /dev/md0 /dev/sdd

===removing a device
We can fail a device (-f) from an array and then remove (-r) it:

# mdadm --manage /dev/md0 -f /dev/sdd
# mdadm --manage /dev/mdadm -r /dev/sdd

================================================================
==Replacing a Failed Mirror Disk in a Software RAID Array (mdadm)
================================================================

The post describes the steps to replace a mirror disk in a software 
RAID array. In this example, we have used /dev/sda1 as the known 
good partition, and /dev/sdb1 as the suspect or failing partition.
Before proceeding, it is recommended to backup the original disk.
Before removing raid disks, please make sure you run the 
following command to write all disk caches to the disk:

# sync

==Mark the disk as failed
# mdadm --manage /dev/md0 --fail /dev/sdb1

==To verify that the disk is failed, check /proc/mdstat:


# cat /proc/mdstat
Personalities : [linear] [multipath] [raid0] [raid1] 
[raid5] [raid4] [raid6] [raid10]

md0 : active raid1 sda1[0] sdb1[2](F)
      976773168 blocks [2/1] [U_]

md1 : active raid1 sda2[0] sdb2[1]
      976773168 blocks [2/2] [UU]

Failed disk will be marked as “(F)”.

== Remove the disk by mdadm
# mdadm --manage /dev/md0 --remove /dev/sdb1

== Replace the disk
Replace the faulty disk with new one

== Copy the partition table to the new disk
Copy the partition table to the new disk (Caution: 
This sfdisk command will replace the entire partition 
table on the target disk with that of the source disk 
– use an alternative command if you need to preserve 
other partition information):

# sfdisk -d /dev/sda | sfdisk /dev/sdb

== Create mirror
Create the mirror of the disk:

# mdadm --manage /dev/md0 --add /dev/sdb1

==Verify
To test the setup, enter the below command:

# /sbin/mdadm --detail /dev/md0

The following command will show the current progress of the recovery of the mirror disk:

# cat /proc/mdstat

https://www.thegeekdiary.com/redhat-centos-managing-software-raid-with-mdadm/