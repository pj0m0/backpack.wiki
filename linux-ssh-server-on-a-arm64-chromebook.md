This is incomplete. Initial steps are missing.

### on the chromebook
ctrl+alt+T to open "crosh" and
```console
shell
sudo enter-chroot -t core
sudo iptables -P INPUT ACCEPT
sudo dropbear -E -F
```