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