> NOTICE: ARM should be working now, please test and let us know via gitter or by opening an issue if it doesn't work for you.

```
sudo apt-get install curl git
git clone https://github.com/GhostWriters/DockSTARTer ~/.docker
cd ~/.docker
sudo bash docker-install.sh
```

Wait for it to return to a prompt saying you will need to logout and back in for groups to take effect.

`sudo reboot`

Once rebooted

```
cd ~/.docker/compose
cp .env.example .env
cp mypc.conf.example ${HOSTNAME}.conf
```

You need to edit both of those new created files.

`nano ${HOSTNAME}.conf`

The `${HOSTNAME}.conf` file needs to list which apps you want, one app per line. You can comment out the ones you don't want. The example file does not have every app listed (there are more in the apps folder)

`nano .env`

You will need to fill out all the blanks for the relevant apps you'll be using, and pretty much everything up top (except the email server stuff if you don't turn on email notifications with watchtower)

The last step is to run
 
`bash generate-yml.sh`
 
which will start all your containers.

If you make changes to your app selections in your conf file, or any changes to your env file you need to return `bash generate-yml.sh` which will rebuild only the affected containers.