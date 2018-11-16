## Setting up the application

The admin interface is available at https://<ip>:943/admin with a default user/password of admin/password

During first login, make sure that the "Authentication" in the webui is set to "Local" instead of "PAM". Then set up the user accounts with their password (user accounts created under PAM do not survive container update or recreation).

The "admin" account is a system (PAM) account and after container update or recreation, its password reverts back to the default. It is highly recommended to block this user's access for security reasons:
1) Set another user as an admin,
2) Delete the "admin" user in the gui,
3) Modify the as.conf file under config/etc and replace the line boot_pam_users.0=admin with #boot_pam_users.0=admin (this only has to be done once and will survive container recreation)

## Server Network Settings

Make sure to change Hostname or IP Address to your public IP or public DNS name.  It defaults to the docker internal IP.  Also, and I think this goes without saying, make sure to forward the correct ports on your firewall to your host IP.

## LetsEncrypt Subdomain Config

> # make sure that your dns has a cname set for openvpn-as

> server {
>     listen 443 ssl;

>     server_name vpn.*;

>     include /config/nginx/ssl.conf;

>     client_max_body_size 0;
>     
>     # enable for ldap auth, fill in ldap details in ldap.conf 
>     #include /config/nginx/ldap.conf;

>     location / {
>         # enable the next two lines for http auth
>         #auth_basic "Restricted";
>         #auth_basic_user_file /config/nginx/.htpasswd;

>         # enable the next two lines for ldap auth
>         #auth_request /auth;
>         #error_page 401 =200 /login;

>         include /config/nginx/proxy.conf;
>         resolver 127.0.0.11 valid=30s;
>         set $upstream_vpn openvpnas;
>         proxy_pass https://$upstream_vpn:943;
>     }
> }