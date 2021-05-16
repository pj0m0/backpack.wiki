### timezones
```console
cp /usr/share/zoneinfo/CST6CDT /etc/localtime
echo -e "CST6CDT" > /etc/timezone
echo -e "clock=local" > /etc/conf.d/hwclock
```

### setting hostname
```console
echo -e "hostname=\"myhostname\"" > /etc/conf.d/hostname
```

### starting dropbear on a chromebook
```console
shell
sudo enter-chroot -t core
sudo iptables -P INPUT ACCEPT
sudo dropbear -E -F
```

### systemd sshd.socket on custom port
```console
systemctl disable sshd.socket
systemctl disable sshd.service
rm /etc/systemd/system/sockets.target.wants/sshd.socket
cp /usr/lib/systemd/system/sshd.socket /etc/systemd/system/sshd.socket
chmod 664 /etc/systemd/system/sshd.socket
nano /etc/systemd/system/sshd.socket
```
```console
systemctl enable sshd.socket
```

### remove duplicate lines from text file using pv, parallel, and perl
```console
cat input.file | pv | parallel --pipe --keep-order --block 100M -j4 -q perl -ne 'use Digest::MD5 qw(md5_base64); print unless $seen{md5_base64($_)}++' > output.file
```

### download mp3 from youtube
```console
youtube-dl --extract-audio --audio-format mp3 URL
mount sshfs
```

### mount sshfs
```console
sshfs bob@127.0.0.1:/home/bob ~/tbox -C -p 5555
```

### add arm64 binfmt for qemu
```console
echo ':aarch64:M::\x7fELF\x02\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\xb7:\xff\xff\xff\xff\xff\xff\xff\xfc\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff:/usr/local/bin/qemu-aarch64-wrapper:' > /proc/sys/fs/binfmt_misc/register
```

### systemd-nspawn examples
```console
systemd-nspawn -M amd64 -b -D . --bind /var/cache/distfiles --bind /var/db/repos --capability="CAP_SYS_TIME"
systemd-nspawn -M nspawn -b -D . --bind-ro /usr
```

### recursively move video files to central location
```console
mkdir -p ~/sort && find . -type f -name '*.mp4' -exec mv -i {} ~/sort \; && find . -type f -name '*.mkv' -exec mv -i {} ~/sort \; && find . -type f -name '*.avi' -exec mv -i {} ~/sort \;
```

### Set locale to utf
```console
locale-gen
localedef -v -c -i en_US -f UTF-8 en_US.UTF-8
localectl set-locale "en_US.UTF-8"
env-update && source /etc/profile
```
### Update Toolchain
```console
emerge --oneshot binutils
emerge --oneshot gcc
emerge --oneshot libtool
emerge --oneshot glibc
emerge --oneshot sys-kernel/linux-headers
env-update && source /etc/profile
```

### Kernel config backup and source directory blowout
```console
cp /usr/src/linux/.config ~/kernel.config
rm -rf /usr/src/*
emerge --oneshot stable-sources
eselect kernel set 1
cp ~/kernel.config /usr/src/linux/.config
```
