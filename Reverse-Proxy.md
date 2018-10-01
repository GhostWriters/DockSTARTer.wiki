Out of the box, the LetsEncrypt container provided performs both certificate renewals and reverse proxy functions. More on this container can be found [here](https://hub.docker.com/r/linuxserver/letsencrypt/).

To configure your reverse proxy, consider if you want to use subfolders (ie. domain.com/portainer) or subdomains (ie. portainer.domain.com). Subdomains will take more configuration, as DNS entries and certificate subject alternate names are required.

The first thing to setup is your domain and email settings in `.docker\compose\.env` under LETSENCRYPT. Set the `LETSENCRYPT_EMAIL` and `LETSENCRYPT_URL`. If using subdomains ensure to add each subdomain to `LETSENCRYPT_SUBDOMAINS` as each subdomain prefix (ie. `LETSENCRYPT_SUBDOMAINS=portainer,deluge,pihole`.

There are a number of sample proxy configuration files found in `.docker\config\letsencrypt\nginx\proxy-conf\` and in most cases will just need the .sample removed from the filename. Currently not every applicable app has an example configuration and are still being tested.

Subfolder Example:
`.docker\config\letsencrypt\nginx\proxy-conf\portainer.subfolder.conf.sample` can be renamed to `.docker\config\letsencrypt\nginx\proxy-conf\portainer.subfolder.conf`and will enable the service at `domain.com/portainer`

Subdomain Example:
`.docker\config\letsencrypt\nginx\proxy-conf\portainer.subdomain.conf.sample` can be renamed to `.docker\config\letsencrypt\nginx\proxy-conf\portainer.subdomain.conf`and will enable the service at `domain.com/portainer`

Each time you change a proxy conf file you will need to restart the LetsEncrypt container.