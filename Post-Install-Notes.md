# Post Installation Information

## Default URL's for Services:
For convenience:
* Organizr: http://domain.com:5805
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

## Netdata
By default, netdata will pull from a UID for the container itself to display in the list of netdata servers you have, so you would see something like '0f2342dac'. To define this and make it more readable/recognizable for you (In case you have multiple netdata servers):
1. Stop the netdata container.
2. Create this file: [~/.docker/compose/.apps/netdata/netdata.override.yml](https://gist.github.com/nemchik/ec4615bad7b9b53ef35c2fafcd07327b) and change `${HOSTNAME}` to `your.appropriateaddress.com`.
3. Once this is done, re-run `sudo ds -g`

For Reverse Proxy configuration, we'll use this template from guys who already thought of this at [organizrTools](https://github.com/organizrTools). 

[Template from OrganizrTools](https://github.com/organizrTools/Config-Collections-for-Nginx/blob/master/Apps/netdata.conf)

Example:
```
location = /netdata {
	return 301 /netdata/;
}

location ~ /netdata/(?<ndpath>.*) {
	include /config/nginx/proxy.conf;
	resolver 127.0.0.11 valid=30s;
	proxy_redirect off;
	proxy_set_header Host $host;
	proxy_set_header X-Forwarded-Host $host;
	proxy_set_header X-Forwarded-Server $host;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
	proxy_pass_request_headers on;
	proxy_set_header Connection "keep-alive";
	proxy_store off;
	proxy_pass http://netdata:19999/$ndpath$is_args$args;
	proxy_headers_hash_max_size 512;
	proxy_headers_hash_bucket_size 64;
	gzip on;
	gzip_proxied any;
	gzip_types *;
}
```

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