# Cheatsheet

### starting dropbear on a chromebook

```console
shell
sudo enter-chroot -t core
sudo iptables -P INPUT ACCEPT
sudo dropbear -E -F
```