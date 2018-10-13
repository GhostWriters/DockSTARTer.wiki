# Post Installation Information

## Default URL's for Services:
For convenience:
* Duplicati: http://domain.com:8200
* Jackett: http://domain.com:9117
* Netdata: http://domain.com:19999
* Nzbget: http://domain.com:6789 
  * (Default Username/Password: nzbget/tegbzn6789)
* Plex: http://domain.com:32400/web/
* Portainer: http://domain.com:9000
* Radarr: http://domain.com:7878
* Sonarr: http://domain.com:8989
* Tautulli: http://domain.com:8181
* Deluge: http://domain.com:8112 
  * (Default password: deluge)
* Ombi: http://domain.com:3579

**_It should go without saying that you should change these default passwords in your own environment._**

## Let's Encrypt
If you haven't forwarded ports for LE before container was setup, stop container, delete letsencrypt config folder, run DS -g, and you should be good to go.

If you are **not** using subdomains:
1. Blank out LETSENCRYPT_SUBDOMAINS in ~/.docker/compose/.env Like so:
```
LETSENCRYPT_SUBDOMAINS=
```
2. Fill in EMAIL, URL, like so:
```
LETSENCRYPT_EMAIL=user@domain.com
LETSENCRYPT_URL=appropriateaddress.com
```
3. `cp organizr.subfolder.conf.sample organizr.subfolder.conf` in ~/.docker/config/letsencrypt/nginx/proxy-confs
4. Edit ~/.docker/config/letsencrypt/nginx/site-confs/default and comment out the following (As shown):
```
#       location / {
#               try_files $uri $uri/ /index.html /index.php?$args =404;
#       }
```

## Duplicati

If you install Duplicati, you may be wondering what the important folders and files are to backup in case something goes wrong and you want to restore and be back up and running within minutes. Everything regarding DockSTARTer is found in /source like below (You can exclude .git and .github):

![Source Configuration List](https://i.imgur.com/V2pyzW5.png)

## Pihole

Pihole takes over the local DNS service and may conflict with existing DNS services on your server. Ubuntu 18.04 currently uses systemd-resolv to server DNS and needs to be configured to either give up port 53 or be disabled. In most cases it might be required to set your localhost name in /etc/hosts
```
127.0.0.1    machinename.localhost    machinename
127.0.0.1    domain.com
```

To stop and disable systemd-resolv:
```
sudo systemctl stop system-resolv.service
sudo systemctl disable system-resolv.service
```