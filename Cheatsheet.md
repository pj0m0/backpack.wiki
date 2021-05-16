### timezones

```console
cp /usr/share/zoneinfo/CST6CDT /etc/localtime
echo -e "CST6CDT" > /etc/timezone
echo -e "clock=local" > /etc/conf.d/hwclock
```

### setting hostname

```console
echo -e "hostname=\"noteasy\"" > /etc/conf.d/hostname
```

### starting dropbear on a chromebook

```console
shell
sudo enter-chroot -t core
sudo iptables -P INPUT ACCEPT
sudo dropbear -E -F
```