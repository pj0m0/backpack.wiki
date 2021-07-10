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

### mount drives for chroot examples
```console
mkswap /dev/nvme1n1p3
swapon /dev/nvme1n1p3
mkdir -p /mnt/1g4
mount /dev/nvme1n1p4 /mnt/1g4
mkdir -p /mnt/1g4/boot
mount /dev/nvme1n1p2 /mnt/1g4/boot
cd /mnt/1g4
```
```console
mkdir -p /mnt/1g4
mount /dev/sda3 /mnt/1g4
mkdir -p /mnt/1g4/boot
mount /dev/sda1 /mnt/1g4/boot
mkswap /dev/sda2
swapon /dev/sda2
cd /mnt/1g4
```

### rebuild all packages
```console
esync
emerge --keep-going -uDNv world
rm -rf /var/cache/packages/*
rm -rf /var/tmp/portage/*
clear
sync; echo 3 > /proc/sys/vm/drop_caches
emerge --keep-going -ueDNv world
```

### chroot examples
```console
cd /mnt/1g4
cp -L /etc/resolv.conf /mnt/1g4/etc/
mount -t proc proc /mnt/1g4/proc
mount --rbind /sys /mnt/1g4/sys
mount --make-rslave /mnt/1g4/sys
mount --rbind /dev /mnt/1g4/dev
mount --make-rslave /mnt/1g4/dev
mount -t tmpfs -o nosuid,nodev,noexec shm /dev/shm
chmod 1777 /dev/shm
chroot /mnt/1g4 /usr/bin/bash
source /etc/profile
export PS1="(chroot) $PS1"
```
```console
mkdir -p /mnt/1g4_musl
cd /mnt/1g4_musl
cp -L /etc/resolv.conf /mnt/1g4_musl/etc/
mount -t proc proc /mnt/1g4_musl/proc
mount --rbind /sys /mnt/1g4_musl/sys
mount --make-rslave /mnt/1g4_musl/sys
mount --rbind /dev /mnt/1g4_musl/dev
mount --make-rslave /mnt/1g4_musl/dev
mount -t tmpfs -o nosuid,nodev,noexec shm /dev/shm
chmod 1777 /dev/shm
chroot /mnt/1g4_musl /usr/bin/bash
source /etc/profile
export PS1="(chroot) $PS1"
```

### bootstrap gnu
```console
cd ~
git clone https://github.com/coreutils/gnulib.git
git clone https://github.com/coreutils/coreutils.git
(cd ~/gnulib && git remote update )
( cd ~/coreutils && git remote update )
( cd ~/coreutils && rm -rf gnulib )
( cd ~/coreutils && ln -s ../gnulib gnulib )
( cd ~/coreutils && ./bootstrap )
mkdir -p ~/newdir && tar -hcf - ~/coreutils | tar -xf - -C ~/newdir
( cd ~/newdir/coreutils && find . -name *~ -delete )
( cd ~/newdir/coreutils && rm -rf .git gnulib autom4te.cache )
( cd ~/newdir/coreutils && find . -name *.git -delete )
```

### Fresh kernel compile/install
```console
mount /boot
rm /boot/*
rm -rf /lib/modules/*
make clean && make prepare && make -j8 && make install

make clean && make prepare && make -j8 && make modules_install && make install

mkdir -p /boot/grub/ && grub-mkconfig -o /boot/grub/grub.cfg

grub-install /dev/sda

grub-install --target=x86_64-efi --efi-directory=/boot --removable

sed -i 's/5.2.11/5.2.13/g' /boot/grub/grub.cfg

emerge nvidia-drivers
```

### force setup git repo
```console
git init
git add .
git remote add origin https://gitlab.com/pjo/backpack.git
git commit -m init
git push -u origin master -f
```

### clone binutils-gdb
```console
mkdir -p ~/tmp
rm -rf ~/tmp/binutils-gdb.git
cd ~/tmp
git clone --mirror git://sourceware.org/git/binutils-gdb.git
cd binutils-gdb.git
git push --mirror https://github.com/1g4-linux/binutils-gdb.git
```

### setup git config locally
```console
git config --global user.name "bob"
git config --global user.email "bob@bob.bob"
git config --global transfer.fsckobjects true
git config --global fetch.fsckobjects true
git config --global commit.gpgsign true
git config --global user.signingkey bob@bob.bob
```

### recursively move video files to central location
```console
mkdir -p /mnt/md/video_scratchspace && find . -type f -name '*.mp4' -exec mv -i {} /mnt/md/video_scratchspace \; && find . -type f -name '*.mkv' -exec mv -i {} /mnt/md/video_scratchspace \; && find . -type f -name '*.avi' -exec mv -i {} /mnt/md/video_scratchspace \;

```
