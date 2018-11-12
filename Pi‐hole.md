Pi-hole takes over the local DNS service and may conflict with existing DNS services on your server. Ubuntu 18.04 currently uses systemd-resolv to server DNS and needs to be configured to either give up port 53 or be disabled. In most cases it might be required to set your localhost name in /etc/hosts
```
127.0.0.1    machinename.localhost    machinename
127.0.0.1    domain.com
```

To stop and disable systemd-resolv:
```
sudo systemctl stop system-resolv.service
sudo systemctl disable system-resolv.service
```

To stop and disable systemd-resolved on Ubuntu 18.04.1:
```
$ lsb_release -d
Description:    Ubuntu 18.04.1 LTS
$ sudo lsof -i :53
COMMAND    PID            USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
systemd-r 1049 systemd-resolve   12u  IPv4  32817      0t0  UDP localhost:domain 
systemd-r 1049 systemd-resolve   13u  IPv4  32818      0t0  TCP localhost:domain (LISTEN)
$
sudo systemctl disable systemd-resolved.service
sudo systemctl stop systemd-resolved.service
```


### Reported Issues
If you receive error messages about port conflicts with Pi-Hole and port 53 you may need to edit `/etc/systemd/resolved.conf` and set `DNSStubListener=no` and then run `sudo systemctl restart systemd-resolved`