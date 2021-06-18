Initial steps
```console
sudo apt-get install iptables dropbear screen
```

### on the chromebook
ctrl+alt+T to open "crosh" 
```console
shell
sudo enter-chroot
sudo iptables -P INPUT ACCEPT
sudo dropbear -E -F
```