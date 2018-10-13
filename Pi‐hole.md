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

### Reported Issues
If you receive error messages about port conflicts with Pi-Hole and port 53 you may need to edit `/etc/systemd/resolved.conf` and set `DNSStubListener=no` and then run `sudo systemctl restart systemd-resolved`