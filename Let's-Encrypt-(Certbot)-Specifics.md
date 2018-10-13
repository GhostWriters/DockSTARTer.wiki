Out of the box, the LetsEncrypt container provided performs both certificate renewals and reverse proxy functions. More on this container can be found [here](https://hub.docker.com/r/linuxserver/letsencrypt/).

To configure your reverse proxy, consider if you want to use subfolders (ie. domain.com/portainer) or subdomains (ie. portainer.domain.com). Subdomains will take more configuration, as DNS entries and certificate subject alternate names are required.

The first thing to setup is your domain and email settings in `.docker/compose/.env` under LETSENCRYPT. Set the `LETSENCRYPT_EMAIL` and `LETSENCRYPT_URL`. If using subdomains ensure to add each subdomain to `LETSENCRYPT_SUBDOMAINS` as each subdomain prefix (ie. `LETSENCRYPT_SUBDOMAINS=portainer,deluge,pihole`.

There are a number of sample proxy configuration files found in `.docker/config/letsencrypt/nginx/proxy-conf/` and in most cases will just need the .sample removed from the filename. Currently not every applicable app has an example configuration and are still being tested.

Subfolder Example:
```
mv /.docker/config/letsencrypt/nginx/proxy-conf/portainer.subfolder.conf.sample .docker/config/letsencrypt/nginx/proxy-conf/portainer.subfolder.conf
```
This will make Portainer available at `domain.com/portainer`

Subdomain Example:
```
mv /.docker/config/letsencrypt/nginx/proxy-conf/portainer.subdomain.conf.sample .docker/config/letsencrypt/nginx/proxy-conf/portainer.subdomain.conf
```
and will enable the service at `portainer.domain.com`

Each time you change a proxy conf file you will need to restart the LetsEncrypt container.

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

## Why does my LetsEncrypt proxy configuration for (insert app here) say one port, but I have to access it with another port?
Generally speaking, your configuration _does_ point to the port you specify, which is correct. DockSTARTer sets your app to 8080 on your internal network, but docker has a docker network as well. On _that_ network your app runs on the default port for the app! That is how containers like LetsEncrypt and Organizr (For example) communicate.

### Deluge Reverse Proxy Info
If you too are running into issues with creating a reverse proxy config for Deluge, this should work. Put this in deluge.subfolder.conf: 
```
location /deluge {
	#auth_request /auth-admin;
	        proxy_pass http://deluge:8112/; # IP address of the VM host docker is running on
	        proxy_set_header X-Deluge-Base "/deluge/"; # Make SURE to include trailing slash here
	        add_header X-Frame-Options SAMEORIGIN;
	}
```
Then restart your LetsEncrypt Container, and in this case you should be able to access it via https://subdomain.appropriateaddress.com/deluge.

Also to note with Deluge (And other nginx configurations): If you are serving up your environment on a port OTHER than 80, you can use $http_host instead.
Example:
```
location /deluge {
	#auth_request /auth-admin;
	        proxy_pass http://deluge:8112/; # IP address of the VM host docker is running on
	        proxy_set_header X-Deluge-Base "/deluge/"; # Make SURE to include trailing slash here
                proxy_set_header X-Forwarded-Host $http_host;
	}
```
