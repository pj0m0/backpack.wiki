### stop array
```console
mdadm -S /dev/md0
```

### remove disks from array
```console
mdadm /dev/md0 -r /dev/sda1
mdadm /dev/md0 -r /dev/sdb1
mdadm /dev/md0 -r /dev/sdc1
```

### wipe filesystem info
```console
dd if=/dev/zero of=/dev/sda bs=1M count=1024
dd if=/dev/zero of=/dev/sdb bs=1M count=1024
dd if=/dev/zero of=/dev/sdc bs=1M count=1024

mdadm --zero-superblock /dev/sda
mdadm --zero-superblock /dev/sdb
mdadm --zero-superblock /dev/sdc
```

### create array
```console
mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sda1 /dev/sdb1 /dev/sdc1

mdadm --create --assume-clean --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sda1 /dev/sdb1 /dev/sdc1
```

### convert raid5 to raid6
```console
mdadm --add /dev/md0 /dev/sdd1
mdadm --add /dev/md0 /dev/sde1
mdadm --grow /dev/md0 --level=6 --raid-devices=5 --backup-file=/root/raid5backup
```

### assemble raid
```console
mdadm --assemble /dev/md0 /dev/sda1 /dev/sdb1 /dev/sdc1 /dev/sde1 /dev/sdf1
```

### check raid status
```console
cat /proc/mdstat
```
```console
mdadm --detail /dev/md0
```