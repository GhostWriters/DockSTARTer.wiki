> As of 6/1/2018 these instructions are for use with the pre-release of DockSTARTer.

> NOTICE: ARM should be working now, please test and let us know via gitter or by opening an issue if it doesn't work for you.

```
sudo apt-get install curl git
git clone https://github.com/GhostWriters/DockSTARTer ~/.docker
cd ~/.docker
sudo bash docker-install.sh
```

Wait for it to return to a prompt saying you will need reboot.

`sudo reboot`

Once rebooted

```
cd ~/.docker/compose
cp .env.example .env
cp apps.conf.example apps.conf
```

You need to edit both of those new created files.

`nano apps.conf`

The `apps.conf` file needs to list which apps you want, one app per line. Uncomment out the ones you would like to install.

`nano .env`

You will need to fill out all the blanks for the relevant apps you'll be using, and pretty much everything up top (except the EMAIL_ lines in the server section if you don't want to turn on email notifications with watchtower)

The last step is to run
 
`bash generate-yml.sh`
 
which will start all your containers.

If you make changes to your app selections in your conf file, or any changes to your env file you need to return `bash generate-yml.sh` which will rebuild only the affected containers.

To update DockSTARTER
```
cd ~/.docker
git pull
sudo bash docker-install.sh
```