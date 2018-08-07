### Update and reboot your system
```
sudo apt-get update
sudo apt-get dist-upgrade
sudo reboot
```
These commands may need to be run separately. Please complete all of these steps before attempting to use DockSTARTer for the first time.
### Clone the repo
```
sudo apt-get install git
git clone https://github.com/GhostWriters/DockSTARTer ~/.docker
```
This downloads DockSTARTer to your machine.
### Run the docker install script
```
sudo bash ~/.docker/main.sh -i
```
This script does the following:
- Update your system using `apt-get`
- Install `curl`, `git`, `grep`, and `sed` (git should already be installed if you started at the top of this guide, but it's here just in case)
- Install [yq](https://github.com/mikefarah/yq) - by downloading the binary from source and installing it locally, used for piecing together YAML files
- Install [docker](https://github.com/docker/docker-install) - by downloading via the official docker-install script, used to run containers
- Install [docker machine completion](https://docs.docker.com/machine/completion/) - by downloading the binary from source and installing it locally, provides tab completion for docker in bash shell (just a nice extra to have)
- Install [docker-compose](https://docs.docker.com/compose/install/) OR [arm-compose](https://github.com/javabean/arm-compose) - by downloading the binary from source and installing it locally, allows configuring of containers to be run together instead of individually running each one
- Install [docker compose completion](https://docs.docker.com/compose/completion/) - by downloading the binary from source and installing it locally, provides tab completion for docker-compose in bash shell (just a nice extra to have)

When the script finishes it will prompt you to reboot.

`sudo reboot`

### Setup your environment
```
cd ~/.docker/compose
cp .env.example .env
```
Edit the file using something like `nano .env` (ctrl+x will prompt to save and exit the nano editor)

#### Universal Section 
You will need to fill out all of variables in the top most **Universal** section except the `EMAIL_SERVER_` variables.

You can find your **PUID** by running `id -u ${USER}`.

You can find your **PGID** by running `id -g ${USER}`.

Inside **DOCKERCONFDIR**, a folder for each app will be created for it's configuration.

On Raspbian and perhaps other flavours, configs have been saved in `/home/root/.docker/config` regardless of what PUID and GUID are set. In this case, just set it to the absolute path you want instead of '~/` but the GUI release will work around this.

> * thanks to Patrick for letting us know!

**${TZ}** You should make sure your system's timezone is set correctly, and then also supply your timezone in the `TZ` variable (see [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)).

#### Application Specific Section

Navigate through the file and locate the `APPNAME_ENABLED` variables for the apps you wish to use and change their values from `false` to `true`.

You may also need to fill in or adjust any other variables prefixed with the `APPNAME_` that you're enabling.

* This is the best place to change your default ports.
* Please note, Portainer and WatchTower are enabled by default. [Portainer](https://hub.docker.com/r/portainer/portainer/) provides a snazzy management interface at `your.ip.address:9000` and [Watchtower](https://hub.docker.com/r/v2tec/watchtower/) checks for updates to the Containers you are using, __NOT__ DockSTARTer itself.
See [here](https://github.com/GhostWriters/DockSTARTer/wiki/FAQ-(VPN-&-Issues)#watchtower-and-portainer-i-didnt-select-them-but-they-installed-anyway) for a (little) more or you can disable them if you wish.

### Run the generator
 
```
sudo bash ~/.docker/main.sh -g
```
This script verifies the dependencies above and installs or updates them as needed, then creates a file `~/.docker/compose/docker-compose.yml` based on the variables you configured in your `.env` file. The generator script will prompt to run your selected containers after creating the file.

We encourage you to have a look at the generated `docker-compose.yml` file, however if you wish to make changes please consider using overrides. Documentation is in the next page, (here)[https://github.com/GhostWriters/DockSTARTer/wiki/Getting-Technical#overrides] in the (Getting Technical)[https://github.com/GhostWriters/DockSTARTer/wiki/Getting-Technical] page. If you're not familiar with Docker & Compose, you should read the whole page, not just the section on Overrides. 

If you make any changes to your `.env` file (such as changing a port or enabling a new app) you need to rerun the generator which will rebuild only the affected containers.

### To update DockSTARTer
```
sudo bash ~/.docker/main.sh -u
```
Then you may want to edit your `.env` file (per the instructions above) and run `sudo bash ~/.docker/main.sh -g`

***

### Container Communication after 6/20/2018

If you started using DockSTARTer before 6/20/2018 you likely have some settings in your `~/.docker/compose/.env` that need to be updated to allow containers to communicate properly with each other.

To check, run
```
grep '_NETWORK_MODE=bridge' ~/.docker/compose/.env
```
If you are returned to a prompt to enter another command and no output was shown then you're good to go.

If you saw a bunch of lines like
```
...
COUCHPOTATO_NETWORK_MODE=bridge
DUCKDNS_NETWORK_MODE=bridge
DUPLICATI_NETWORK_MODE=bridge
EMBY_NETWORK_MODE=bridge
...
```
Then you will need to adjust your `.env` file to fix the issue.

Start by updating DockSTARTer with the instructions above

Then run the following command:
```
sed -i 's/_NETWORK_MODE=bridge/_NETWORK_MODE=/' ~/.docker/compose/.env
```
This will change the `_NETWORK_MODE` from `bridge` to a blank value for each app that was set to `bridge` (apps with a different setting will be left as is).

After completing this, please rerun the generator `sudo bash ~/.docker/main.sh -g`

This should allow your containers to communicate with each other by name.