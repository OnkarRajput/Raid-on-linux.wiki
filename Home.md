Welcome to the Raid-on-linux wiki!

######################## add new drive on Raid5#####################blkid
mdadm --manage /dev/md0 --fail /dev/sdc1                  ### remove faulty hdd from md0
mdadm --manage /dev/md127 --fail /dev/sdc1                 ### remove faulty hdd from md127
mdadm --manage /dev/md0 --add /dev/sdc1                       #### add faulty hdd

mdadmin --assemble --scan
cat /proc/mdstat                         ### check status of raid active/inactive
mdadm --stop /dev/md0                       ### stop md0
cat /proc/mdstat                            ## check rebuild status of attached hdd on md0
watch -n1 cat /proc/mdstat                  ## check rebuild status of attached hdd on md0
mdadm --examine /dev/sdb /dev/sdc /dev/sdd                     ###
mdadmin --assemble --scan
mdadm -A -s --force

mdadm -A /dev/md0
mdadm -E /dev/sd[bcd]1
cat /proc/mdstat
mount /dev/md0                                      ## mount md0 on OS 
mdadm --assemble --force /dev/md0 /dev/sd[bcd]1                  ### add all hdd on md0 forcefully
